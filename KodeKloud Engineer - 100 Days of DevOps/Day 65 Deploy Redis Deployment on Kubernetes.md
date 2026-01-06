# Day 65: Deploy Redis Deployment on Kubernetes 🚀

## Task Overview
Deploy Redis as an in-memory caching solution on Kubernetes for performance testing.

**Requirements:**
- ConfigMap: `my-redis-config` (maxmemory 2mb)
- Deployment: `redis-deployment`
- Image: `redis:alpine` ⚠️ (colon is critical!)
- Container: `redis-container`
- Replicas: 1
- CPU request: 1
- Volumes: EmptyDir (`data`), ConfigMap (`redis-config`)
- Port: 6379
- Server: Jump Host (kubectl configured)

---

## 💡 What Are We Doing and Why?

### What is Redis? 

**Redis = Remote Dictionary Server (In-Memory Database)**

```
Think of Redis like a super-fast sticky note pad 📝

Regular Database (MySQL):
- Stores data on hard drive 💾
- Slower (needs to read from disk)
- Like filing cabinet 🗄️

Redis (In-Memory Cache):
- Stores data in RAM 🧠
- Super fast! ⚡
- Like sticky notes on desk

Perfect for: Caching, sessions, real-time data
```

---

### Why Use Redis? 

```
Application Performance Issue 
    ↓
Database queries slow
    ↓
Solution: Add caching layer! 
    ↓
Redis stores frequently accessed data
    ↓
Faster response times!

Example:
Without Redis: Database query = 100ms
With Redis: Cache hit = 1ms
Result: 100x faster! 
```

---

### What is a ConfigMap? 

**ConfigMap = Configuration storage**

```
Instead of hardcoding settings:
❌ maxmemory = 2mb (in code)

Use ConfigMap:
✅ Store config separately
✅ Easy to change
✅ No code changes needed

Like a settings file! 
```

---

### What is EmptyDir? 

**EmptyDir = Temporary storage**

```
Created when pod starts ✅
Shared by containers in pod ✅
Deleted when pod deleted ❌

Like a temporary workspace:
- Good for caching
- Good for temporary files
- NOT for important data

Redis uses it for temporary cache storage!
```

---

## Redis Architecture

```
Redis Deployment
    ↓
Pod
    ├── redis-container
    │   ├── Image: redis:alpine
    │   ├── Port: 6379
    │   ├── CPU: 1 core
    │   └── Volumes mounted:
    │       ├── /redis-master-data (EmptyDir)
    │       └── /redis-master (ConfigMap)
    └── Volumes:
        ├── data (EmptyDir - temporary storage)
        └── redis-config (ConfigMap - settings)
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | Dynamic | thor | mjolnir123 |

---

## 📝 Implementation Steps

### Step 1: SSH to Jump Host 

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
# Password: mjolnir123
```

**Expected prompt:**
```
thor@jump_host ~$
```

---

### Step 2: Create ConfigMap File 

**Create file:**
```bash
vi redis-configmap.yaml
```

**Paste this content:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-redis-config
data:
  redis-config: "maxmemory 2mb"
```

**Save:** Press `Esc`, type `:wq`, press `Enter`

---

## 🔍 Understanding ConfigMap

### Complete Structure

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-redis-config
data:
  redis-config: "maxmemory 2mb"
```

---

### Line-by-Line Explanation

#### apiVersion & kind

```yaml
apiVersion: v1
kind: ConfigMap
```

**What it means:**
- `apiVersion: v1` - Core Kubernetes API
- `kind: ConfigMap` - Creating configuration storage

---

#### Metadata

```yaml
metadata:
  name: my-redis-config
```

**Must be exact:** `my-redis-config`

**Why:** Deployment references this name!

---

#### Data Section

```yaml
data:
  redis-config: "maxmemory 2mb"
```

**Explanation:**
- `redis-config` - Key name (file name in volume)
- `"maxmemory 2mb"` - Redis configuration setting

**What it does:**
```
Limits Redis memory usage to 2 megabytes
Prevents Redis from using all server memory
Important for shared environments!
```

---

### Step 3: Apply ConfigMap 🚀

```bash
kubectl apply -f redis-configmap.yaml
```

**Expected output:**
```
configmap/my-redis-config created
```

---

### Step 4: Verify ConfigMap Created ✅

```bash
kubectl get configmap
```

**Expected output:**
```
NAME              DATA   AGE
my-redis-config   1      10s
```

**Or check details:**
```bash
kubectl describe configmap my-redis-config
```

---

### Step 5: Create Redis Deployment File 🏗️

**Create file:**
```bash
vi redis-deployment.yaml
```

**⚠️ CRITICAL: Note the colon in `redis:alpine`!**

**Paste this content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis-container
        image: redis:alpine
        resources:
          requests:
            cpu: "1"
        ports:
        - containerPort: 6379
        volumeMounts:
        - name: data
          mountPath: /redis-master-data
        - name: redis-config
          mountPath: /redis-master
      volumes:
      - name: data
        emptyDir: {}
      - name: redis-config
        configMap:
          name: my-redis-config
```

**Save:** Press `Esc`, type `:wq`, press `Enter`

---

## 🔍 Understanding Redis Deployment

### ⚠️ CRITICAL: Image Name Format!

**Common mistake:**
```yaml
# ❌ WRONG - Missing colon!
image: redis-alpine

# ✅ CORRECT - With colon!
image: redis:alpine
```

---

### Understanding Image Names

```
Format: [registry/]name:tag

redis:alpine
│     │     │
│     │     └─ Tag (version/variant)
│     └─ Colon separator (CRITICAL!)
└─ Image name

Without colon:
redis-alpine = Kubernetes looks for image named "redis-alpine"
Result: ImagePullBackOff ❌

With colon:
redis:alpine = Image "redis" with tag "alpine"
Result: Success! ✅
```

---

### Why Alpine? 🏔️

```
redis:alpine vs redis:latest

Alpine:
- Smaller size (~5MB base)
- Faster download
- Less disk space
- Security (fewer packages)

Latest:
- Larger (~100MB+)
- More features
- More debugging tools

For production: alpine preferred! ✅
```

---

### Metadata & Replicas

```yaml
metadata:
  name: redis-deployment
spec:
  replicas: 1
```

**Replicas: 1**
```
Why only 1?
- Testing/development ✅
- Simple setup
- Single cache instance

Production might use:
- Redis Cluster (3-6 replicas)
- High availability
- Data replication
```

---

### Selector & Labels

```yaml
selector:
  matchLabels:
    app: redis
template:
  metadata:
    labels:
      app: redis
```

**Must match!**
```
selector.matchLabels
    ↓
template.metadata.labels

Same labels = Connection ✅
Different labels = No pods found ❌
```

---

### Container Configuration

```yaml
containers:
- name: redis-container
  image: redis:alpine
  resources:
    requests:
      cpu: "1"
  ports:
  - containerPort: 6379
```

---

#### CPU Request

```yaml
resources:
  requests:
    cpu: "1"
```

**What it means:**
- Requests 1 CPU core
- Guaranteed minimum
- Ensures performance

**Why 1 CPU:**
```
Redis is CPU-intensive:
- Data processing
- Serialization
- Network handling

1 CPU = Good baseline for testing
```

---

#### Port Configuration

```yaml
ports:
- containerPort: 6379
```

**Port 6379:**
```
Standard Redis port 🔴
Like:
- HTTP: 80
- HTTPS: 443
- MySQL: 3306
- Redis: 6379

Always use standard ports when possible!
```

---

### Volume Mounts

```yaml
volumeMounts:
- name: data
  mountPath: /redis-master-data
- name: redis-config
  mountPath: /redis-master
```

---

#### Data Volume Mount

```yaml
- name: data
  mountPath: /redis-master-data
```

**Purpose:**
```
Storage for Redis data files
Temporary workspace
Cache storage location

EmptyDir = temporary 📁
```

---

#### Config Volume Mount

```yaml
- name: redis-config
  mountPath: /redis-master
```

**Purpose:**
```
Mounts ConfigMap as files
Contains redis-config file
Redis reads config from here

ConfigMap → File in container 📄
```

---

### Volumes Definition

```yaml
volumes:
- name: data
  emptyDir: {}
- name: redis-config
  configMap:
    name: my-redis-config
```

---

#### EmptyDir Volume

```yaml
- name: data
  emptyDir: {}
```

**Characteristics:**
```
✅ Created when pod starts
✅ Fast (uses node's filesystem)
✅ Shared between containers
❌ Deleted when pod deleted

Perfect for caching!
```

---

#### ConfigMap Volume

```yaml
- name: redis-config
  configMap:
    name: my-redis-config
```

**How it works:**
```
1. ConfigMap "my-redis-config" exists
2. Volume references it
3. Mounted at /redis-master
4. ConfigMap data becomes files

Result: redis-config file with "maxmemory 2mb"
```

---

### Step 6: Apply Redis Deployment 🚀

```bash
kubectl apply -f redis-deployment.yaml
```

**Expected output:**
```
deployment.apps/redis-deployment created
```

---

### Step 7: Verify Deployment ✅

```bash
kubectl get deployments
```

**Expected output:**
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
redis-deployment   1/1     1            1           30s
```

**Verify:**
- ✅ READY: `1/1`
- ✅ AVAILABLE: `1`

---

### Step 8: Check Pod Status 🔍

```bash
kubectl get pods
```

**Expected output:**
```
NAME                                READY   STATUS    RESTARTS   AGE
redis-deployment-77bdf6ddd6-vv7tx   1/1     Running   0          45s
```

**Verify:**
- ✅ READY: `1/1`
- ✅ STATUS: `Running`

---

### Troubleshooting: ImagePullBackOff ⚠️

**If you see:**
```
NAME                                READY   STATUS         RESTARTS   AGE
redis-deployment-xxx                0/1     ImagePullBackOff   0      1m
```

**Cause:** Wrong image name!

**Check describe:**
```bash
kubectl describe pod redis-deployment-xxx
```

**Look for:**
```
Failed to pull image "redis-alpine": repository does not exist
```

---

**The problem:**
```
image: redis-alpine  ❌ Missing colon!

Should be:
image: redis:alpine  ✅ With colon!
```

---

**Fix it:**
```bash
# Edit deployment
kubectl edit deployment redis-deployment

# Change:
image: redis-alpine
# To:
image: redis:alpine

# Save and exit
```

**Or edit the file and reapply:**
```bash
vi redis-deployment.yaml
# Fix the image line
kubectl apply -f redis-deployment.yaml
```

---

### Step 9: Describe Pod (Verify Configuration) 🔎

```bash
kubectl describe pod <pod-name>
```

**Replace `<pod-name>` with actual pod name from `kubectl get pods`**

**Check for:**
```
Containers:
  redis-container:
    Image:          redis:alpine  ← ✅ Correct!
    Port:           6379/TCP
    Requests:
      cpu:          1
    Mounts:
      /redis-master from redis-config (rw)
      /redis-master-data from data (rw)

Volumes:
  data:
    Type:       EmptyDir
  redis-config:
    Type:       ConfigMap
    Name:       my-redis-config
```

---

### Step 10: Verify ConfigMap Mounted 📄

**Access pod:**
```bash
kubectl exec -it <pod-name> -- sh
```

**Inside pod, check config file:**
```bash
ls -l /redis-master/
cat /redis-master/redis-config
```

**Expected output:**
```
maxmemory 2mb
```

**Exit pod:**
```bash
exit
```

---

### Step 11: Test Redis Connection 🔴

**Connect to Redis:**
```bash
kubectl exec -it <pod-name> -- redis-cli
```

**Inside Redis CLI:**
```redis
# Check if Redis is running
PING
# Should return: PONG

# Check maxmemory config
CONFIG GET maxmemory
# Should show: 2097152 (2mb in bytes)

# Exit
exit
```

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Create redis-configmap.yaml
   ↓
3. Apply ConfigMap
   ↓
4. Verify ConfigMap created
   ↓
5. Create redis-deployment.yaml
   ↓
6. ⚠️ Verify image: redis:alpine (with colon!)
   ↓
7. Apply deployment
   ↓
8. Check deployment status
   ↓
9. Verify pod running
   ↓
10. Describe pod (check mounts)
   ↓
11. Test ConfigMap mounted
   ↓
12. Test Redis connection
   ↓
✅ Redis deployed and running!
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] Created redis-configmap.yaml
- [ ] ConfigMap: my-redis-config
- [ ] ConfigMap data: maxmemory 2mb
- [ ] Applied ConfigMap
- [ ] Created redis-deployment.yaml
- [ ] Deployment: redis-deployment
- [ ] Image: redis:alpine (WITH colon!)
- [ ] Container: redis-container
- [ ] Replicas: 1
- [ ] CPU request: 1
- [ ] Port: 6379
- [ ] Volume 1: data (EmptyDir) at /redis-master-data
- [ ] Volume 2: redis-config (ConfigMap) at /redis-master
- [ ] Applied deployment
- [ ] Pod status: Running 1/1
- [ ] ConfigMap file visible in pod
- [ ] Redis responds to PING

---

## 🔗 Related Commands

```bash
# ConfigMap operations
kubectl get configmap                        # List ConfigMaps
kubectl get cm                              # Short form
kubectl describe configmap my-redis-config  # Details
kubectl get configmap my-redis-config -o yaml  # Full YAML

# Deployment operations
kubectl get deployments                     # List deployments
kubectl get deploy                          # Short form
kubectl describe deployment redis-deployment  # Details

# Pod operations
kubectl get pods                            # List pods
kubectl describe pod pod-name               # Details
kubectl logs pod-name                       # View logs
kubectl exec -it pod-name -- sh            # Access shell

# Redis operations
kubectl exec -it pod-name -- redis-cli      # Redis CLI
kubectl exec pod-name -- redis-cli PING     # Test Redis

# Debugging
kubectl get events                          # Recent events
kubectl get all                            # All resources
```

---

## 🛠️ Troubleshooting

### Issue: ImagePullBackOff

**Error:**
```
STATUS: ErrImagePull or ImagePullBackOff
```

**Cause:** Wrong image name

**Common mistakes:**
```
❌ redis-alpine (no colon)
❌ redis_alpine (underscore)
❌ redisalpine (no separator)
✅ redis:alpine (correct!)
```

**Fix:**
```bash
kubectl edit deployment redis-deployment
# Change image line to: redis:alpine
```

---

### Issue: ConfigMap Not Found

**Error in describe:**
```
Warning  FailedMount  MountVolume.SetUp failed: configmap "my-redis-config" not found
```

**Check ConfigMap exists:**
```bash
kubectl get configmap
```

**If missing, create it:**
```bash
kubectl apply -f redis-configmap.yaml
```

---

### Issue: CPU Request Not Satisfied

**Error:**
```
FailedScheduling: Insufficient cpu
```

**Cause:** Node doesn't have 1 CPU available

**Check node resources:**
```bash
kubectl describe nodes
```

**Lower CPU request if needed:**
```yaml
resources:
  requests:
    cpu: "500m"  # 0.5 CPU
```

---

### Issue: Pod Stuck in Pending

**Check describe:**
```bash
kubectl describe pod pod-name
```

**Look for Events:**
```
Warning  FailedScheduling  No nodes available
```

**Common causes:**
- Insufficient resources
- Node selector mismatch
- Volume mount issues

---

## 💡 Best Practices

### 1. Always Use Image Tags

```yaml
# ✅ Good - specific version
image: redis:alpine
image: redis:6.2-alpine

# ❌ Bad - no tag
image: redis

# ⚠️ Avoid - unpredictable
image: redis:latest
```

---

### 2. Set Resource Requests

```yaml
# ✅ Good - guaranteed resources
resources:
  requests:
    cpu: "1"
    memory: "512Mi"
```

---

### 3. Use ConfigMaps for Configuration

```yaml
# ✅ Good - external config
configMap:
  name: my-redis-config

# ❌ Bad - hardcoded in image
# Have to rebuild image for changes
```

---

### 4. Label Everything

```yaml
# ✅ Good - organized
labels:
  app: redis
  tier: cache
  environment: dev
```

---

## 🎯 Key Takeaways

1. **Redis** = in-memory cache for performance ⚡
2. **ConfigMap** stores configuration separately 📋
3. **EmptyDir** = temporary storage 📁
4. **Image format** = name:tag (colon critical!) 🖼️
5. **redis:alpine** = lightweight Redis image 🏔️
6. **Port 6379** = standard Redis port 🔴
7. **CPU requests** ensure performance 💪
8. **Volume mounts** provide storage and config 📂
9. **Always verify** image names carefully! ⚠️
10. **Test Redis** with PING command ✅

---

**Day 65 Complete!** 🎉✨

**Remember:** The colon in `redis:alpine` is critical - without it, Kubernetes looks for a non-existent image called "redis-alpine" causing ImagePullBackOff errors!