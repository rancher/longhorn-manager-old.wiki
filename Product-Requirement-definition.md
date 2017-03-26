# Minimal Viable Production Environment
1. Ubuntu 16.04, with `open-iscsi`(`iscsiadm`) available on the hosts.
2. Support Docker 1.12 only.

# Minimal Viable Production Requirements
1. UI ready
2. Supports all the Longhorn core functionalities:
    1. Create/delete/list volume. List volumes.
    2. Create/delete/list snapshots. Snapshot tree.
    3. Create/restore/delete/list backups. Support NFS and S3 as Backup Store.
    4. Support recurring creating snapshot and backup.
2. Able to deploy on standalone Docker host, without Rancher or Kubernetes involved.
3. Able to deploy with Kubernetes.
4. Able to start Docker container with Longhorn as volume driver.
5. Able to start K8s container with Longhorn as FlexVolume driver.
5. The event log will be available on the dashboard.

# Future feature
1. Statistics for real time volume bandwidth, latency, and IOPS.
2. Replica scheduler, supporting: disk labels, capacity, IOPS and over-provisioning.
3. Aggregated stats for the dashboard.
4. Longhorn controller and replica upgrade.
5. Deploy and use with Rancher.
6. VAAI plugin.