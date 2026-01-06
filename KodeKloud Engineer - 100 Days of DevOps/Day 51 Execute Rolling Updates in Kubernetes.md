# Day 51: Execute Rolling Updates in Kubernetes

## 📋 Task Overview
Update a running Kubernetes deployment to a new image version without downtime using rolling update strategy.

**Requirements:**
- Deployment name: `nginx-deployment`
- Current image: `nginx:1.16` (or older)
- New image: `nginx:1.18`
- Zero downtime during update
- All pods operational post-update
- Server: Jump Host (kubectl configured)

---

## 🔄 What is a Rolling Update?

**Rolling Update = Gradual deployment strategy with zero downtime**

**Purpose:**
- Update application version
- No service interruption
- Automatic rollback if issues
- Controlled update pace
- Maintains availability

**Simple analogy:**
```
Like replacing tires on a moving car
- Change one tire at a time
- Car keeps running
- Never stop completely
```

---

## Rolling Update vs Full Replace

### Without Rolling Update (Downtime)

```
1. Stop all 3 old pods ❌
   ↓
2. Service DOWN ⚠️
   ↓
3. Start 3 new pods ✅
   ↓
4. Service UP again

Downtime: 30-60 seconds
```

---

### With Rolling Update (Zero Downtime)

```
1. Start 1 new pod (nginx:1.18)
   ↓
2. Wait until ready ✅
   ↓
3. Stop 1 old pod (nginx:1.16)
   ↓
4. Repeat for pod 2
   ↓
5. Repeat for pod 3
   ↓
6. All pods updated ✅

Downtime: ZERO ✨
```

---

## 🎯 How Rolling Update Works

### Step-by-Step Process

```
Initial State:
Pod 1 (nginx:1.16) ✅ Running
Pod 2 (nginx:1.16) ✅ Running
Pod 3 (nginx:1.16) ✅ Running

Step 1:
Pod 4 (nginx:1.18) ⚡ Creating
Pod 1 (nginx:1.16) ✅ Running
Pod 2 (nginx:1.16) ✅ Running
Pod 3 (nginx:1.16) ✅ Running

Step 2:
Pod 4 (nginx:1.18) ✅ Running
Pod 1 (nginx:1.16) 🗑️ Terminating
Pod 2 (nginx:1.16) ✅ Running
Pod 3 (nginx:1.16) ✅ Running

Step 3:
Pod 4 (nginx:1.18) ✅ Running
Pod 5 (nginx:1.18) ⚡ Creating
Pod 2 (nginx:1.16) ✅ Running
Pod 3 (nginx:1.16) ✅ Running

Continue until all pods updated...

Final State:
Pod 4 (nginx:1.18) ✅ Running
Pod 5 (nginx:1.18) ✅ Running
Pod 6 (nginx:1.18) ✅ Running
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
NAME                      STATUS   ROLES           AGE   VERSION
kodekloud-control-plane   Ready    control-plane   20m   v1.27.16
```

---

### Step 3: Check Deployment Status

```bash
kubectl get deployment nginx-deployment
```

**Expected output:**
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           8m21s
```

**What it shows:**
- `READY: 3/3` - All 3 pods ready
- `UP-TO-DATE: 3` - All using current version
- `AVAILABLE: 3` - All serving traffic

---

### Step 4: Check Current Image Version

```bash
kubectl describe deployment nginx-deployment | grep -i image
```

**Expected output:**
```
    Image:         nginx:1.16
```

**Shows:** Currently using `nginx:1.16`

---

### Step 5: View Current Pods

```bash
kubectl get pods
```

**Expected output:**
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-989f57c54-5pjbf   1/1     Running   0          14m
nginx-deployment-989f57c54-5wnp9   1/1     Running   0          14m
nginx-deployment-989f57c54-wmwsx   1/1     Running   0          14m
```

**Pod name structure:**
```
nginx-deployment-989f57c54-5pjbf
│                │          │
│                │          └─ Random suffix
│                └─ ReplicaSet hash
└─ Deployment name
```

---

### Step 6: Find Container Name

**⚠️ CRITICAL STEP - Don't skip!**

```bash
kubectl describe deployment nginx-deployment | grep -A5 "Containers:"
```

**Expected output:**
```
  Containers:
   nginx-container:
    Image:         nginx:1.16
    Port:          <none>
    Host Port:     <none>
    Environment:   <none>
```

**Container name:** `nginx-container` ⭐

**Why important:**
- Container name ≠ Deployment name
- Must use correct name in update command
- Common mistake: using wrong name

---

### Step 7: Execute Rolling Update

**⚠️ Use the correct container name!**

```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl set image` | Update image command |
| `deployment/nginx-deployment` | Target deployment |
| `nginx-container` | Container name (from Step 6) |
| `=nginx:1.18` | New image version |

**Expected output:**
```
deployment.apps/nginx-deployment image updated
```

---

### Understanding the Command

**Full syntax:**
```bash
kubectl set image deployment/<deployment-name> <container-name>=<new-image>
```

**Example:**
```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18
                  │          │                 │               │
                  │          │                 │               └─ New image
                  │          │                 └─ Container name
                  │          └─ Deployment name
                  └─ Resource type
```

---

### Common Mistakes

#### ❌ Wrong: Using deployment name as container name

```bash
kubectl set image deployment/nginx-deployment nginx-deployment=nginx:1.18
# Error: unable to find container named "nginx-deployment"
```

---

#### ❌ Wrong: Using generic name

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.18
# Error: unable to find container named "nginx"
```

---

#### ✅ Correct: Using actual container name

```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18
# Success!
```

---

### Step 8: Monitor Rolling Update

```bash
kubectl rollout status deployment/nginx-deployment
```

**What you'll see:**
```
Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 2 old replicas are pending termination...
Waiting for deployment "nginx-deployment" rollout to finish: 1 old replicas are pending termination...
deployment "nginx-deployment" successfully rolled out
```

**Wait for:** `successfully rolled out` message

---

### Understanding Rollout Status

```
Iteration 1: Creating new pod 1
    ↓
Iteration 2: New pod 1 ready, terminating old pod 1
    ↓
Iteration 3: Creating new pod 2
    ↓
Iteration 4: New pod 2 ready, terminating old pod 2
    ↓
Iteration 5: Creating new pod 3
    ↓
Iteration 6: New pod 3 ready, terminating old pod 3
    ↓
Complete: All pods updated
```

---

### Step 9: Watch Pods Change (Optional)

```bash
kubectl get pods -w
```

**What you'll see:**
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-989f57c54-5pjbf   1/1     Running   0          15m
nginx-deployment-989f57c54-5wnp9   1/1     Running   0          15m
nginx-deployment-989f57c54-wmwsx   1/1     Running   0          15m
nginx-deployment-7c5d8f9b6c-x9k2m  0/1     Pending   0          0s
nginx-deployment-7c5d8f9b6c-x9k2m  0/1     ContainerCreating  0          1s
nginx-deployment-7c5d8f9b6c-x9k2m  1/1     Running   0          3s
nginx-deployment-989f57c54-5pjbf   1/1     Terminating  0       15m
nginx-deployment-7c5d8f9b6c-p4h7n  0/1     Pending   0          0s
...
```

**Press `Ctrl+C` to stop watching**

---

### Step 10: Verify New Pods

```bash
kubectl get pods
```

**Expected output:**
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-7c5d8f9b6c-x9k2m  1/1     Running   0          1m
nginx-deployment-7c5d8f9b6c-p4h7n  1/1     Running   0          1m
nginx-deployment-7c5d8f9b6c-q8m3w  1/1     Running   0          1m
```

**Notice:**
- ✅ Different hash: `7c5d8f9b6c` (was `989f57c54`)
- ✅ New random suffixes
- ✅ All `Running`

---

### Step 11: Confirm Image Updated

```bash
kubectl describe deployment nginx-deployment | grep -i image
```

**Expected output:**
```
    Image:         nginx:1.18
```

**Verify:**
- ✅ Shows `nginx:1.18` (not `nginx:1.16`)

---

### Step 12: Check Deployment Status

```bash
kubectl get deployment nginx-deployment
```

**Expected output:**
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           25m
```

**Verify:**
- ✅ READY: `3/3`
- ✅ UP-TO-DATE: `3`
- ✅ AVAILABLE: `3`

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Verify kubectl connection
   ↓
3. Check deployment status
   ↓
4. Check current image (nginx:1.16)
   ↓
5. View current pods
   ↓
6. Find container name (CRITICAL!)
   ↓
7. Execute rolling update
   ↓
8. Monitor rollout status
   ↓
9. Watch pods change (optional)
   ↓
10. Verify new pods running
   ↓
11. Confirm image updated (nginx:1.18)
   ↓
12. Check deployment status
   ↓
✅ Rolling update complete - Zero downtime!
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] kubectl get nodes works
- [ ] Deployment exists: nginx-deployment
- [ ] Current image: nginx:1.16
- [ ] Container name found: nginx-container
- [ ] Update command executed successfully
- [ ] Rollout completed successfully
- [ ] New pods created (different hash)
- [ ] Old pods terminated
- [ ] All pods Running: 3/3
- [ ] New image confirmed: nginx:1.18
- [ ] No downtime experienced

---

## 🔗 Related Commands

```bash
# Rollout operations
kubectl rollout status deployment/nginx-deployment     # Monitor update
kubectl rollout history deployment/nginx-deployment    # View history
kubectl rollout undo deployment/nginx-deployment       # Rollback
kubectl rollout pause deployment/nginx-deployment      # Pause update
kubectl rollout resume deployment/nginx-deployment     # Resume update

# Update operations
kubectl set image deployment/name container=image      # Update image
kubectl edit deployment nginx-deployment               # Edit directly
kubectl apply -f deployment.yaml                       # Apply YAML

# Viewing
kubectl get pods -w                                    # Watch changes
kubectl describe deployment nginx-deployment           # Details
kubectl get deployment nginx-deployment -o yaml        # Full YAML

# ReplicaSet
kubectl get replicasets                                # List all RS
kubectl describe rs nginx-deployment-xxx               # RS details
```

---

## 🛠️ Troubleshooting

### Issue: Unable to find container

**Error:**
```
error: unable to find container named "nginx"
```

**Cause:** Wrong container name used

**Solution:**
```bash
# Find correct name
kubectl describe deployment nginx-deployment | grep -A5 "Containers:"

# Use correct name
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18
```

---

### Issue: Update not happening

**Symptom:** Pods not changing, same hash

**Check:**
```bash
# View rollout status
kubectl rollout status deployment/nginx-deployment

# Check events
kubectl describe deployment nginx-deployment
```

**Common causes:**
- Wrong container name
- Image doesn't exist
- Image already current

---

### Issue: ImagePullBackOff

**Status shows:**
```
NAME                               READY   STATUS             RESTARTS   AGE
nginx-deployment-xxx               0/1     ImagePullBackOff   0          1m
```

**Cause:** Image `nginx:1.18` doesn't exist or can't be pulled

**Solution:**
```bash
# Check if image exists
docker pull nginx:1.18

# Or use different version
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.19
```

---

### Issue: Rollout stuck

**Symptom:** Update never completes

**Check:**
```bash
kubectl describe deployment nginx-deployment
kubectl get events --sort-by='.lastTimestamp'
```

**Solution:**
```bash
# Rollback to previous version
kubectl rollout undo deployment/nginx-deployment
```

---

## 💡 Best Practices

### 1. Always Check Container Name First

```bash
# ✅ Good - verify first
kubectl describe deployment nginx-deployment | grep -A5 "Containers:"
kubectl set image deployment/nginx-deployment <correct-name>=nginx:1.18

# ❌ Bad - assume name
kubectl set image deployment/nginx-deployment nginx=nginx:1.18
```

---

### 2. Use --record Flag (Optional)

```bash
# ✅ Good - track changes
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18 --record

# Records command in rollout history
```

**Note:** `--record` flag deprecated but still useful

---

### 3. Monitor the Rollout

```bash
# ✅ Good - watch progress
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18
kubectl rollout status deployment/nginx-deployment

# ❌ Bad - fire and forget
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18
# No verification
```

---

### 4. Verify After Update

```bash
# ✅ Good - complete verification
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image
kubectl get deployment nginx-deployment

# ❌ Bad - assume it worked
# No verification
```

---

### 5. Know How to Rollback

```bash
# If something goes wrong
kubectl rollout undo deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

---

## 🎯 Alternative Update Methods

### Method 1: kubectl set image (Used Above)

```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18
```

**Pros:** Fast, one command  
**Cons:** Need to know container name

---

### Method 2: kubectl edit

```bash
kubectl edit deployment nginx-deployment
```

**In editor:**
1. Find `image: nginx:1.16`
2. Change to `image: nginx:1.18`
3. Save and exit (`:wq`)

**Pros:** Don't need container name  
**Cons:** Manual editing

---

### Method 3: kubectl apply

```bash
# Create/edit deployment.yaml
vi deployment.yaml
# Change image to nginx:1.18

kubectl apply -f deployment.yaml
```

**Pros:** Version controlled, repeatable  
**Cons:** Need YAML file

---

## 🎯 Rollout Strategy Parameters

### Default Strategy

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
```

---

### What They Mean

**maxSurge:**
- Maximum extra pods during update
- `25%` = If 4 pods, max 5 during update (4 + 1)

**maxUnavailable:**
- Maximum pods that can be down
- `25%` = If 4 pods, min 3 always running (4 - 1)

---

## 🎯 Key Takeaways

1. **Rolling update** = Zero downtime deployment
2. **Container name** must be exact (find with describe)
3. **kubectl set image** updates deployment
4. **Pods replaced** one by one (or per strategy)
5. **New pods** have different hash in name
6. **Monitor with** `rollout status`
7. **Verify** image version after update
8. **Rollback** available if issues
9. **Always check** container name first
10. **Zero downtime** maintained throughout

---

**Day 51 Complete!** 🔄✨

**Remember:** Rolling updates keep your application running while updating - find the correct container name first, then update with confidence!