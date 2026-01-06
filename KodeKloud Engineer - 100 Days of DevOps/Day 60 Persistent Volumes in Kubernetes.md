# Day 60: Persistent Volumes in Kubernetes 💾

## Task Overview

Create persistent storage for a web application on Kubernetes using PersistentVolumes (PV) and PersistentVolumeClaims (PVC), deploy an Apache web server that uses this storage, and expose it via a NodePort service.

## Objectives

- Create a PersistentVolume named `pv-devops` (4Gi capacity)
- Create a PersistentVolumeClaim named `pvc-devops` (1Gi request)
- Create a pod named `pod-devops` with Apache httpd
- Mount the persistent volume to the web server's document root
- Expose the web server using NodePort service on port 30008

## What You'll Learn

- Understanding persistent storage in Kubernetes
- Creating and managing PersistentVolumes
- Using PersistentVolumeClaims to request storage
- Mounting volumes in pods
- Exposing services with NodePort

## What Are Persistent Volumes?

**The Problem**: In Kubernetes, containers are **ephemeral** (temporary). When a container crashes or restarts, all files inside it are deleted! This is bad for applications that need to keep data (like databases or web servers with content).

**The Solution**: Persistent Volumes provide permanent storage that survives pod restarts.

### Understanding the Components

Think of this like renting an apartment :

**PersistentVolume (PV)** 
- The actual apartment building (physical storage)
- Exists independently in the cluster
- Has a fixed size (capacity)
- Created by administrators

**PersistentVolumeClaim (PVC)** 
- Your rental application/request
- Says "I need 1 bedroom apartment"
- Kubernetes matches your request to an available apartment
- Created by users/developers

**Pod** 👤
- You (the tenant) moving in
- Uses the storage through the claim
- Can read/write data that persists

### The Matching Process

```
1. Admin creates PV (4Gi storage available)
        ↓
2. User creates PVC (requests 1Gi)
        ↓
3. Kubernetes matches PVC to PV (if requirements match)
        ↓
4. Status changes to "Bound" (matched successfully)
        ↓
5. Pod uses PVC to access storage
        ↓
6. Data persists even if pod restarts
```

## Prerequisites

- Access to jump_host server (User: thor, Password: mjolnir123)
- kubectl configured to work with Kubernetes cluster
- Basic understanding of YAML syntax

##  Why Are We Doing This?

**The Web Server (httpd/Apache)**: Needs a place to store website files (HTML, CSS, images). Without persistent storage, these files would disappear every time the container restarts.

**The Storage Solution**: We create a permanent storage space that the web server can use, ensuring our website content is never lost.

## 📝 Step-by-Step Implementation

### Step 1: Create the PersistentVolume 

The PV represents the actual storage space on the cluster.

**Create the file**:
```bash
vi pv.yaml
```

**pv.yaml content**:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-devops
spec:
  storageClassName: manual
  capacity:
    storage: 4Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
```

**Breaking down the configuration**:

```yaml
metadata:
  name: pv-devops              # Name of the PersistentVolume

spec:
  storageClassName: manual     # Storage class (manual provisioning)
  capacity:
    storage: 4Gi               # Total storage capacity available
  accessModes:
    - ReadWriteOnce            # Can be mounted read-write by single node
  hostPath:
    path: "/mnt/data"          # Directory on the host machine
```

**What this does**: Tells Kubernetes "Reserve 4Gi of space on the machine at `/mnt/data` and call it `pv-devops`."

**Access Modes Explained**:
- `ReadWriteOnce` (RWO) - One node can mount as read-write
- `ReadOnlyMany` (ROX) - Many nodes can mount as read-only
- `ReadWriteMany` (RWX) - Many nodes can mount as read-write

### Step 2: Create the PersistentVolumeClaim 

The PVC is a request for storage that will bind to the PV.

**Create the file**:
```bash
vi pvc.yaml
```

**pvc.yaml content**:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-devops
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

**Breaking down the configuration**:

```yaml
metadata:
  name: pvc-devops             # Name of the claim

spec:
  storageClassName: manual     # Must match PV's storageClassName
  accessModes:
    - ReadWriteOnce            # Must match or be subset of PV's modes
  resources:
    requests:
      storage: 1Gi             # Amount of storage requested
```

**What this does**: Requests 1Gi of storage from any PV with storage class `manual`. Kubernetes will bind it to `pv-devops` since it matches the requirements.

**Binding Rules**:
- Storage class must match
- Access mode must be compatible
- Requested size must be ≤ PV capacity
- PV must not be already bound

### Step 3: Create the Pod with Volume Mount 

The pod runs the web server and mounts the persistent storage.

**Create the file**:
```bash
vi pod.yaml
```

**pod.yaml content**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-devops
  labels:
    app: web-app
spec:
  containers:
    - name: container-devops
      image: httpd:latest
      volumeMounts:
        - mountPath: "/usr/local/apache2/htdocs"
          name: storage-volume
  volumes:
    - name: storage-volume
      persistentVolumeClaim:
        claimName: pvc-devops
```

**Breaking down the configuration**:

```yaml
metadata:
  name: pod-devops             # Pod name
  labels:
    app: web-app               # Label for service selector

spec:
  containers:
    - name: container-devops   # Container name
      image: httpd:latest      # Apache web server (latest version)
      
      volumeMounts:            # Where to mount inside container
        - mountPath: "/usr/local/apache2/htdocs"  # Apache's document root
          name: storage-volume # References volume defined below
  
  volumes:                     # Define volumes for the pod
    - name: storage-volume     # Volume name (matches volumeMount)
      persistentVolumeClaim:
        claimName: pvc-devops  # References the PVC we created
```

**What this does**: 
- Runs Apache httpd web server
- Mounts the persistent storage at `/usr/local/apache2/htdocs` (where Apache looks for website files)
- Any files in this directory persist even if the pod restarts

**Why `/usr/local/apache2/htdocs`?**: This is Apache's default directory for serving web content (the "document root").

### Step 4: Create the NodePort Service 

The service exposes the web server so it's accessible from outside the cluster.

**Create the file**:
```bash
vi service.yaml
```

**service.yaml content**:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-devops
spec:
  type: NodePort
  selector:
    app: web-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30008
```

**Breaking down the configuration**:

```yaml
metadata:
  name: web-devops             # Service name

spec:
  type: NodePort               # Expose on node's IP
  selector:
    app: web-app               # Route to pods with this label
  
  ports:
    - protocol: TCP
      port: 80                 # Service port
      targetPort: 80           # Container port (Apache default)
      nodePort: 30008          # External port on node
```

**Port Flow**: External (30008) → Service (80) → Container (80)

### Step 5: Apply All Configurations 

Deploy all resources in the correct order:

```bash
# 1. Create the PersistentVolume
kubectl apply -f pv.yaml

# 2. Create the PersistentVolumeClaim
kubectl apply -f pvc.yaml

# 3. Create the Pod
kubectl apply -f pod.yaml

# 4. Create the Service
kubectl apply -f service.yaml
```

**Expected outputs**:
```
persistentvolume/pv-devops created
persistentvolumeclaim/pvc-devops created
pod/pod-devops created
service/web-devops created
```

**Why this order?**
1. PV must exist before PVC can bind to it
2. PVC must be bound before pod can use it
3. Pod must be running before service can route to it

### Step 6: Verify Everything is Working 

Check the status of all resources:

```bash
# Check PV and PVC (both should show "Bound")
kubectl get pv,pvc

# Check pod (should show "Running")
kubectl get pods

# Check service (should show port 30008)
kubectl get svc web-devops

# Get detailed pod information
kubectl describe pod pod-devops
```

**Expected output for PV and PVC**:
```
NAME                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM
persistentvolume/pv-devops  4Gi        RWO            Retain           Bound    default/pvc-devops

NAME                              STATUS   VOLUME      CAPACITY   ACCESS MODES
persistentvolumeclaim/pvc-devops  Bound    pv-devops   4Gi        RWO
```

**Expected output for pod**:
```
NAME         READY   STATUS    RESTARTS   AGE
pod-devops   1/1     Running   0          1m
```

**Expected output for service**:
```
NAME         TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
web-devops   NodePort   10.xx.xx.xx     <none>        80:30008/TCP   1m
```

## Testing the Web Server

### Method 1: Access via Browser 🌐

```bash
# Get node IP
kubectl get nodes -o wide

# Access in browser
http://<NODE-IP>:30008
```

**Note**: If no files exist in `/mnt/data`, you'll see Apache's default page or a 403 Forbidden error.

### Method 2: Test from Command Line 

```bash
# Get node IP
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

# Test with curl
curl http://$NODE_IP:30008
```

### Method 3: Add Test Content 📝

Add a test HTML file to the persistent storage:

```bash
# Create a test HTML file in the pod
kubectl exec -it pod-devops -- sh -c 'echo "<h1>Hello from Persistent Storage!</h1>" > /usr/local/apache2/htdocs/index.html'

# Test again
curl http://$NODE_IP:30008
```

## Common Errors and Solutions

### Error 1: PVC Stuck in Pending ❌

**Symptom**: PVC status shows `Pending` instead of `Bound`

**Causes**:
- No matching PV available
- Storage class mismatch
- Access mode incompatibility
- Requested size exceeds PV capacity

**How to diagnose**:
```bash
kubectl describe pvc pvc-devops
# Look for events explaining why it can't bind
```

**Common fixes**:
```bash
# Check if PV exists
kubectl get pv

# Verify storage class matches
kubectl get pv pv-devops -o yaml | grep storageClassName
kubectl get pvc pvc-devops -o yaml | grep storageClassName

# Check if PV is already bound to another PVC
kubectl get pv pv-devops
```

### Error 2: Pod Stuck in ContainerCreating ❌

**Symptom**: Pod won't start, stuck in `ContainerCreating`

**Causes**:
- PVC not bound yet
- Volume mount path issues
- Permissions problems on host path

**How to diagnose**:
```bash
kubectl describe pod pod-devops
# Look for volume mount errors
```

**Fixes**:
```bash
# Ensure PVC is bound first
kubectl get pvc pvc-devops

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Error 3: 403 Forbidden When Accessing Web Server ❌

**Symptom**: Can access port 30008 but get 403 error

**Cause**: No index.html file in the mounted directory

**Fix**:
```bash
# Add a test index.html file
kubectl exec -it pod-devops -- sh -c 'echo "<h1>Hello World</h1>" > /usr/local/apache2/htdocs/index.html'

# Refresh browser
```

### Error 4: Volume Mount Path Wrong ❌

**Symptom**: Files don't persist or Apache can't find them

**Problem**: Wrong mount path used

**Correct paths for common web servers**:
- Apache (httpd): `/usr/local/apache2/htdocs`
- Nginx: `/usr/share/nginx/html`
- Tomcat: `/usr/local/tomcat/webapps`

## 🔍 Understanding the Architecture

```
Host Machine
    ↓
/mnt/data (hostPath)
    ↓
PersistentVolume (pv-devops - 4Gi)
    ↓
Bound to ↕
    ↓
PersistentVolumeClaim (pvc-devops - 1Gi)
    ↓
Mounted in ↕
    ↓
Pod (pod-devops)
    ↓
Container (container-devops)
    ↓
/usr/local/apache2/htdocs (Apache document root)
    ↓
Accessible via ↕
    ↓
Service (web-devops - NodePort 30008)
    ↓
External Access: http://NODE-IP:30008
```

## 🎓 Key Concepts Learned

1. **PersistentVolume (PV)** - Cluster-wide storage resource
2. **PersistentVolumeClaim (PVC)** - Request for storage
3. **Storage Class** - Defines storage provisioner and parameters
4. **Access Modes** - How storage can be accessed (RWO, ROX, RWX)
5. **Volume Mounts** - Attaching storage to specific container paths
6. **hostPath** - Uses directory from host node's filesystem
7. **Document Root** - Directory where web server looks for files

## 🧹 Cleanup Commands

Remove all resources created:

```bash
# Delete in reverse order
kubectl delete svc web-devops
kubectl delete pod pod-devops
kubectl delete pvc pvc-devops
kubectl delete pv pv-devops

# Verify deletion
kubectl get pv,pvc,pods,svc
```

## 🔧 Useful Commands Reference

```bash
# View PV details
kubectl describe pv pv-devops

# View PVC details
kubectl describe pvc pvc-devops

# Check volume mounts in pod
kubectl describe pod pod-devops | grep -A5 Mounts

# View files in mounted volume
kubectl exec -it pod-devops -- ls -la /usr/local/apache2/htdocs

# Add content to persistent storage
kubectl exec -it pod-devops -- sh -c 'echo "content" > /usr/local/apache2/htdocs/file.html'

# Check Apache logs
kubectl logs pod-devops

# View all storage resources
kubectl get pv,pvc,storageclass
```

## 📊 Storage Class Types

| Type | Description | Use Case |
|------|-------------|----------|
| `manual` | Admin manually creates PVs | Testing, learning |
| `hostPath` | Uses local directory | Single-node clusters |
| `nfs` | Network File System | Shared storage |
| `aws-ebs` | AWS Elastic Block Store | AWS production |
| `gce-pd` | Google Persistent Disk | GCP production |
| `azureDisk` | Azure Disk Storage | Azure production |

## ✅ Validation Checklist

- [ ] pv.yaml created with correct specifications
- [ ] pvc.yaml created with correct specifications
- [ ] pod.yaml created with correct specifications
- [ ] service.yaml created with correct specifications
- [ ] PV named `pv-devops` with 4Gi capacity
- [ ] PVC named `pvc-devops` requesting 1Gi
- [ ] Pod named `pod-devops` with `container-devops`
- [ ] Image used is `httpd:latest`
- [ ] Volume mounted at `/usr/local/apache2/htdocs`
- [ ] Service named `web-devops` using NodePort 30008
- [ ] PV status shows "Bound"
- [ ] PVC status shows "Bound"
- [ ] Pod status shows "Running"
- [ ] Can access web server at http://NODE-IP:30008

## 🎉 Success Criteria

- PV and PVC are both in "Bound" status
- Pod is running without errors
- Service exposes port 30008
- Web server is accessible
- Data persists across pod restarts (test by deleting and recreating pod)

## 📌 Important Notes

- **hostPath volumes** are only for single-node clusters or testing
- **Storage class names** must match exactly between PV and PVC
- **Access modes** in PVC must be compatible with PV
- **Volume names** in pod must match the volume definition
- **Mount paths** must be correct for the application
- PVs exist cluster-wide, independent of namespaces
- PVCs are namespace-scoped

## 🔗 Additional Resources

- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Volume Types](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Apache httpd Documentation](https://httpd.apache.org/docs/)

---

**Day 60 Complete! You've successfully implemented persistent storage in Kubernetes! 🎊**