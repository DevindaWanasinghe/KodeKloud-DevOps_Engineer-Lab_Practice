# Day 67: Deploy Guest Book App on Kubernetes 📖

## Task Overview
Deploy a complete 3-tier Guestbook application with Redis backend and PHP frontend on Kubernetes.

**Architecture:**
- **Backend:** Redis Master (1 replica) + Redis Slave (2 replicas)
- **Frontend:** PHP application (3 replicas)
- **Services:** ClusterIP for backend, NodePort (30009) for frontend

---

## What Are We Doing and Why?

### What is Guestbook App? 

**Guestbook = Simple web application for visitor messages**

```
Think of it like a hotel guest book 

Visitors can:
✍️ Write messages
👀 Read other messages
💾 Messages stored in database

Real-world use:
- Comment systems
- Feedback forms
- Visitor logs
```

---

### The 3-Tier Architecture 

```
          Users (Browser)
              ↓
      Frontend (PHP Web Server)
       3 replicas for high availability
              ↓
      Backend (Redis Database)
       ├── Redis Master (writes)
       └── Redis Slaves (reads)
           2 replicas for load balancing
```

---

### Why This Architecture? 

#### Master-Slave Pattern

```
Redis Master:
- Handles all writes 
- Primary data source
- Single instance

Redis Slaves:
- Handle all reads 👀
- Copy data from master
- Multiple instances (2)

Benefits:
✅ Read performance (2 slaves share load)
✅ High availability (if slave dies, another available)
✅ Data redundancy
```

---

### House Analogy 

```
Backend (Redis):
- Filing cabinet in basement 
- Master = Original files
- Slaves = Photocopies for quick access

Frontend (PHP):
- Front door and lobby 
- Where visitors interact
- Multiple entrances (3 replicas)

Kubernetes:
- Building manager 
- Ensures everything stays running
- Fixes problems automatically
```

---

## Complete Application Architecture

```
Users → NodePort (30009)
    ↓
Frontend Service (ClusterIP)
    ↓
Frontend Pods (3 replicas)
    ├── php-redis-devops container
    └── Connects to backend via DNS

Frontend reads from:
    ↓
Redis-Slave Service (ClusterIP)
    ↓
Redis-Slave Pods (2 replicas)
    └── slave-redis-devops containers

Frontend writes to:
    ↓
Redis-Master Service (ClusterIP)
    ↓
Redis-Master Pod (1 replica)
    └── master-redis-devops container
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

## Phase 1: Backend - Redis Master

### Step 2: Create Redis Master Configuration 

**Create file:**
```bash
vi redis-master.yaml
```

**Paste this content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-master
  labels:
    app: redis
    role: master
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
      role: master
      tier: backend
  template:
    metadata:
      labels:
        app: redis
        role: master
        tier: backend
    spec:
      containers:
      - name: master-redis-devops
        image: redis
        ports:
        - containerPort: 6379
        resources:
          requests:
            cpu: 100m
            memory: 100Mi
---
apiVersion: v1
kind: Service
metadata:
  name: redis-master
  labels:
    app: redis
    role: master
    tier: backend
spec:
  ports:
  - port: 6379
    targetPort: 6379
  selector:
    app: redis
    role: master
    tier: backend
```

---

### Understanding Redis Master

#### Why 1 Replica?

```yaml
replicas: 1
```

**Single master pattern:**
```
Only one master writes data
Prevents data conflicts
Slaves replicate from master

Like: One person writes original document
```

---

#### Labels

```yaml
labels:
  app: redis
  role: master
  tier: backend
```

**Purpose:**
- `app: redis` - Identifies Redis app
- `role: master` - Distinguishes master from slave
- `tier: backend` - Backend component

**Why multiple labels:**
```
Better organization 
Precise selection 
Easy filtering
```

---

#### Container Configuration

```yaml
containers:
- name: master-redis-devops
  image: redis
  ports:
  - containerPort: 6379
```

**Must be exact:**
- Name: `master-redis-devops`
- Image: `redis` (official Redis image)
- Port: `6379` (Redis default)

---

#### Resources

```yaml
resources:
  requests:
    cpu: 100m
    memory: 100Mi
```

**What it means:**
- 100m CPU = 0.1 CPU core
- 100Mi = ~105 MB RAM
- Guaranteed minimum resources

---

### Step 3: Apply Redis Master 

```bash
kubectl apply -f redis-master.yaml
```

**Expected output:**
```
deployment.apps/redis-master created
service/redis-master created
```

---

### Step 4: Verify Redis Master 

```bash
kubectl get pods
```

**Expected:**
```
NAME                            READY   STATUS    RESTARTS   AGE
redis-master-7fddc97c46-d7w54   1/1     Running   0          30s
```

```bash
kubectl get svc redis-master
```

**Expected:**
```
NAME           TYPE        CLUSTER-IP      PORT(S)    AGE
redis-master   ClusterIP   10.96.197.217   6379/TCP   30s
```

---

## 🔵 Phase 2: Backend - Redis Slaves

### Step 5: Create Redis Slave Configuration 

**Create file:**
```bash
vi redis-slave.yaml
```

**Paste this content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-slave
  labels:
    app: redis
    role: slave
    tier: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: redis
      role: slave
      tier: backend
  template:
    metadata:
      labels:
        app: redis
        role: slave
        tier: backend
    spec:
      containers:
      - name: slave-redis-devops
        image: gcr.io/google_samples/gb-redisslave:v3
        ports:
        - containerPort: 6379
        env:
        - name: GET_HOSTS_FROM
          value: dns
        resources:
          requests:
            cpu: 100m
            memory: 100Mi
---
apiVersion: v1
kind: Service
metadata:
  name: redis-slave
  labels:
    app: redis
    role: slave
    tier: backend
spec:
  ports:
  - port: 6379
    targetPort: 6379
  selector:
    app: redis
    role: slave
    tier: backend
```

---

### Understanding Redis Slave

#### Why 2 Replicas?

```yaml
replicas: 2
```

**Benefits:**
```
Load balancing 
- 2 pods share read requests
- If 1 dies, other handles reads

High availability 
- Always at least 1 slave running
- No single point of failure
```

---

#### Special Image

```yaml
image: gcr.io/google_samples/gb-redisslave:v3
```

**Not standard Redis!**
```
Special slave image:
✅ Configured to replicate
✅ Finds master via DNS
✅ Ready for guestbook app

gcr.io = Google Container Registry
```

---

#### Environment Variable

```yaml
env:
- name: GET_HOSTS_FROM
  value: dns
```

**Critical for slave operation!**

**What it does:**
```
Tells slave: "Find Redis master using DNS"

DNS lookup:
1. Looks for service: redis-master
2. Gets IP address
3. Connects to master
4. Starts replication

Without this: Slave doesn't know where master is! ❌
```

---

### Step 6: Apply Redis Slave 

```bash
kubectl apply -f redis-slave.yaml
```

**Expected output:**
```
deployment.apps/redis-slave created
service/redis-slave created
```

---

### Step 7: Verify Redis Slaves 

```bash
kubectl get pods
```

**Expected:**
```
NAME                            READY   STATUS    RESTARTS   AGE
redis-master-7fddc97c46-d7w54   1/1     Running   0          2m
redis-slave-7bcf8b6cc9-pmsvb    1/1     Running   0          30s
redis-slave-7bcf8b6cc9-qdf6h    1/1     Running   0          30s
```

**Verify: 2 slave pods running!**

```bash
kubectl get svc redis-slave
```

**Expected:**
```
NAME          TYPE        CLUSTER-IP      PORT(S)    AGE
redis-slave   ClusterIP   10.96.242.142   6379/TCP   30s
```

---

##  Phase 3: Frontend - PHP Application

### Step 8: Create Frontend Configuration 

**Create file:**
```bash
vi frontend.yaml
```

**Paste this content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
      tier: frontend
  template:
    metadata:
      labels:
        app: guestbook
        tier: frontend
    spec:
      containers:
      - name: php-redis-devops
        image: gcr.io/google-samples/gb-frontend@sha256:a908df8486ff66f2c4daa0d3d8a2fa09846a1fc8efd65649c0109695c7c5cbff
        ports:
        - containerPort: 80
        env:
        - name: GET_HOSTS_FROM
          value: dns
        resources:
          requests:
            cpu: 100m
            memory: 100Mi
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30009
  selector:
    app: guestbook
    tier: frontend
```

---

### Understanding Frontend

#### Why 3 Replicas?

```yaml
replicas: 3
```

**High availability + Load balancing:**
```
3 web servers sharing traffic
If 1 fails, 2 still handle requests
Better performance under load

Like: 3 cashiers at store
```

---

#### Image with SHA256

```yaml
image: gcr.io/google-samples/gb-frontend@sha256:a908df8486ff66f2c4daa0d3d8a2fa09846a1fc8efd65649c0109695c7c5cbff
```

**Why SHA256?**
```
SHA256 = Content hash (fingerprint)

Benefits:
✅ Exact version guaranteed
✅ Immutable (can't change)
✅ Security (verified)

vs tag:
- :latest can change ❌
- @sha256:xxx never changes ✅
```

---

#### Port 80

```yaml
ports:
- containerPort: 80
```

**Standard HTTP port:**
```
Web servers use port 80
No port in URL needed
http://example.com (port 80 implied)
```

---

#### Environment Variable (Again!)

```yaml
env:
- name: GET_HOSTS_FROM
  value: dns
```

**Frontend needs DNS too!**

**What it does:**
```
Tells frontend:
- Find redis-master via DNS (for writes)
- Find redis-slave via DNS (for reads)

DNS resolves:
redis-master → Master service IP
redis-slave → Slave service IPs (load balanced)
```

---

#### NodePort Service

```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30009
```

**External access!**

**Port flow:**
```
User browser
    ↓
http://<node-ip>:30009
    ↓
NodePort: 30009
    ↓
Service Port: 80
    ↓
Container Port: 80
    ↓
PHP Application
```

---

### Step 9: Apply Frontend 

```bash
kubectl apply -f frontend.yaml
```

**Expected output:**
```
deployment.apps/frontend created
service/frontend created
```

---

### Step 10: Verify Frontend 

```bash
kubectl get pods
```

**Initial state:**
```
NAME                            READY   STATUS              RESTARTS   AGE
frontend-778765c6f9-d45n8       0/1     ContainerCreating   0          17s
frontend-778765c6f9-gqc6m       0/1     ContainerCreating   0          17s
frontend-778765c6f9-mt7wq       0/1     ContainerCreating   0          17s
redis-master-7fddc97c46-d7w54   1/1     Running             0          3m
redis-slave-7bcf8b6cc9-pmsvb    1/1     Running             0          2m
redis-slave-7bcf8b6cc9-qdf6h    1/1     Running   0          2m
```

**This is normal! ⏳**

**ContainerCreating means:**
```
1. Pulling image (downloading)
2. Creating container
3. Starting application

Takes 30-60 seconds for large images
```

---

**Wait 1 minute, then check again:**
```bash
kubectl get pods
```

**Final state:**
```
NAME                            READY   STATUS    RESTARTS   AGE
frontend-778765c6f9-d45n8       1/1     Running   0          1m
frontend-778765c6f9-gqc6m       1/1     Running   0          1m
frontend-778765c6f9-mt7wq       1/1     Running   0          1m
redis-master-7fddc97c46-d7w54   1/1     Running   0          4m
redis-slave-7bcf8b6cc9-pmsvb    1/1     Running   0          3m
redis-slave-7bcf8b6cc9-qdf6h    1/1     Running   0          3m
```

**All Running! ✅**

---

### Step 11: Check Services 

```bash
kubectl get svc
```

**Expected:**
```
NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
frontend       NodePort    10.96.124.62    <none>        80:30009/TCP   2m
kubernetes     ClusterIP   10.96.0.1       <none>        443/TCP        20m
redis-master   ClusterIP   10.96.197.217   <none>        6379/TCP       5m
redis-slave    ClusterIP   10.96.242.142   <none>        6379/TCP       4m
```

**Verify:**
- ✅ frontend: NodePort with 30009
- ✅ redis-master: ClusterIP on 6379
- ✅ redis-slave: ClusterIP on 6379

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Create redis-master.yaml
   ↓
3. Deploy Redis Master (1 replica)
   ↓
4. Verify master running
   ↓
5. Create redis-slave.yaml
   ↓
6. Deploy Redis Slaves (2 replicas)
   ↓
7. Verify slaves running
   ↓
8. Create frontend.yaml
   ↓
9. Deploy Frontend (3 replicas)
   ↓
10. Wait for ContainerCreating → Running
   ↓
11. Verify all pods running
   ↓
12. Check services
   ↓
13. Access application via App button
   ↓
✅ Guestbook app deployed!
```

---

## ✅ Final Verification

```bash
# Check all pods (should be 6 total)
kubectl get pods
# 1 master + 2 slaves + 3 frontend = 6 pods ✅

# All should show Running and 1/1
# redis-master: 1 pod
# redis-slave: 2 pods
# frontend: 3 pods

# Check all services
kubectl get svc
# redis-master: ClusterIP ✅
# redis-slave: ClusterIP ✅
# frontend: NodePort 30009 ✅
```

---

### Step 12: Access Guestbook Application 

**Click "App" button in lab interface**

**Or get node IP and access:**
```bash
kubectl get nodes -o wide
# Access: http://<NODE_IP>:30009
```

**Test the application:**
1. Type a message ✍️
2. Click Submit
3. Message appears in list 📋
4. This proves:
   - Frontend working ✅
   - Write to Redis Master ✅
   - Read from Redis Slaves ✅

---

## 🔗 Related Commands

```bash
# View all resources
kubectl get all                          # All resources

# Pods
kubectl get pods -l tier=backend        # Backend pods only
kubectl get pods -l tier=frontend       # Frontend pods only
kubectl describe pod pod-name           # Pod details
kubectl logs pod-name                   # Pod logs

# Services
kubectl get svc                          # All services
kubectl describe svc frontend           # Service details

# Deployments
kubectl get deployments                  # All deployments
kubectl describe deployment frontend    # Deployment details

# Scale
kubectl scale deployment frontend --replicas=5  # Scale frontend
```

---

## 🛠️ Troubleshooting

### Issue: Pods Stuck in ContainerCreating

**Check describe:**
```bash
kubectl describe pod pod-name
```

**Common causes:**
- Pulling large image (wait 1-2 minutes)
- Image pull error (check image name)
- Resource constraints (check node resources)

---

### Issue: Frontend Can't Connect to Redis

**Check DNS:**
```bash
kubectl exec frontend-xxx -- nslookup redis-master
kubectl exec frontend-xxx -- nslookup redis-slave
```

**Should resolve to service IPs**

**Check environment:**
```bash
kubectl exec frontend-xxx -- env | grep GET_HOSTS_FROM
# Should show: GET_HOSTS_FROM=dns
```

---

### Issue: App Not Accessible

**Check service:**
```bash
kubectl get svc frontend
# Verify nodePort: 30009
```

**Check pods:**
```bash
kubectl get pods -l tier=frontend
# All should be Running
```

---

## 💡 Best Practices

### 1. Use Labels for Organization

```yaml
# ✅ Good - clear labels
labels:
  app: redis
  role: master
  tier: backend
```

---

### 2. Set Resource Requests

```yaml
# ✅ Good - prevents resource starvation
resources:
  requests:
    cpu: 100m
    memory: 100Mi
```

---

### 3. Use Multiple Replicas for HA

```yaml
# ✅ Good - high availability
replicas: 3  # Frontend
replicas: 2  # Slaves

# ⚠️ Avoid in production
replicas: 1  # Single point of failure
```

---

## 🎯 Key Takeaways

1. **3-tier architecture** = Frontend + Backend + Database 🏗️
2. **Master-Slave pattern** = Writes to master, reads from slaves 🔄
3. **ClusterIP** for internal services 🔒
4. **NodePort** for external access 🌐
5. **DNS discovery** via GET_HOSTS_FROM=dns 📡
6. **Multiple replicas** = High availability ✅
7. **SHA256 images** = Immutable versions 🔐
8. **ContainerCreating** is normal (wait 1-2 min) ⏳
9. **Labels** organize resources 🏷️
10. **Resource requests** ensure performance 💪

---

**Day 67 Complete!** 🎉✨

**Remember:** The 3-tier architecture with master-slave pattern provides high availability and performance - frontend pods handle user requests while Redis slaves distribute read load!