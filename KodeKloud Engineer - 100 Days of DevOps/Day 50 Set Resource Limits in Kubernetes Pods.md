# Day 50: Set Resource Limits in Kubernetes Pods

## Task Overview
Create a Kubernetes Pod with specific CPU and memory resource requests and limits to prevent resource exhaustion.

**Requirements:**
- Pod name: `httpd-pod`
- Container name: `httpd-container`
- Image: `httpd:latest`
- Memory Request: `15Mi`
- Memory Limit: `20Mi`
- CPU Request: `100m`
- CPU Limit: `100m`
- Server: Jump Host (kubectl configured)

---

## What are Resource Limits?

**Resource Limits = Constraints on CPU and Memory usage**

**Purpose:**
- Prevent resource hogging
- Ensure fair resource sharing
- Protect cluster from crashes
- Enable efficient scheduling
- Guarantee minimum resources

**Simple analogy:**
```
Kubernetes Cluster = Hotel
Nodes = Floors
Pods = Rooms

Requests = "I need at least 2 beds"
Limits = "Maximum 5 people allowed"
```

---

## Requests vs Limits

| Aspect | Requests | Limits |
|--------|----------|--------|
| **Purpose** | Minimum guaranteed | Maximum allowed |
| **Scheduling** | Used by scheduler | Not used |
| **Enforcement** | Guaranteed | Hard limit |
| **Exceeding** | N/A | Pod killed/throttled |
| **Required** | No (but recommended) | No (but recommended) |

---

## Understanding CPU and Memory

### CPU (Compute)

**Units:**
```
1 CPU = 1000 millicores (m)
100m = 0.1 CPU
500m = 0.5 CPU
1000m = 1 CPU
```

**What happens:**
- **Below limit:** Container runs normally
- **At limit:** Container throttled (slowed down)
- **Cannot exceed:** CPU throttling prevents it

---

### Memory (RAM)

**Units:**
```
Ki = Kibibyte (1024 bytes)
Mi = Mebibyte (1024 KiB)
Gi = Gibibyte (1024 MiB)

15Mi = 15 × 1024 × 1024 bytes = 15,728,640 bytes
```

**What happens:**
- **Below limit:** Container runs normally
- **At limit:** Warning
- **Exceeds limit:** Container killed (OOMKilled)

---

## Resource Behavior

### CPU Throttling

```
Request: 100m (guaranteed)
Limit: 100m (maximum)

Usage:
0-100m     ✅ Normal
100m       ⚠️ Throttled
>100m      ❌ Prevented
```

---

### Memory Eviction

```
Request: 15Mi (guaranteed)
Limit: 20Mi (maximum)

Usage:
0-15Mi     ✅ Normal (in request)
15-20Mi    ✅ OK (between request/limit)
20Mi       ⚠️ Warning
>20Mi      ❌ OOMKilled (Out of Memory)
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

---

### Step 3: Create Pod YAML File

```bash
vi httpd-pod.yaml
```

**Or using cat:**
```bash
cat > httpd-pod.yaml <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: httpd-pod
spec:
  containers:
  - name: httpd-container
    image: httpd:latest
    resources:
      requests:
        memory: "15Mi"
        cpu: "100m"
      limits:
        memory: "20Mi"
        cpu: "100m"
EOF
```

---

### Complete YAML Content

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: httpd-pod
spec:
  containers:
  - name: httpd-container
    image: httpd:latest
    resources:
      requests:
        memory: "15Mi"
        cpu: "100m"
      limits:
        memory: "20Mi"
        cpu: "100m"
```

---

## Understanding the YAML

### apiVersion: v1

```yaml
apiVersion: v1
```

**Why v1:** Pods are core resources in v1 API

---

### kind: Pod

```yaml
kind: Pod
```

**What it means:** Creating a Pod (not Deployment)

---

### metadata

```yaml
metadata:
  name: httpd-pod
```

**Fields:**
- `name` - Pod name (must be unique)
- `labels` - Optional (not required here)
- `annotations` - Optional metadata

---

### spec

```yaml
spec:
  containers:
  - name: httpd-container
    image: httpd:latest
    resources:
      requests:
        memory: "15Mi"
        cpu: "100m"
      limits:
        memory: "20Mi"
        cpu: "100m"
```

---

### Container Name

```yaml
- name: httpd-container
```

**Must be:** `httpd-container` (exact requirement)

---

### Image

```yaml
image: httpd:latest
```

**Format:** `image:tag`

**Must specify:** `:latest` tag explicitly

---

### Resources Section

```yaml
resources:
  requests:
    memory: "15Mi"
    cpu: "100m"
  limits:
    memory: "20Mi"
    cpu: "100m"
```

---

### Requests

```yaml
requests:
  memory: "15Mi"
  cpu: "100m"
```

**What it means:**
- "I need at least 15Mi memory"
- "I need at least 100m (0.1) CPU"

**Used for:**
- Scheduler decisions
- Guaranteed resources
- QoS classification

---

### Limits

```yaml
limits:
  memory: "20Mi"
  cpu: "100m"
```

**What it means:**
- "Don't let me use more than 20Mi memory"
- "Don't let me use more than 100m CPU"

**Enforcement:**
- Memory: Kill if exceeded (OOMKilled)
- CPU: Throttle if exceeded

---

### Why Quotes?

```yaml
memory: "15Mi"    # With quotes
cpu: "100m"       # With quotes

# vs

memory: 15Mi      # May work but not standard
cpu: 100m         # May work but not standard
```

**Best practice:** Always use quotes for resource values

---

### Step 4: Verify YAML File

```bash
cat httpd-pod.yaml
```

**Check for:**
- Pod name: `httpd-pod`
- Container name: `httpd-container`
- Image: `httpd:latest`
- Memory request: `15Mi`
- Memory limit: `20Mi`
- CPU request: `100m`
- CPU limit: `100m`
- Proper indentation (spaces, not tabs)

---

### Step 5: Validate YAML Syntax

```bash
kubectl apply -f httpd-pod.yaml --dry-run=client
```

**Expected:**
```
pod/httpd-pod created (dry run)
```

**If errors:** Fix YAML syntax

---

### Step 6: Apply the Pod Configuration

```bash
kubectl apply -f httpd-pod.yaml
```

**Expected output:**
```
pod/httpd-pod created
```

---

### What Happens

```
1. kubectl reads YAML
   ↓
2. Validates configuration
   ↓
3. Sends to API server
   ↓
4. Scheduler evaluates requests
   ↓
5. Finds node with 15Mi memory + 100m CPU
   ↓
6. Assigns pod to node
   ↓
7. Kubelet pulls image
   ↓
8. Creates container with limits
   ↓
9. Container starts
```

---

### Step 7: Verify Pod Created

```bash
kubectl get pods
```

**Expected output:**
```
NAME        READY   STATUS    RESTARTS   AGE
httpd-pod   1/1     Running   0          10s
```

**Verify:**
- Name: `httpd-pod`
- Ready: `1/1`
- Status: `Running`

---

### Pod Status Values

| Status | Meaning | Action |
|--------|---------|--------|
| `Pending` | Being scheduled | Wait |
| `ContainerCreating` | Pulling image | Wait |
| `Running` | All good  | None |
| `CrashLoopBackOff` | Container crashing | Check logs |
| `OOMKilled` | Out of memory | Increase limits |

---

### Step 8: Describe Pod (Detailed Info)

```bash
kubectl describe pod httpd-pod
```

**Look for Containers section:**
```
Containers:
  httpd-container:
    Container ID:   containerd://abc123...
    Image:          httpd:latest
    Image ID:       docker.io/library/httpd@sha256:...
    Port:           <none>
    Host Port:      <none>
    State:          Running
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     100m
      memory:  20Mi
    Requests:
      cpu:        100m
      memory:     15Mi
    Environment:  <none>
```

**Verify:**
- Limits: cpu: `100m`, memory: `20Mi`
- Requests: cpu: `100m`, memory: `15Mi`

---

### Step 9: Get Resource Information

```bash
kubectl get pod httpd-pod -o yaml | grep -A 10 resources
```

**Expected output:**
```yaml
    resources:
      limits:
        cpu: 100m
        memory: 20Mi
      requests:
        cpu: 100m
        memory: 15Mi
```

---

### Step 10: Check Pod Resource Usage

```bash
kubectl top pod httpd-pod
```

**Expected output:**
```
NAME        CPU(cores)   MEMORY(bytes)
httpd-pod   1m           8Mi
```

**Shows:**
- Current CPU usage: `1m` (well under 100m limit)
- Current memory: `8Mi` (under 15Mi request)

**Note:** Requires metrics-server installed

---

### Step 11: View Events

```bash
kubectl get events --sort-by='.lastTimestamp' | grep httpd-pod
```

**Expected:**
```
10s    Normal   Scheduled   pod/httpd-pod   Successfully assigned default/httpd-pod to node01
9s     Normal   Pulling     pod/httpd-pod   Pulling image "httpd:latest"
5s     Normal   Pulled      pod/httpd-pod   Successfully pulled image
5s     Normal   Created     pod/httpd-pod   Created container httpd-container
4s     Normal   Started     pod/httpd-pod   Started container httpd-container
```

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Verify kubectl connection
   ↓
3. Create httpd-pod.yaml
   ↓
4. Set pod name and container name
   ↓
5. Set image (httpd:latest)
   ↓
6. Add resources section
   ↓
7. Set requests (memory/cpu)
   ↓
8. Set limits (memory/cpu)
   ↓
9. Verify YAML syntax
   ↓
10. Apply configuration
   ↓
11. Verify pod running
   ↓
12. Check resource limits
   ↓
✅ Pod created with resource limits
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] kubectl get nodes works
- [ ] Created httpd-pod.yaml file
- [ ] Pod name: httpd-pod
- [ ] Container name: httpd-container
- [ ] Image: httpd:latest
- [ ] Memory request: 15Mi
- [ ] Memory limit: 20Mi
- [ ] CPU request: 100m
- [ ] CPU limit: 100m
- [ ] Applied configuration
- [ ] Pod status: Running
- [ ] Resources verified in describe
- [ ] No OOMKilled errors

---

## 🔗 Related Commands

```bash
# Pod operations
kubectl get pods                         # List pods
kubectl get pod httpd-pod               # Specific pod
kubectl describe pod httpd-pod          # Detailed info
kubectl logs httpd-pod                  # View logs
kubectl delete pod httpd-pod            # Delete pod

# Resource viewing
kubectl top pod httpd-pod               # Current usage
kubectl top nodes                        # Node usage
kubectl describe nodes                   # Node capacity

# YAML operations
kubectl get pod httpd-pod -o yaml       # View full YAML
kubectl edit pod httpd-pod              # Edit (limited)
kubectl apply -f httpd-pod.yaml --dry-run=client  # Validate

# Events
kubectl get events                       # All events
kubectl get events --sort-by='.lastTimestamp'    # Sorted
kubectl describe pod httpd-pod          # Pod-specific events
```

---

## 🛠️ Troubleshooting

### Issue: Pod Pending

**Check:**
```bash
kubectl describe pod httpd-pod
```

**Look for:**
```
Events:
  Warning  FailedScheduling  Insufficient cpu
```

**Cause:** Node doesn't have enough resources

**Solution:**
```bash
# Lower requests
resources:
  requests:
    memory: "10Mi"
    cpu: "50m"
```

---

### Issue: OOMKilled

**Status shows:**
```
NAME        READY   STATUS      RESTARTS   AGE
httpd-pod   0/1     OOMKilled   1          1m
```

**Cause:** Container used more than 20Mi memory

**Solution:**
```bash
# Increase memory limit
limits:
  memory: "50Mi"
```

---

### Issue: CrashLoopBackOff

**Check logs:**
```bash
kubectl logs httpd-pod
```

**Common causes:**
- Application error
- Configuration issue
- Not memory/CPU related

---

### Issue: CPU Throttling

**Symptom:** Application slow

**Check:**
```bash
kubectl top pod httpd-pod
# Shows CPU at 100m constantly
```

**Solution:**
```bash
# Increase CPU limit
limits:
  cpu: "200m"
```

---

## 💡 Best Practices

### 1. Always Set Requests and Limits

```yaml
# ✅ Good - both set
resources:
  requests:
    memory: "15Mi"
    cpu: "100m"
  limits:
    memory: "20Mi"
    cpu: "100m"

# ❌ Bad - no resources
containers:
- name: httpd-container
  image: httpd:latest
```

---

### 2. Request = Limit for Guaranteed QoS

```yaml
# ✅ Best - Guaranteed QoS
resources:
  requests:
    memory: "20Mi"
    cpu: "100m"
  limits:
    memory: "20Mi"
    cpu: "100m"
```

**Why:** Ensures consistent performance

---

### 3. Limits Should Be Reasonable

```yaml
# ✅ Good - reasonable buffer
requests:
  memory: "15Mi"
limits:
  memory: "20Mi"    # 33% buffer

# ⚠️ Too tight
requests:
  memory: "15Mi"
limits:
  memory: "15Mi"    # No buffer

# ⚠️ Too loose
requests:
  memory: "15Mi"
limits:
  memory: "1Gi"     # Wasteful
```

---

### 4. Use Resource Units Correctly

```yaml
# ✅ Good - proper units
memory: "15Mi"     # Mebibytes
cpu: "100m"        # Millicores

# ❌ Wrong - missing units
memory: 15
cpu: 100
```

---

### 5. Monitor and Adjust

```bash
# Check actual usage
kubectl top pod httpd-pod

# Adjust based on real data
# If using 50Mi consistently, increase limit
```

---

## 🎯 Quality of Service (QoS) Classes

### Guaranteed (Best)

```yaml
# Request = Limit for all resources
resources:
  requests:
    memory: "20Mi"
    cpu: "100m"
  limits:
    memory: "20Mi"
    cpu: "100m"
```

**Priority:** Highest (last to be evicted)

---

### Burstable (Medium)

```yaml
# Request < Limit or only requests set
resources:
  requests:
    memory: "15Mi"
    cpu: "100m"
  limits:
    memory: "20Mi"
    cpu: "100m"
```

**Priority:** Medium

---

### BestEffort (Lowest)

```yaml
# No requests or limits set
resources: {}
```

**Priority:** Lowest (first to be evicted)

---

## 📚 Resource Units Reference

### CPU Units

| Unit | Meaning | Equivalence |
|------|---------|-------------|
| `1` | 1 CPU core | 1000m |
| `500m` | 0.5 CPU | Half core |
| `100m` | 0.1 CPU | 1/10 core |
| `1000m` | 1 CPU | 1 core |

---

### Memory Units

| Unit | Meaning | Bytes |
|------|---------|-------|
| `Ki` | Kibibyte | 1024 bytes |
| `Mi` | Mebibyte | 1024² bytes |
| `Gi` | Gibibyte | 1024³ bytes |
| `15Mi` | 15 Mebibytes | 15,728,640 bytes |

---

## 🎯 Key Takeaways

1. **Requests** = Minimum guaranteed resources
2. **Limits** = Maximum allowed resources
3. **CPU** throttled when limit reached
4. **Memory** pod killed when limit exceeded
5. **Always set both** requests and limits
6. **Use quotes** for resource values
7. **Monitor actual usage** with kubectl top
8. **QoS classes** determine eviction priority
9. **Request = Limit** gives Guaranteed QoS
10. **Resource units** important (m for CPU, Mi for memory)

---

**Day 50 Complete!** 🎯✨

**Remember:** Setting proper resource limits prevents one pod from consuming all cluster resources and protects your applications from crashes!