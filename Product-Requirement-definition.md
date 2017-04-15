# Minimal Viable Production Requirements
1. UI ready
2. Supports all the Longhorn core functionalities:
    1. Create/delete/list volume. List volumes.
    2. Create/delete/list snapshots. Snapshot tree.
    3. Create/restore/delete/list backups. Support NFS and S3 as Backup Store.
    4. Support recurring creating snapshot and backup.
3. Able to deploy on standalone Docker host, without Rancher or Kubernetes involved.
4. Able to start Docker container with Longhorn as volume driver.

# Future feature
1. Able to deploy with Kubernetes.
2. Able to start K8s container with Longhorn as FlexVolume driver.
3. The event log will be available on the dashboard.
4. Statistics for real time volume bandwidth, latency, and IOPS.
5. Replica scheduler, supporting: disk labels, capacity, IOPS and over-provisioning.
6. Aggregated stats for the dashboard.
7. Longhorn controller and replica upgrade.
8. Deploy and use with Rancher.
9. VAAI plugin.