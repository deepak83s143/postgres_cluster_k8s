## Postgres Cluster in Microk8s

As a prerequisite, download the latest ***CloudNativePG*** release from the URL provided below before proceeding with the installation.

```bash
url: https://github.com/cloudnative-pg/cloudnative-pg/releases
```

Now scroll to latest release and download ***cnpg-1.28.1.yaml*** 

```bash
wget https://github.com/cloudnative-pg/cloudnative-pg/releases/download/v1.28.1/cnpg-1.28.1.yaml
```

![alt text](./images/1.png)

### Install the CREDs..

```bash
mk create -f cnpg-1.28.1.yaml
```
<img src="./images/2.png" height="300" width="800"><br>

<div style="page-break-after: always;"></div>

### Verify:

```bash
mk get crd | grep postgresql
```

![alt text](./images/3.png)


```bash
ubuntu@mk8s-cluster:~/postgres-cluster$ mk get pods -n cnpg-system -w


NAME                                       READY   STATUS    RESTARTS   AGE
cnpg-controller-manager-6f77f65d65-t456r   1/1     Running   0          4m58s
```

### Create secret for PG Cluster

```bash
mk create secret generic pg-superuser \
  --from-literal=username=postgres \
  --from-literal=password=netweb123


mk create secret generic app-secret \
   --from-literal=username=admin \
   --from-literal=password=netweb123
```
![alt text](./images/4.png)

<div style="page-break-after: always;"></div>

**Verify secret :-**

```bash
mk get secret
```
![alt text](./images/5.png)


### Create Postgres-Cluster yaml.

```bash
nano postgres-cluster.yaml

## Paste below code to `postgres-cluster.yaml` file:

apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: skylus-pg
  namespace: default

spec:
  instances: 3

  imageName: ghcr.io/cloudnative-pg/postgresql:16

  storage:
    storageClass: microk8s-hostpath
    size: 20Gi

  superuserSecret:
    name: pg-superuser

  bootstrap:
    initdb:
      database: netweb
      owner: admin
      secret:
        name: app-secret
      dataChecksums: true

  minSyncReplicas: 1
  maxSyncReplicas: 1

  postgresql:
    parameters:
      max_connections: "300"
      shared_buffers: "512MB"
      effective_cache_size: "2GB"
      maintenance_work_mem: "256MB"
      wal_keep_size: "1GB"
      checkpoint_completion_target: "0.9"

  affinity:
    enablePodAntiAffinity: true

  logLevel: info
```

### Create nodeport service if required

```bash
apiVersion: v1
kind: Service
metadata:
  name: skylus-pg-rw
  namespace: default
spec:
  type: NodePort
  selector:
    cnpg.io/cluster: skylus-pg
    cnpg.io/role: primary
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
      nodePort: 30432
```

### Create PG-Cluster using yaml.

```bash
mk apply -f postgres-cluster.yaml
mk apply -f service.yaml
```


### Verify the cluster

```bash
mk get cluster
mk get pods
```

![alt text](./images/6.png)


### All done.


___

# Create Registry as cluster.

First of all disable microk8s enabled registry if available.

```bash
microk8s disble registry
```

Then, Configure NFS storage and mount that storage in all nodes at `/home/ubuntu/shared-data`.

```bash
showmount -e 10.201.20.31
```

```bash
sudo nano /etc/fstab

## Copy and paste below line at bottom of the file.

10.201.20.31:/srv/nfs/share /home/ubuntu/shared-data nfs defaults 0 1
```

Now, we need to create daemonset to create registry.

```bash
nano registry_cluster_deployment.yaml

## Copy below code and paste in file:-

apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: registry
  namespace: registry
spec:
  selector:
    matchLabels:
      app: registry
  template:
    metadata:
      labels:
        app: registry
    spec:
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet

      containers:
      - name: registry
        image: registry:2
        imagePullPolicy: IfNotPresent

        ports:
        - containerPort: 5000
          name: registry

        env:
        - name: REGISTRY_HTTP_ADDR
          value: :5000
        - name: REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY
          value: /var/lib/registry
        - name: REGISTRY_STORAGE_DELETE_ENABLED
          value: "true"

        volumeMounts:
        - name: registry-storage
          mountPath: /var/lib/registry

      volumes:
      - name: registry-storage
        hostPath:
          path: /home/ubuntu/shared-data
          type: Directory
```

The following DaemonSet deploys a Docker Registry (registry:2) on every Kubernetes node and binds it directly to the node’s host network interface on TCP port 5000.

Because hostNetwork: true is enabled, each Pod does not receive a cluster-internal Pod IP. Instead, the container listens on the node’s real IP address.

As a result, a Kubernetes Service object (ClusterIP / NodePort / LoadBalancer) is not required. The nodes themselves act as the access endpoint for pushing and pulling container images.

<div style="page-break-after: always;"></div>

### Deploy the Registry Daemonset.

```bash
mk create ns registry
mk apply -f registry_cluster_deployment.yaml
```

Above command will create 03 pods in every node.

```bash
mk get po -n registry -o wide


NAME             READY   STATUS    RESTARTS   AGE   IP              NODE            
registry-76fkw   1/1     Running   0          66m   10.201.20.236   mk8s-cluster    
registry-hwklq   1/1     Running   0          66m   10.201.20.141   mk8s-cluster-2  
registry-jb68r   1/1     Running   0          66m   10.201.20.16    mk8s-cluster-1  
```


All done, now you can push your docker images to registry using.

```bash
docker pull nginx:alpine
docker image tag nginx:alpine localhost:5000/nginx:alpine
docker push localhost:5000/nginx:alpine
```
![alt text](./images/7.png)

### Verify image in registry

```bash
curl http://localhost:5000/v2/_catalog
```

![alt text](./images/8.png)
