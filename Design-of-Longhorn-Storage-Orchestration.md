# Overview
Longhorn Manager manages the lifecycle of Longhorn Engine.

It's a global service (runs on every host) that provides management API to manage Longhorn volumes. Other responsibilities are to keep the managed volumes healthy and clean up after them. 

It's composed of two major parts: the manager, and the orchestrator.

The manager provides the REST API, to volume driver and Longhorn UI, as well as perform the high-level functions of lifecycle management, monitoring, and failure recovery.

The orchestrator provides the interface to the manager for controlling the lifecycle of Longhorn Engine containers. Different orchestrator will be needed for Docker, Kubernetes, Rancher etc. Currently, we only support Docker as the orchestrator.

The manager is a stateless service by itself. It's up to the orchestrator to store all the states of the volumes.

## Volume operations
### Create
1. Create a new volume entry in the orchestrator
2. Start all the necessary replicas according to the spec of the volume.
3. Volume cannot be used in `Created` state. The user needs to `attach` the volume to a host to use it.
    1. This is done automatically by volume drivers if it's used.

### Attach
1. Attach a volume to a specified host will create the controller of the volume, connect them to the replicas of the volume.
2. Attach will be executed by the volume manager resides in the same host.
3. Sequence
    1. Stop any running replicas
    2. Choose the good replica to connect with the controller.
    3. If there is no good replica, replicas with the most recent BadTimestamp will be used to create the controller.
    4. Start the replicas to be used with controller
    5. Create the controller with the replica
    6. Wait until device is up on the host
    7. Start monitoring the health of volume.

### Detach
1. If the controller is running:
    1. Stop monitoring the controller. 
    2. Stop and remove the controller. 
2. Stop the replicas (without destroying them). 

### Delete
1. Remove the volume entry in the orchestrator.
2. Remove the controller and all replicas. 

## Maintain volume health:
Volume Manager monitors all controllers on the same host. Every 5 seconds it checked the controller for replicas’ status. 
* If there are no good replicas: 
    * Stop monitoring the controller.
    * Stop and remove the controller. 
    * Stop the replicas (without destroying them). 
* If the number of good replicas + the number of replicas in WO state is less than the volume’s NumberOfReplicas:
    * Obtain a new replica (from Orchestrator Plugin). 
    * Add the new replica to the Controller in a new thread. 
    * Wait for the new replica to show up (in the controller status)
* If the number of good replicas is greater than the volume’s NumberOfReplicas:
    * Log it as a bug (the admin should get an alert)
    * If any replicas are in ERR state
    * Remove ERR replicas from controller
    * Mark the bad replicas using Orchestrator Plugin

### Clean up
Periodically request Orchestrator Plugin to remove stale replicas for the volume.

### Volume state:
Volume Manager computes the state of a volume from NumberOfReplicas value, the presence of the controller and the number of good (RW) replicas. 
##### States
* Created: no controller and no replica
* Detached: no controller and at least one replica is good (with no BadTimestamp)
* Healthy: controller exists and all replicas are RW
* Degraded: controller exists and 1 ≤ # of RW replicas < NumberOfReplicas
* Faulted: no controller and all replicas are recorded with BadTimestamp

### Failure and recovery:
* A replica becomes inaccessible or fails an IO operation
    * the replica is recorded as a bad replica
    * the replica is cleaned up after the StaleReplicaTimeout has passed
* All replicas are down
    * the volume becomes faulted
    * a user can try to recover by re-attaching the same volume later
* The Controller’s host goes down
    * the volume becomes detached
    * the remaining running replicas are stopped and restarted when we re-attach the volume
* Volume Manager instance fails
    * Volume Manager is a global service. The instance gets restarted automatically.
* The entire cluster goes down (after a complete power loss, for example.)
    * All volumes become detached
    * Volumes can be re-attached when containers restart
* A replica goes bad when it is being rebuilt
    * the replica is recorded as a bad replica
    * the replica is cleaned up after the StaleReplicaTimeout has passed
    * A new replica will be added to the controller and the rebuilding process will start.
* A healthy replica goes bad when is it the source of a rebuild operation
    * The rebuild process will fail
    * The replica being rebuilt will be recorded as a bad replica
    * The healthy replica will also be recorded as a bad replica
    * If there’s still a healthy replica left, 2 rebuild processes can resume.
    * If there are no healthy replicas left, the volume becomes faulted

# Orchestrator Plugin
It's the interface for the manager to control the lifecycle of longhorn containers.
1. It has abilities to create/delete/start/stop the Longhorn Engine containers.
2. It will update the state of each container after the create/delete/start/stop operation performed.
3. It's stateful and knows the state of volume in general.
    * It's done either through the orchestrator itself or using a key value store.

We've implemented the Docker orchestrator with etcd key value store support.

## Docker orchestrator design:
1. It's operated using local docker API. The orchestrator on each node is responsible for the containers on the same node only.
2. Docker orchestrator on one node is able to communicate with the docker orchestrators on the other nodes. All the container lifecycle operations will be transferred to the proper node for execution.
3. It includes a scheduler for scheduling the replicas
    1. It's better for the replicas to be on the different hosts if possible
    2. It will be able to do storage space and IOPS based scheduling in the future.
