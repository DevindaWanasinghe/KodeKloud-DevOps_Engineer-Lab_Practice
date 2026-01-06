# Day 48: Deploy Pods in Kubernetes Cluster

## Task Overview
Create a Kubernetes pod running an Apache HTTP server with specific configurations.

**Requirements:**
- Pod name: `pod-httpd`
- Container name: `httpd-container`
- Image: `httpd:latest`
- Label: `app=httpd_app`
- Server: Jump Host (kubectl configured)

---

## ☸️ What is Kubernetes?

**Kubernetes (K8s) = Container orchestration platform**

**Purpose:**
- Automate container deployment
- Scale applications
- Manage containerized apps
- Self-healing capabilities
- Load balancing

**Key concepts:**
```
Cluster (Kubernetes Environment)
    ↓
Nodes (Machines running containers)
    ↓
Pods (Smallest deployable units)
    ↓
Containers (Running applications)
```

---

## 🎯 What is a Pod?

**Pod = Smallest deployable unit in Kubernetes**

**Characteristics:**
- Contains one or more containers
- Shares network and storage
- Has unique IP address
- Scheduled on nodes

**Simple analogy:**
```
Pod = House
Container = Room in the house
All rooms share same address (IP)
```

---

## Pod Structure

```
pod-httpd (Pod)
    ↓
Labels: app=httpd_app
    ↓
httpd-container (Container)
    ↓
Image: httpd:latest
    ↓
Port: 80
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

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl` | Kubernetes command-line tool |
| `get` | Retrieve resources |
| `nodes` | Type of resource (machines) |

**Expected output:**
```
NAME           STATUS   ROLES           AGE   VERSION
master         Ready    control-plane   10d   v1.28.0
node01         Ready    <none>          10d   v1.28.0
```

**Verify:**
- Nodes show `Ready` status
- kubectl command works
- Connected to cluster

---

### Understanding kubectl

**kubectl = Kubernetes Controller**

**Think of it as:**
```
kubectl = TV Remote Control 📺
Kubernetes Cluster = TV

Remote sends commands → TV responds
kubectl sends commands → Cluster responds
```

**Common commands:**
```bash
kubectl get       # List resources
kubectl create    # Create resources
kubectl apply     # Apply configuration
kubectl delete    # Delete resources
kubectl describe  # Show details
```

---

### Step 3: Generate Pod YAML (Best Practice)

```bash
kubectl run pod-httpd \
  --image=httpd:latest \
  --labels="app=httpd_app" \
  --restart=Never \
  --port=80 \
  --dry-run=client -o yaml > pod-httpd.yaml
```

**Command breakdown:**

| Flag | Value | Purpose |
|------|-------|---------|
| `kubectl run` | - | Create pod |
| `pod-httpd` | Pod name | Name of pod |
| `--image` | `httpd:latest` | Container image |
| `--labels` | `app=httpd_app` | Attach label |
| `--restart` | `Never` | Creates pod (not deployment) |
| `--port` | `80` | Container port |
| `--dry-run=client` | - | Don't create, just generate |
| `-o yaml` | - | Output format |
| `> pod-httpd.yaml` | - | Save to file |

---

### Understanding Each Flag

#### --image=httpd:latest

```
--image=httpd:latest
        │     │
        │     └─ Tag (version)
        └─ Image name
```

**What it does:** Specifies Docker image to use

---

#### --labels="app=httpd_app"

```
--labels="app=httpd_app"
          │   │
          │   └─ Label value
          └─ Label key
```

**What it does:** Adds metadata for organizing/selecting pods

**Use cases:**
- Group related pods
- Select pods for services
- Filter pods

---

#### --restart=Never

```
--restart=Never
```

**Options:**

| Value | Creates | Use |
|-------|---------|-----|
| `Never` | Pod | Single instance |
| `Always` | Deployment | Multiple replicas |
| `OnFailure` | Job | Run until success |

**Important:** Must be `Never` for pods!

---

#### --dry-run=client

```
--dry-run=client
```

**What it does:**
- Generates configuration
- **Doesn't** create resources
- Tests command validity
- Perfect for creating YAML

**Think of it as:** Preview mode 👀

---

#### -o yaml

```
-o yaml
```

**Output formats:**

| Format | Use |
|--------|-----|
| `yaml` | Human-readable config |
| `json` | Machine-readable |
| `wide` | Extra columns |
| `name` | Just names |

---

#### > pod-httpd.yaml

```
> pod-httpd.yaml
│ │
│ └─ Filename
└─ Redirect output to file
```

**What it does:** Saves output to file instead of screen

---

### Step 4: View Generated YAML

```bash
cat pod-httpd.yaml
```

**Expected content:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    app: httpd_app
  name: pod-httpd
spec:
  containers:
  - image: httpd:latest
    name: pod-httpd
    ports:
    - containerPort: 80
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Never
status: {}
```

---

### Understanding YAML Structure

#### apiVersion

```yaml
apiVersion: v1
```

**What it means:** Which Kubernetes API version to use

**Common versions:**
- `v1` - Core objects (Pods, Services)
- `apps/v1` - Deployments, StatefulSets
- `batch/v1` - Jobs, CronJobs

---

#### kind

```yaml
kind: Pod
```

**What it means:** Type of Kubernetes object

**Common kinds:**
- `Pod` - Single instance
- `Deployment` - Multiple replicas
- `Service` - Network endpoint
- `ConfigMap` - Configuration data

---

#### metadata

```yaml
metadata:
  labels:
    app: httpd_app
  name: pod-httpd
```

**What it means:** Information about the object

**Fields:**
- `name` - Object name (must be unique)
- `labels` - Key-value pairs for organization
- `annotations` - Additional metadata

---

#### spec

```yaml
spec:
  containers:
  - image: httpd:latest
    name: pod-httpd
    ports:
    - containerPort: 80
```

**What it means:** Desired state specification

**For pods:**
- `containers` - List of containers
- `volumes` - Storage mounts
- `restartPolicy` - Restart behavior

---

### Step 5: Edit YAML to Set Container Name

**The generated YAML has container name as `pod-httpd`, but requirement is `httpd-container`**

```bash
vi pod-httpd.yaml
```

**Or:**
```bash
nano pod-httpd.yaml
```

---

**Find this section:**
```yaml
spec:
  containers:
  - image: httpd:latest
    name: pod-httpd        # ← Change this
    ports:
    - containerPort: 80
```

**Change to:**
```yaml
spec:
  containers:
  - image: httpd:latest
    name: httpd-container  # ← Required name
    ports:
    - containerPort: 80
```

**Save and exit:**
- vi: Press `Esc`, type `:wq`, press Enter
- nano: Press `Ctrl+O`, press Enter, press `Ctrl+X`

---

### Complete Correct YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: httpd_app
  name: pod-httpd
spec:
  containers:
  - image: httpd:latest
    name: httpd-container
    ports:
    - containerPort: 80
  restartPolicy: Never
```

---

### Step 6: Verify YAML File

```bash
cat pod-httpd.yaml
```

**Check:**
- Pod name: `pod-httpd`
- Container name: `httpd-container`
- Image: `httpd:latest`
- Label: `app: httpd_app`
- Port: `80`

---

### Step 7: Apply the Pod Configuration

```bash
kubectl apply -f pod-httpd.yaml
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl` | Kubernetes CLI tool |
| `apply` | Create or update resources |
| `-f` | From file |
| `pod-httpd.yaml` | Configuration file |

---

### Understanding kubectl apply

**What it does:**
```
1. Read YAML file
   ↓
2. Parse configuration
   ↓
3. Send to Kubernetes API
   ↓
4. Kubernetes creates pod
   ↓
5. Scheduler assigns to node
   ↓
6. Node pulls image
   ↓
7. Container starts
```

**Expected output:**
```
pod/pod-httpd created
```

---

### apply vs create

| Command | Behavior | Use |
|---------|----------|-----|
| `apply` | Create or update | Recommended |
| `create` | Only create | One-time use |

**apply advantages:**
- Idempotent (safe to run multiple times)
- Updates existing resources
- Better for automation

---

### Step 8: Verify Pod Created

```bash
kubectl get pods
```

**Expected output:**
```
NAME        READY   STATUS    RESTARTS   AGE
pod-httpd   1/1     Running   0          10s
```

**Column meanings:**

| Column | Meaning |
|--------|---------|
| NAME | Pod name |
| READY | Containers ready/total |
| STATUS | Current state |
| RESTARTS | Number of restarts |
| AGE | Time since creation |

**Verify:**
- Name: `pod-httpd`
- Ready: `1/1` (1 container ready out of 1)
- Status: `Running`

---

### Pod Status Values

| Status | Meaning |
|--------|---------|
| `Pending` | Being scheduled |
| `ContainerCreating` | Pulling image/starting |
| `Running` | All containers running |
| `Succeeded` | Completed successfully |
| `Failed` | Terminated with error |
| `CrashLoopBackOff` | Repeatedly crashing |

---

### Step 9: Get Detailed Pod Information

```bash
kubectl describe pod pod-httpd
```

**Shows:**
```
Name:             pod-httpd
Namespace:        default
Priority:         0
Service Account:  default
Node:             node01/172.16.238.11
Labels:           app=httpd_app
Status:           Running
IP:               10.244.1.5
Containers:
  httpd-container:
    Container ID:   containerd://abc123...
    Image:          httpd:latest
    Port:           80/TCP
    State:          Running
    Ready:          True
Events:
  Type    Reason     Age   Message
  ----    ------     ----  -------
  Normal  Scheduled  30s   Successfully assigned default/pod-httpd to node01
  Normal  Pulling    29s   Pulling image "httpd:latest"
  Normal  Pulled     25s   Successfully pulled image
  Normal  Created    25s   Created container httpd-container
  Normal  Started    24s   Started container httpd-container
```

---

### Step 10: Check Pod Labels

```bash
kubectl get pods --show-labels
```

**Expected output:**
```
NAME        READY   STATUS    RESTARTS   AGE   LABELS
pod-httpd   1/1     Running   0          1m    app=httpd_app
```

**Verify:**
- Label: `app=httpd_app`

---

### Step 11: Filter Pods by Label

```bash
kubectl get pods -l app=httpd_app
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `-l` | Label selector |
| `app=httpd_app` | Label to match |

**Expected output:**
```
NAME        READY   STATUS    RESTARTS   AGE
pod-httpd   1/1     Running   0          2m
```

---

### Step 12: Check Container Name

```bash
kubectl get pod pod-httpd -o jsonpath='{.spec.containers[0].name}'
```

**Expected output:**
```
httpd-container
```

**Verify:**
- Container name: `httpd-container`

---

### Step 13: View Pod Logs (Optional)

```bash
kubectl logs pod-httpd
```

**Expected output:**
```
AH00558: httpd: Could not reliably determine the server's fully qualified domain name
[mpm_event:notice] [pid 1:tid 139876543210] AH00489: Apache/2.4.58 (Unix) configured
[core:notice] [pid 1:tid 139876543210] AH00094: Command line: 'httpd -D FOREGROUND'
```

**Shows:**
- Apache started successfully
- Running in foreground mode
- Ready to serve requests

---

### Step 14: Execute Command in Pod (Optional)

```bash
kubectl exec -it pod-httpd -- /bin/bash
```

**Inside pod:**
```bash
# Check Apache version
httpd -v

# Check running processes
ps aux

# Exit
exit
```

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Verify kubectl connection
   ↓
3. Generate pod YAML (dry-run)
   ↓
4. Save to pod-httpd.yaml
   ↓
5. Edit container name
   ↓
6. Verify YAML correct
   ↓
7. Apply configuration
   ↓
8. Verify pod created
   ↓
9. Check pod status (Running)
   ↓
10. Verify labels
   ↓
11. Check container name
   ↓
✅ Pod deployed successfully
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] kubectl get nodes works
- [ ] Generated pod YAML
- [ ] Edited container name to httpd-container
- [ ] Applied configuration
- [ ] Pod created (kubectl get pods)
- [ ] Pod status: Running
- [ ] Ready: 1/1
- [ ] Pod name: pod-httpd
- [ ] Container name: httpd-container
- [ ] Image: httpd:latest
- [ ] Label: app=httpd_app
- [ ] Port: 80

---

## 🔗 Related Commands

```bash
# Pod operations
kubectl get pods                         # List pods
kubectl get pods -o wide                 # With more details
kubectl get pod pod-httpd               # Specific pod
kubectl describe pod pod-httpd          # Detailed info
kubectl logs pod-httpd                  # View logs
kubectl logs -f pod-httpd               # Follow logs
kubectl exec -it pod-httpd -- bash      # Access container

# Label operations
kubectl get pods --show-labels          # Show all labels
kubectl get pods -l app=httpd_app       # Filter by label
kubectl label pod pod-httpd env=prod    # Add label
kubectl label pod pod-httpd env-        # Remove label

# Pod management
kubectl delete pod pod-httpd            # Delete pod
kubectl delete -f pod-httpd.yaml        # Delete from file
kubectl get pods --watch                # Watch for changes

# Output formats
kubectl get pods -o yaml                # YAML format
kubectl get pods -o json                # JSON format
kubectl get pods -o name                # Just names
kubectl get pods -o wide                # Extra columns
```

---

## 🛠️ Troubleshooting

### Issue: Pod stuck in Pending

**Check:**
```bash
kubectl describe pod pod-httpd
```

**Look for:**
- `Events` section at bottom
- Common causes: No available nodes, resource constraints

**Solution:**
```bash
# Check node status
kubectl get nodes

# Check events
kubectl get events --sort-by='.lastTimestamp'
```

---

### Issue: Pod stuck in ContainerCreating

**Check:**
```bash
kubectl describe pod pod-httpd
```

**Common causes:**
- Pulling image (may take time)
- Image pull error
- Volume mount issues

**Solution:**
```bash
# Wait for image pull
# Or check events
kubectl describe pod pod-httpd | grep -A 5 Events
```

---

### Issue: Image pull error

**Error in describe:**
```
Failed to pull image "httpd:latest": rpc error
```

**Solution:**
```bash
# Check if image exists
docker pull httpd:latest

# Or use specific tag
# Edit YAML: httpd:2.4
```

---

### Issue: CrashLoopBackOff

**Status shows:**
```
pod-httpd   0/1     CrashLoopBackOff   3          2m
```

**Check logs:**
```bash
kubectl logs pod-httpd
```

**Common causes:**
- Application error
- Missing configuration
- Port already in use

---

### Issue: Container name wrong

**Check:**
```bash
kubectl get pod pod-httpd -o yaml | grep name
```

**If wrong:**
```bash
# Delete pod
kubectl delete pod pod-httpd

# Fix YAML
vi pod-httpd.yaml

# Apply again
kubectl apply -f pod-httpd.yaml
```

---

## 💡 Best Practices

### 1. Always Use YAML Files

```bash
# ✅ Good - reproducible
kubectl apply -f pod-httpd.yaml

# ⚠️ Works but not ideal
kubectl run pod-httpd --image=httpd:latest
```

---

### 2. Use --dry-run for YAML Generation

```bash
# ✅ Good - generate then edit
kubectl run pod-httpd --image=httpd:latest --dry-run=client -o yaml > pod.yaml

# ❌ Bad - create directly
kubectl run pod-httpd --image=httpd:latest
```

---

### 3. Add Meaningful Labels

```yaml
# ✅ Good - descriptive labels
labels:
  app: httpd_app
  environment: production
  version: v1.0

# ⚠️ Minimal
labels:
  app: httpd_app
```

---

### 4. Specify Image Tags

```yaml
# ✅ Good - specific version
image: httpd:2.4

# ⚠️ Acceptable but not ideal
image: httpd:latest
```

---

### 5. Set Resource Limits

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

## 🎯 Key Takeaways

1. **kubectl** is Kubernetes command-line tool
2. **Pods** are smallest deployable units
3. **--dry-run=client** generates YAML without creating
4. **-o yaml** outputs in YAML format
5. **kubectl apply** creates or updates resources
6. **Labels** organize and select pods
7. **Container name** must be set manually in YAML
8. **--restart=Never** creates pod (not deployment)
9. **kubectl get pods** shows pod status
10. **kubectl describe** shows detailed information

---

## 📚 Kubernetes Hierarchy

```
Cluster
  ↓
Namespace (default)
  ↓
Pod (pod-httpd)
  ↓
Container (httpd-container)
  ↓
Process (httpd)
```

---

**Day 48 Complete!** ☸️✨

**Remember:** Always use YAML files for Kubernetes resources - they're version-controllable, reproducible, and the industry standard!