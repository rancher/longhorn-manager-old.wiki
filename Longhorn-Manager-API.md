The API endpoint is `http://<hostname>:9500/v1`

This API complies to [Specification for Rancher REST API implementation](https://github.com/rancher/api-spec). As such, it is a discoverable API, meaning that if accessed via a web browser it will provide a nice HTML UI (the API UI) to help navigate the API. 

The API schema is accessible at `http://<hostname>:9500/v1/schemas`

The following is a brief description of the top level API objects with a few examples of API actions and their inputs and outputs. This is not the exhaustive specification of the API, but rather a How-To guide.


# Settings

Longhorn Manager uses Settings API to store and retrieve the global settings. 

- `backupTarget` -- specifies the current backup target to be used with all backup operations. This needs to be set to enable backup operations. Examples:
  - `nfs://hostname-or-ipaddr:/path/to/dir`
  - `s3://bucket-name/path`

- `longhornImage` -- specifies the default docker image used to create individual Longhorn volumes. This is usually set to a default but can be overridden. Example: 
  - `rancher/longhorn:b016f2d`

## `GET /v1/settings`

List all available settings.

Output example:

```json
{
  "data": [
    //...
  ],
  "links": {
    "self": "http://localhost:9500/v1/settings"
  },
  "resourceType": "setting",
  "type": "collection"
}
```

## `GET /v1/settings/{name}`

Gets an individual setting identified by `name`, e.g. "`backupTarget`".

Output example:

```json
{
  "actions": {},
  "id": "backupTarget",
  "links": {
    "self": "http://localhost:9500/v1/settings/backupTarget"
  },
  "name": "backupTarget",
  "type": "setting",
  "value": "nfs://172.17.0.4:/opt/backupstore"
}
```

## `PUT /v1/settings/{name}`

Updates an individual setting identified by `name`, e.g. "`backupTarget`".

Input example:

```json
{
  "id": "backupTarget",
  "name": "backupTarget",
  "type": "setting",
  "value": "nfs://172.17.0.4:/opt/backupstore"
}
```


# Volumes

Volume is the main entity in this API: each volume object represents a Longhorn volume deployed via the Longhorn Manager service.

Volumes have the following properties:

- `name` - the name of the volume
- `numberOfReplicas` - number of the volume's replicas
- `size` - the size of the volume
- `staleReplicaTimeout` - timeout in minutes to preserve bad replicas
- `longhornImage` - Longhorn Engine image used to create the volumes replicas and controller
- `baseImage` (not implemented yet) - the image of the volume's starting state

Each Longhorn volume normally has (at least) 2 replicas and (if attached) a controller.


## `GET /v1/volumes`

Lists all available volumes.

Output example:

```json
{
  "data": [
    //...
  ],
  "links": {
    "self": "http://localhost:9500/v1/volumes"
  },
  "resourceType": "volume",
  "type": "collection"
}
```

## `POST /v1/volumes`

Create a new volume.

Input example:

```json
{
  "name": "vol1",
  "size": "100G", // or "fromBackup": "<backupID>",
  "numberOfReplicas": 2,
  "staleReplicaTimeout": 20  
}
```

Required fields:
- `name` 
- `size` or `fromBackup`
- `numberOfReplicas` (the default is `2`)


## `GET /v1/volumes/{name}`

Get an individual volume identified by `name`.

Output example:

```json
{
  "actions": {
    "bgTaskQueue": "http://localhost:9500/v1/volumes/vol1?action=bgTaskQueue",
    "detach": "http://localhost:9500/v1/volumes/vol1?action=detach",
    "latestBgTaskStatus": "http://localhost:9500/v1/volumes/vol1?action=latestBgTaskStatus",
    "recurringUpdate": "http://localhost:9500/v1/volumes/vol1?action=recurringUpdate",
    "replicaRemove": "http://localhost:9500/v1/volumes/vol1?action=replicaRemove",
    "snapshotBackup": "http://localhost:9500/v1/volumes/vol1?action=snapshotBackup",
    "snapshotCreate": "http://localhost:9500/v1/volumes/vol1?action=snapshotCreate",
    "snapshotDelete": "http://localhost:9500/v1/volumes/vol1?action=snapshotDelete",
    "snapshotGet": "http://localhost:9500/v1/volumes/vol1?action=snapshotGet",
    "snapshotList": "http://localhost:9500/v1/volumes/vol1?action=snapshotList",
    "snapshotPurge": "http://localhost:9500/v1/volumes/vol1?action=snapshotPurge",
    "snapshotRevert": "http://localhost:9500/v1/volumes/vol1?action=snapshotRevert"
  },
  "controller": {
    "address": "172.17.0.8",
    "hostId": "766d9857-c13f-4463-a7ac-d28c36d7fc1e",
    "running": true
  },
  "created": "2017-04-15T01:56:24Z",
  "endpoint": "/dev/longhorn/vol1",
  "id": "vol1",
  "links": {
    "self": "http://localhost:9500/v1/volumes/vol1"
  },
  "longhornImage": "rancher/longhorn:b016f2d",
  "name": "vol1",
  "numberOfReplicas": 2,
  "replicas": [
    {
      "address": "172.17.0.7",
      "hostId": "766d9857-c13f-4463-a7ac-d28c36d7fc1e",
      "name": "vol1-replica-31b15bd5-bc1c-4e14",
      "running": true
    },
    {
      "address": "172.17.0.2",
      "hostId": "766d9857-c13f-4463-a7ac-d28c36d7fc1e",
      "name": "vol1-replica-5df9cafa-318c-4806",
      "running": true
    }
  ],
  "size": "107374182400",
  "staleReplicaTimeout": 20,
  "state": "healthy",
  "type": "volume"
}
```

## `DELETE /v1/volumes/{name}`

Destroy the volume identified by `name`. All volume components (replicas and controller) are destroyed. Unless you have a backup, **the data is lost**. 


## `POST /v1/volumes/{name}?action={action}`

Perform the specified action (see subsections) on the volume identified by `name`. 


### `attach`

Attach the volume to the host identified by `hostId`. When this call has succeeded, the volume is ready to be accessed on the host.

Input example:

```json
{
  "hostId": "766d9857-c13f-4463-a7ac-d28c36d7fc1e"
}
```

### `detach`

Detach the volume. 


### `snapshotPurge`

Purge snapshots marked as `"removed": true`.


### `snapshotCreate`

Create a snapshot.

Input example:

```json
{
  "labels": {
    "foo": "bar",
    "moo": "car"
  },
  "name": "snap2"
}
```

Output example:

```json
{
  "actions": {},
  "children": [
    "volume-head"
  ],
  "created": "2017-04-15T03:12:32Z",
  "id": "snap2",
  "labels": {
    "foo": "bar",
    "moo": "car"
  },
  "links": {
    "self": "http://localhost:9500/v1/snapshots/snap2"
  },
  "name": "snap2",
  "parent": "snap1",
  "removed": false,
  "size": "0",
  "type": "snapshot",
  "usercreated": true
}
```

### `snapshotList`

List all snapshots.

Output example:

```json
{
  "data": [
    // ...
  ],
  "links": {
    "self": "http://localhost:9500/v1/volumes/vol1"
  },
  "resourceType": "snapshot",
  "type": "collection"
}
```

The `data` array elements are the same type as output of `snapshotGet` action.


### `snapshotGet`

Get an individual snapshot.

Input example:

```json
{
  "name": "snap2"
}
```

Output example:

```json
{
  "actions": {},
  "children": [
    "volume-head"
  ],
  "created": "2017-04-15T03:12:32Z",
  "id": "snap2",
  "labels": {},
  "links": {
    "self": "http://localhost:9500/v1/snapshots/snap2"
  },
  "name": "snap2",
  "parent": "snap1",
  "removed": false,
  "size": "0",
  "type": "snapshot",
  "usercreated": true
}
```

### `snapshotDelete`

Delete the specified snapshot.

Input example:

```json
{
  "name": "snap2"
}
```

### `snapshotRevert`

Revert the volume to the specified snapshot.

Input example:

```json
{
  "name": "snap2"
}
```

### `snapshotBackup`

Backup the specified snapshot.

Input example:

```json
{
  "name": "snap2"
}
```

### `recurringUpdate`

Set the recurring jobs schedule.

Input example:

```json
{
  "jobs": [
    {
      "name": "snap-per-2h",
      "cron": "@every 2h",
      "task": "snapshot",
      "retain": 30
    },
    {
      "name": "backup-3am",
      "cron": "0 0 3 * * *",
      "task": "backup"
    }
  ]
}
```

Job details fields:

- `name`: should have no heading or trailing whitespace
- `cron`: should be a string conforming to https://godoc.org/github.com/robfig/cron 
- `task`: should specify "`backup`" or "`snapshot`"
- `retain`: if specified, should be an integer `> 0`: only the retained number of latest snapshots/backups will be preserved, the others (created by this particular job) will be deleted


### `replicaRemove`

Remove the specified replica from the volume. A new replica will be automatically created (and rebuilt) if the volume is attached.

Input example:

```json
{
  "name": "vol1-replica-31b15bd5-bc1c-4e14"
}
```

### `latestBgTaskStatus`

Get the status of the latest background task (currently, only backups). The task may be in progress, finished successfully (`err` is null) or with an error. If no tasks were performed since the volume was attached, the output is empty. 

Output example:

```json
{
  "actions": { },
  "err": null,
  "finished": "2017-04-15T03:00:20Z",
  "id": "1",
  "links": {
    "self": "http://localhost:9500/v1/bgtasks/1"
    },
  "num": 1,
  "started": "2017-04-15T03:00:20Z",
  "submitted": "2017-04-15T03:00:20Z",
  "task": {
    "backupTarget": "nfs://172.17.0.4:/opt/backupstore",
    "snapshot": "snap1"
  },
  "type": "bgTask"
}
```

### `bgTaskQueue`

Get the current queue of submitted background tasks. The task queue is kept in memory of the Longhorn Manager instance on the same host where the volume is attached. If that instance is lost (for any reason), the current executing task and the task queue are gone with it.

Output example:

```json
{
  "data": [
    //...
  ],
  "links": {
    "self": "http://localhost:9500/v1/volumes/vol1"
  },
  "resourceType": "bgTask",
  "type": "collection"
}
```

The `data` array elements are the same type as output of `latestBgTaskStatus` action.


# Backup Volumes

A backup volume is a volume that has been backed up in the currently set backup target. The reason for making backup volume a separate entity is that there can be backups from a different installation of Longhorn, so those volume names might be different than the volume names in the current installation.

## `GET /v1/backupvolumes`

Lists all available backup volumes in the current backup target (see Settings).

Output example:

```json
{
  "data": [
    //...
  ],
  "links": {
    "self": "http://localhost:9500/v1/backupvolumes"
  },
  "resourceType": "backupVolume",
  "type": "collection"
}
```

## `GET /v1/backupvolumes/{name}`

Output example:

```json
{
  "actions": {
    "backupDelete": "http://localhost:9500/v1/backupvolumes/vol2?action=backupDelete",
    "backupGet": "http://localhost:9500/v1/backupvolumes/vol2?action=backupGet",
    "backupList": "http://localhost:9500/v1/backupvolumes/vol2?action=backupList"
  },
  "created": "2017-04-15T06:24:40Z",
  "id": "vol2",
  "links": {
    "self": "http://localhost:9500/v1/backupvolumes/vol2"
  },
  "name": "vol2",
  "size": "107374182400",
  "type": "backupVolume"
}
```

## `POST /v1/backupvolumes/{name}?action={action}`

Actions for backups of a volume identified by `name`.


### `backupList`

List all the volume's backups.

Output example:

```json
{
  "data": [
    // ...
  ],
  "links": {
    "self": "http://localhost:9500/v1/backupvolumes/vol2"
  },
  "resourceType": "backup",
  "type": "collection"
}
```

### `backupGet`

Get the specified backup info.

Input example:

```json
{
  "name": "backup-072fbc0fd279498a"
}
```

Output example:

```json
{
  "actions": {},
  "created": "2017-04-15T06:24:40Z",
  "id": "backup-072fbc0fd279498a",
  "links": {
    "self": "http://localhost:9500/v1/backups/backup-072fbc0fd279498a"
  },
  "name": "backup-072fbc0fd279498a",
  "size": "0",
  "snapshotCreated": "2017-04-15T06:24:40Z",
  "snapshotName": "s1",
  "type": "backup",
  "url": "nfs://172.17.0.5:/opt/backupstore?backup=backup-072fbc0fd279498a&volume=vol2",
  "volumeCreated": "2017-04-15T06:24:40Z",
  "volumeName": "vol2",
  "volumeSize": "107374182400"
}
```

### `backupDelete`

Delete the specified backup.

Input example:

```json
{
  "name": "backup-072fbc0fd279498a"
}
```


# Hosts

Hosts represent the servers participating in the Longhorn storage cluster. They are used by Longhorn Manager to run volume replicas. Longhorn volumes can only be attached to these hosts.

## `GET /v1/hosts`

Lists all available hosts in the Longhorn storage cluster.

Output example:

```json
{
  "data": [
    //...
  ],
  "links": {
    "self": "http://localhost:9500/v1/hosts"
  },
  "resourceType": "host",
  "type": "collection"
}
```

## `GET /v1/hosts/{id}`

Get an individual host identified by `id`.

Output example:

```json
{
  "actions": {},
  "address": "172.17.0.6:9500",
  "id": "766d9857-c13f-4463-a7ac-d28c36d7fc1e",
  "links": {
    "self": "http://localhost:9500/v1/hosts/766d9857-c13f-4463-a7ac-d28c36d7fc1e"
  },
  "name": "801da0d1d4ee",
  "type": "host",
  "uuid": "766d9857-c13f-4463-a7ac-d28c36d7fc1e"
}
```
