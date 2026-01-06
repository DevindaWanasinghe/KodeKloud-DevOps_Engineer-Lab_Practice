# Day 49: Deploy Applications with Kubernetes Deployments

## Task Overview
Create a Kubernetes Deployment to manage Nginx application with automatic scaling and self-healing capabilities.

**Requirements:**
- Deployment name: `nginx`
- Image: `nginx:latest` (must specify tag)
- Server: Jump Host (kubectl configured)

---

## ☸️ What is a Deployment?

**Deployment = Kubernetes controller for managing Pods**

**Purpose:**
- Manage multiple replicas of Pods
- Rolling updates
- Rollback capability
- Self-healing (automatic restart)
- Scaling (up/down)

**Pod vs Deployment:**

| Aspect | Pod | Deployment |
|--------|-----|------------|
| **Instances** | Single | Multiple replicas |
| **Self-healing** |  No | Yes |
| **Updates** | Manual | Automated |
| **Rollback** | No | Yes |
| **Scaling** | Manual | Easy (one command) |
| **Use case** | Testing | Production |

---

## 📊 Deployment Architecture

```
Deployment (nginx)
    ↓
ReplicaSet (manages replicas)
    ↓
Pod 1 (nginx-xxx-1)
Pod 2 (nginx-xxx-2)
Pod 3 (nginx-xxx-3)
    ↓
Containers (nginx:latest)
```

**Simple analogy:**
```
Deployment = Factory Manager
ReplicaSet = Production Line
Pods = Products being made
Containers = Actual product
```

---

## Why Use Deployments?

### 1. Self-Healing

```
Pod crashes → Deployment detects → Creates new Pod
```

**Example:**
```bash
# Delete a pod
kubectl delete pod nginx-xxx-1

# Deployment automatically creates new one!
```

---

### 2. Scaling

```bash
# Scale to 5 replicas
kubectl scale deployment nginx --replicas=5

# All 5 pods created automatically
```

---

### 3. Rolling Updates

```bash
# Update image
kubectl set image deployment/nginx nginx=nginx:1.21

# Pods updated one by one (zero downtime)
```

---

### 4. Rollback

```bash
# Something went wrong? Rollback!
kubectl rollout undo deployment/nginx

# Returns to previous version
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | Dynamic | thor | mjolnir123 |

**Important:** kubectl is already configured on jump_host!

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

### Step 2: Verify Kubernetes Connection

```bash
kubectl get nodes
```

**Expected output:**
```
NAME           STATUS   ROLES           AGE   VERSION
master         Ready    control-plane   10d   v1.28.0
node01         Ready    <none>          10d   v1.28.0
node02         Ready    <none>          10d   v1.28.0
```

**Verify:**
- Nodes show `Ready` status
- kubectl command works

---

### Step 3: Generate Deployment YAML

```bash
kubectl create deployment nginx \
  --image=nginx:latest \
  --dry-run=client -o yaml > nginx-deployment.yaml
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl create deployment` | Create deployment |
| `nginx` | Deployment name |
| `--image=nginx:latest` | Container image with tag |
| `--dry-run=client` | Generate only, don't create |
| `-o yaml` | Output as YAML |
| `> nginx-deployment.yaml` | Save to file |

**Why this approach:**
- Creates proper YAML structure
- Can review before applying
- Version controlled
- Reproducible

---

### Understanding create deployment

**What it does:**
```
1. Generates Deployment manifest
   ↓
2. Includes default replicas (1)
   ↓
3. Sets up label selectors
   ↓
4. Configures Pod template
   ↓
5. Saves to file for review
```

---

### Step 4: View Generated YAML

```bash
cat nginx-deployment.yaml
```

**Expected content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: nginx
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx:latest
        name: nginx
        resources: {}
status: {}
```

---

## Understanding Deployment YAML

### apiVersion: apps/v1

```yaml
apiVersion: apps/v1
```

**Why apps/v1:**
- Deployments are in `apps` API group
- v1 is stable version
- Different from Pods (v1 only)

---

### kind: Deployment

```yaml
kind: Deployment
```

**Other kinds:**
- `Pod` - Single instance
- `Deployment` - Managed replicas 
- `StatefulSet` - Stateful apps
- `DaemonSet` - One per node

---

### metadata

```yaml
metadata:
  labels:
    app: nginx
  name: nginx
```

**Fields:**
- `name` - Deployment name (required)
- `labels` - Organize/select deployments
- `namespace` - Logical separation (default if not specified)

---

### spec.replicas

```yaml
spec:
  replicas: 1
```

**What it means:** Number of Pod copies

**Examples:**
```yaml
replicas: 1    # One pod (default)
replicas: 3    # Three pods (high availability)
replicas: 5    # Five pods (high load)
```

---

### spec.selector

```yaml
spec:
  selector:
    matchLabels:
      app: nginx
```

**Purpose:** How Deployment finds its Pods

**Flow:**
```
Deployment looks for Pods with label: app=nginx
    ↓
Finds Pods that match
    ↓
Manages those Pods
```

**Important:** selector must match template labels!

---

### spec.template

```yaml
spec:
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx:latest
        name: nginx
```

**What it is:** Pod template (blueprint)

**Structure:**
```
template
├── metadata (Pod labels)
└── spec (Pod specification)
    └── containers (Container list)
```

---

### Container Specification

```yaml
containers:
- image: nginx:latest
  name: nginx
  resources: {}
```

**Fields:**
- `image` - Docker image to use
- `name` - Container name
- `resources` - CPU/memory limits

---

### Step 5: Optional - Edit YAML

**You can customize before applying:**

```bash
vi nginx-deployment.yaml
```

**Common changes:**

#### Increase Replicas

```yaml
spec:
  replicas: 3    # Changed from 1 to 3
```

---

#### Add Resource Limits

```yaml
containers:
- image: nginx:latest
  name: nginx
  resources:
    requests:
      memory: "64Mi"
      cpu: "250m"
    limits:
      memory: "128Mi"
      cpu: "500m"
```

---

#### Add Port

```yaml
containers:
- image: nginx:latest
  name: nginx
  ports:
  - containerPort: 80
```

---

### Step 6: Apply the Deployment

```bash
kubectl apply -f nginx-deployment.yaml
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl apply` | Create or update |
| `-f` | From file |
| `nginx-deployment.yaml` | Configuration file |

**Expected output:**
```
deployment.apps/nginx created
```

---

### What Happens Behind the Scenes

```
1. kubectl sends YAML to API server
   ↓
2. API server validates configuration
   ↓
3. Deployment controller creates ReplicaSet
   ↓
4. ReplicaSet controller creates Pods
   ↓
5. Scheduler assigns Pods to nodes
   ↓
6. Kubelet on nodes pulls image
   ↓
7. Containers start running
   ↓
8. Deployment becomes ready
```

---

### Step 7: Verify Deployment Created

```bash
kubectl get deployments
```

**Or short form:**
```bash
kubectl get deploy
```

**Expected output:**
```
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   1/1     1            1           10s
```

**Column meanings:**

| Column | Meaning |
|--------|---------|
| NAME | Deployment name |
| READY | Ready pods / Desired pods |
| UP-TO-DATE | Pods with latest config |
| AVAILABLE | Pods ready to serve |
| AGE | Time since creation |

**Verify:**
- Name: `nginx`
- Ready: `1/1`
- UP-TO-DATE: `1`
- AVAILABLE: `1`

---

### Step 8: Check ReplicaSet

```bash
kubectl get replicasets
```

**Or short form:**
```bash
kubectl get rs
```

**Expected output:**
```
NAME               DESIRED   CURRENT   READY   AGE
nginx-5d5dd5d4b4   1         1         1       20s
```

**What it shows:**
- Deployment created ReplicaSet
- ReplicaSet name includes hash
- Managing 1 Pod

---

### Step 9: Check Pods

```bash
kubectl get pods
```

**Expected output:**
```
NAME                     READY   STATUS    RESTARTS   AGE
nginx-5d5dd5d4b4-x7k9m   1/1     Running   0          30s
```

**Pod name structure:**
```
nginx-5d5dd5d4b4-x7k9m
│     │          │
│     │          └─ Random suffix
│     └─ ReplicaSet hash
└─ Deployment name
```

**Verify:**
- STATUS: `Running`
- READY: `1/1`

---

### Step 10: Get Detailed Deployment Info

```bash
kubectl describe deployment nginx
```

**Shows:**
```
Name:                   nginx
Namespace:              default
CreationTimestamp:      Thu, 26 Dec 2023 12:00:00 +0000
Labels:                 app=nginx
Selector:               app=nginx
Replicas:               1 desired | 1 updated | 1 total | 1 available
StrategyType:           RollingUpdate
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx
  Containers:
   nginx:
    Image:        nginx:latest
    Port:         <none>
    Host Port:    <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
Events:
  Type    Reason             Age   Message
  ----    ------             ----  -------
  Normal  ScalingReplicaSet  1m    Scaled up replica set nginx-xxx to 1
```

---

### Step 11: View Pod Logs

```bash
# Get pod name
kubectl get pods

# View logs
kubectl logs nginx-5d5dd5d4b4-x7k9m
```

**Expected output:**
```
/docker-entrypoint.sh: Configuration complete; ready for start up
2023/12/26 12:00:00 [notice] 1#1: using the "epoll" event method
2023/12/26 12:00:00 [notice] 1#1: nginx/1.25.3
2023/12/26 12:00:00 [notice] 1#1: start worker processes
```

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Verify kubectl connection
   ↓
3. Generate deployment YAML
   ↓
4. Save to file
   ↓
5. Review YAML (optional)
   ↓
6. Edit if needed (optional)
   ↓
7. Apply configuration
   ↓
8. Verify deployment created
   ↓
9. Check replicaset
   ↓
10. Check pods running
   ↓
11. View deployment details
   ↓
✅ Deployment successfully created
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] kubectl get nodes works
- [ ] Generated deployment YAML
- [ ] Applied configuration
- [ ] Deployment created (kubectl get deploy)
- [ ] Deployment name: nginx
- [ ] Ready: 1/1
- [ ] UP-TO-DATE: 1
- [ ] AVAILABLE: 1
- [ ] ReplicaSet created
- [ ] Pod running
- [ ] Pod status: Running
- [ ] Image: nginx:latest

---

## 🔗 Related Commands

```bash
# Deployment operations
kubectl get deployments                  # List deployments
kubectl get deploy nginx                 # Specific deployment
kubectl describe deploy nginx            # Detailed info
kubectl delete deploy nginx              # Delete deployment

# Scaling
kubectl scale deployment nginx --replicas=3    # Scale to 3
kubectl scale deployment nginx --replicas=1    # Scale down

# Updates
kubectl set image deployment/nginx nginx=nginx:1.21    # Update image
kubectl rollout status deployment/nginx                # Check rollout
kubectl rollout history deployment/nginx               # View history
kubectl rollout undo deployment/nginx                  # Rollback

# ReplicaSet operations
kubectl get replicasets                  # List replicasets
kubectl get rs                           # Short form
kubectl describe rs nginx-xxx            # Details

# Pod operations
kubectl get pods                         # List pods
kubectl get pods -l app=nginx           # Filter by label
kubectl logs nginx-xxx                   # View logs
kubectl exec -it nginx-xxx -- bash      # Access container

# YAML operations
kubectl get deploy nginx -o yaml        # View as YAML
kubectl edit deploy nginx               # Edit in editor
```

---

## 🛠️ Troubleshooting

### Issue: Deployment not creating Pods

**Check deployment:**
```bash
kubectl describe deployment nginx
```

**Look for:**
- Events section
- Error messages
- Image pull status

---

### Issue: Pods stuck in Pending

**Check pods:**
```bash
kubectl describe pod nginx-xxx
```

**Common causes:**
- Insufficient resources
- No available nodes
- Volume mount issues

**Solution:**
```bash
# Check node resources
kubectl describe nodes

# Check events
kubectl get events --sort-by='.lastTimestamp'
```

---

### Issue: ImagePullBackOff

**Symptom:**
```
NAME                     READY   STATUS             RESTARTS   AGE
nginx-5d5dd5d4b4-x7k9m   0/1     ImagePullBackOff   0          1m
```

**Causes:**
- Image doesn't exist
- Wrong tag
- Registry authentication

**Solution:**
```bash
# Check image
docker pull nginx:latest

# Or use correct tag
kubectl set image deployment/nginx nginx=nginx:1.25
```

---

### Issue: CrashLoopBackOff

**Check logs:**
```bash
kubectl logs nginx-xxx
```

**Common causes:**
- Application error
- Missing configuration
- Port conflict

---

## 💡 Best Practices

### 1. Always Specify Image Tags

```yaml
# ✅ Good - specific version
image: nginx:1.25

# ⚠️ Avoid - latest tag
image: nginx:latest
```

---

### 2. Set Resource Limits

```yaml
# ✅ Good - prevents resource hogging
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```

---

### 3. Use Multiple Replicas

```yaml
# ✅ Good - high availability
replicas: 3

# ⚠️ Avoid in production
replicas: 1
```

---

### 4. Configure Liveness/Readiness Probes

```yaml
# ✅ Good - health checks
livenessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

### 5. Use Labels Effectively

```yaml
# ✅ Good - organized
metadata:
  labels:
    app: nginx
    environment: production
    version: v1.0
```

---

## 🎯 Deployment vs Pod Comparison

| Feature | Pod | Deployment |
|---------|-----|------------|
| **Replicas** | 1 only | Multiple |
| **Self-healing** | No | Yes |
| **Rolling updates** | No | Yes |
| **Rollback** |  No | Yes |
| **Scaling** | Manual only | Easy |
| **Use case** | Testing, Jobs | Production apps |
| **Created by** | Manual | Controller |

---

## 🎯 Advanced Operations

### Scale Deployment

```bash
# Scale up
kubectl scale deployment nginx --replicas=5

# Verify
kubectl get pods
# Shows 5 pods
```

---

### Update Image

```bash
# Update to specific version
kubectl set image deployment/nginx nginx=nginx:1.25

# Check rollout status
kubectl rollout status deployment/nginx
```

---

### Rollback

```bash
# View rollout history
kubectl rollout history deployment/nginx

# Rollback to previous
kubectl rollout undo deployment/nginx

# Rollback to specific revision
kubectl rollout undo deployment/nginx --to-revision=2
```

---

### Pause/Resume Rollout

```bash
# Pause (make multiple changes)
kubectl rollout pause deployment/nginx

# Make changes
kubectl set image deployment/nginx nginx=nginx:1.25
kubectl set resources deployment/nginx -c=nginx --limits=cpu=500m

# Resume
kubectl rollout resume deployment/nginx
```

---

## 🎯 Key Takeaways

1. **Deployments** manage multiple Pod replicas
2. **Self-healing** automatically replaces failed Pods
3. **ReplicaSet** created automatically by Deployment
4. **Rolling updates** update Pods one by one
5. **Rollback** capability for failed updates
6. **Scaling** easy with single command
7. **--dry-run=client** generates YAML for review
8. **kubectl apply** creates or updates resources
9. **kubectl get deploy** shows deployment status
10. **Production apps** should use Deployments, not bare Pods

---

**Day 49 Complete!** 🚀✨

**Remember:** Deployments are the standard way to run applications in Kubernetes - they provide self-healing, scaling, and zero-downtime updates!