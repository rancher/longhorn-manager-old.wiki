# Requirement:
1. Docker 1.13+, Ubuntu 16.04+
2. `iscsiadm` executable on the host.

# Setup:
#### 1. Enable Docker Engine [swarm mode](https://docs.docker.com/engine/swarm/swarm-mode/). 
#### 2. On the first node, create an attachable overlay network called `longhorn-net`:
```
docker network create --attachable -d overlay longhorn-net
```
#### 3. Download Longhorn deploy scripts on the first node:
```
git clone https://github.com/rancher/longhorn-manager
cd longhorn-manager/deploy
```
#### 4. Start etcd server on `longhorn-net`
```
./longhorn-deploy-env-etcd.sh longhorn-net
```
It will have output like this in the end:
```
Use the following command on each node to deploy longhorn
./longhorn-deploy-node.sh longhorn-net 10.0.0.2
```
#### 5. Run the command provided above to deploy Longhorn node:
```
./longhorn-deploy-node.sh longhorn-net 10.0.0.2
```
After it successes, it will have output like this
```
Longhorn is up at port 8080
```
Congratulation! Now you have one Longhorn node running.
Now use `http://<host_ip>:8080` to access the Longhorn UI.
##### 6. If you want to add more nodes, run the command shown as the result of step 4 on other nodes, e.g:
```
git clone https://github.com/rancher/longhorn-manager
cd longhorn-manager/deploy
./longhorn-deploy-node.sh longhorn-net 10.0.0.2
```
#### 7. (Optional) If you want to take advantage of Longhorn's backup feature, you need to have a NFSv4 server.
There is a simple way to try if you don't have a existing one.
##### 7.1 Download the deploy script of longhorn.
##### 7.2 Install `nfs-kernel-server` package on the host. It's required for the NFS server.
##### 7.3 Run following command to deploy a NFS server(notice `longhorn-net` is the overlay network we created for Longhorn before:
```
./longhorn-deploy-env-nfs.sh longhorn-net
```
Notice: this NFS server won't save any data after you delete the container. It's for development/testing only.
As the result of command, you will see:
```
Use following URL as the Backup Target in the Longhorn:
nfs://10.0.0.5:/opt/backupstore
```
Open Longhorn UI, go to `Setting`, fill the `Backup Target` field with the URL above, click `Save`. Now you should able to use the backup feature of Longhorn.
