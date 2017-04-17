# Overview
The Longhorn Manager orchestrates controllers and replicas that make up the Longhorn engine. It is designed to scale to hundreds of thousands of hosts and millions of volumes.

The Longhorn manager can scale because it is a global service that runs on every host in the Longhorn cluster. Each instance of the Longhorn manager runs an independent monitoring loop for all the volumes that attach to the same host.

The Longhorn manager exposes the Longhorn API that can be called by the UI, by Docker volume plugins, or by Kubernetes flexvolume plugins.

The Longhorn manager works with an Orchestrator Plugin that actually performs the task of running controller and replica containers. Different orchestrator plugins will be created for Docker, Kubernetes, and Mesos, etc. (Currently only a Docker plugin has been tested.)

The manager is a stateless service by itself. It's up to the orchestrator to store all the states of the orchestration process.

# Volume operations
### Create
1. Create a new volume entry in the orchestrator plugin and create the required number of new replica containers using orchestrator plugin. All replica containers will be in stopped state.
2. Volume will be in `detached` state.
3. Controller container will not be created until the volume is attached.
4. Volume cannot be used in `detached` state. A volume must `attach` to a host before it can be used.

### Attach
1. Attach a volume to a specified host will create the controller of the volume and connect the controller to the replicas of the volume.
2. The attach call may be issued to the volume manager running on any host, but it will be forwarded and executed by the volume manager that resides on the host the volume is attached.
3. The sequence of operations during an attach operation
    1. Stop any running replicas. This forces the volume to detach from any other host it might be attached.
    2. Select a set of replicas to use:
        1. A good replia is a replia with no BadTimestamp. If there is at least one good replica, use good replicas.
        2. If there is no good replia, use the replica with the most recent BadTimestamp.
    3. Start the selected set of replicas.
    4. Create the controller and connect it to the selected set of replicas.
    5. Wait for the Longhorn engine front-end (TCMU or tgt) to create the Longhorn device on the host.
    6. Controller will not be monitored by the volume manager running on the same host. 

### Detach

1. If the controller is running:
    1. Stop monitoring the controller. 
    2. Stop and remove the controller. 
2. Stop the replicas (without destroying them). 

### Delete

1. Remove the volume entry in the orchestrator plugin.
2. Remove the controller and all replica containers using the orchestrator plugin. 

# Main monitoring loop

The main loop of the volume manager monitors all controllers on the same host. Every 5 seconds it checks the controller for the status of the replicas.
 
1. If any replicas are in ERR state:
    * Remove ERR replicas from controller
    * Use orchestrator plugin to set BadTimestamp on the replica
    * Stop the replica if it's not already stopped
2. If there are at least one replica in RW state and one replica is in WO state:
    * We are in the process of rebuilding a replica. Just continue to loop.
3. If all replicas are good but the number is smaller than the volume’s desired number of replicas:
    * Obtain a new replica (from orchestrator plugin). 
    * Add the new replica to the controller in a new thread, so the rebuild process does not block the main loop. 
    * Wait for the new replica to show up in the controller status.
4. If there are no good replicas: 
    * Stop monitoring the controller.
    * Stop and remove the controller. 
    * Stop the replicas but not destroy the replicas.
5. If the number of good replicas is greater than the volume’s desired number of replicas:
    * Log it as a bug, and notify the admin

### Clean up

The volume manager periodically request orchestrator plugin to remove stale replicas for the volume.

### Volume state

The volume manager computes the state of a volume from:

1. Desired number of replicas
2. Presence of the controller
3. The number of RW replicas

#### Volume states
* Detached: no controller and at least one replica is good (with no BadTimestamp)
* Healthy: controller exists and all replicas are RW
* Degraded: controller exists and 1 ≤ # of RW replicas < desired number of replicas
* Faulted: no controller, no replica or all replicas are recorded with BadTimestamp

### Failure and recovery

Here are some typical failure scenarios and how we recover from them:

StaleReplicaTimeout — period after which to cleanup bad replicas

* A replica becomes inaccessible or fails an IO operation
    * the replica is recorded as a bad replica
    * the replica is cleaned up after the StaleReplicaTimeout has passed
* All replicas are down
    * the volume becomes faulted
    * a user can try to recover by re-attaching the same volume later, a replica which most likely to have latest status will be chosen for the user
* The Controller’s host goes down
    * the volume becomes detached
    * the remaining running replicas are stopped and restarted when we re-attach the volume
* Volume Manager instance fails
    * Volume Manager is a global service. The instance gets restarted automatically.
* The entire cluster goes down (after a complete power loss, for example.)
    * All volumes become detached
    * Volumes can be re-attached when containers restart

# Orchestrator plugin
The volume manager calls the orchestrator plugin to manage the lifecycle of controller and replica containers.

1. It creates, deletes, starts, and stops controller and replica containers.
2. It tracks the state of each container throughout the container lifecycle.
3. It tracks the state of the volume, such as BadTimestamp. It is able to tell, for example, if a controller or replica container is stale.

We implemented the Docker orchestrator using etcd key value store.

### Docker orchestrator design
1. It builds on the local Docker API to create controller and replica containers on the same host.
2. Docker orchestrator on one host is able to communicate with the docker orchestrators on other hosts. Container life cycle operations can be forwarded to the proper host for execution.
3. It includes a scheduler for scheduling the replicas
    1. It uses host anti-affinity to schedule replica containers
    2. We will add capacity and IOPS-based scheduling in the future
