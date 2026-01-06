# Day 52: Revert Deployment to Previous Version in Kubernetes

## Task Overview
Rollback a Kubernetes deployment to its previous version after discovering a bug in the current release.

**Requirements:**
- Deployment name: `nginx-deployment`
- Action: Rollback to previous revision
- Reason: Bug found in current version
- Result: Previous stable version restored
- Server: Jump Host (kubectl configured)

---

## ⏮️ What is a Rollback?

**Rollback = Undo deployment to previous version**

**Purpose:**
- Fix bad deployments quickly
- Restore working version
- Zero downtime recovery
- Automatic process
- Preserve history

**Simple analogy:**
```
Like "Undo" (Ctrl+Z) in Word
- Made a change (new deployment)
- Change caused problems (bug)
- Press Undo (rollback)
- Back to working state!
```

---

## Why Rollback Needed?

### Problem Scenario

```
Yesterday:
nginx:1.16 ✅ Working perfectly
Users happy 😊

Today:
Updated to nginx:1.18 🚀
Bug discovered! 🐛
Users complaining 😠

Solution:
Rollback to nginx:1.16 ⏮️
Users happy again! 😊
```

---

## 🔄 How Rollback Works

### Kubernetes Revision History

```
Revision 1: nginx:1.16 (original)
    ↓
Revision 2: nginx:1.17 (update 1)
    ↓
Revision 3: nginx:1.18 (update 2) ← Current (buggy)
    ↓
Rollback command
    ↓
Revision 4: Uses Revision 2's config
Result: Back to nginx:1.17 ✅
```

---

## Rollback Process

```
1. Check current state
   ↓
2. View revision history
   ↓
3. Execute rollback command
   ↓
4. Kubernetes creates new pods (old version)
   ↓
5. Gradually terminates current pods
   ↓
6. Rolling update in reverse
   ↓
7. All pods back to previous version
   ↓
✅ Application stable again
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

### Step 2: Verify Deployment Exists

```bash
kubectl get deployment nginx-deployment
```

**Expected output:**
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           45m
```

**Verify:**
- ✅ Deployment exists
- ✅ Pods running (3/3)

---

### Step 3: View Current Pods

```bash
kubectl get pods
```

**Expected output:**
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-7c5d8f9b6c-x9k2m  1/1     Running   0          10m
nginx-deployment-7c5d8f9b6c-p4h7n  1/1     Running   0          10m
nginx-deployment-7c5d8f9b6c-q8m3w  1/1     Running   0          10m
```

**Current pods** (about to be replaced)

---

### Step 4: Check Rollout History

```bash
kubectl rollout history deployment/nginx-deployment
```

**Expected output:**
```
deployment.apps/nginx-deployment
REVISION  CHANGE-CAUSE
1         <none>
2         kubectl set image deployment nginx-deployment nginx-container=nginx:1.17 --record=true
3         kubectl set image deployment nginx-deployment nginx-container=nginx:1.18 --record=true
```

**What it shows:**

| Column | Meaning |
|--------|---------|
| REVISION | Version number |
| CHANGE-CAUSE | What caused the change |

**Current revision:** 3 (newest)  
**Previous revision:** 2  
**Original:** 1

---

### Understanding Revisions

```
Revision 1: Original deployment
    ↓
Revision 2: First update (nginx:1.17)
    ↓
Revision 3: Second update (nginx:1.18) ← Current (buggy)
    ↓
Rollback will create:
    ↓
Revision 4: Copy of Revision 2 (nginx:1.17)
```

---

### Step 5: View Specific Revision Details (Optional)

```bash
# View current revision (3)
kubectl rollout history deployment/nginx-deployment --revision=3
```

**Expected output:**
```
deployment.apps/nginx-deployment with revision #3
Pod Template:
  Labels:	app=nginx
  Containers:
   nginx-container:
    Image:	nginx:1.18
    Port:	<none>
```

---

```bash
# View previous revision (2)
kubectl rollout history deployment/nginx-deployment --revision=2
```

**Expected output:**
```
deployment.apps/nginx-deployment with revision #2
Pod Template:
  Labels:	app=nginx
  Containers:
   nginx-container:
    Image:	nginx:1.17
    Port:	<none>
```

**Compare:** See the image difference

---

### Step 6: Execute Rollback

**⚠️ This is the main command!**

```bash
kubectl rollout undo deployment/nginx-deployment
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl rollout undo` | Rollback command |
| `deployment/nginx-deployment` | Target deployment |

**Expected output:**
```
deployment.apps/nginx-deployment rolled back
```

---

### What Happens Now

```
1. Kubernetes reads Revision 2 config
   ↓
2. Creates new pod with nginx:1.17
   ↓
3. Waits until new pod ready
   ↓
4. Terminates one old pod (nginx:1.18)
   ↓
5. Repeats for remaining pods
   ↓
6. All pods now running nginx:1.17
   ↓
✅ Rollback complete!
```

---

### Step 7: Monitor Rollback Progress

```bash
kubectl rollout status deployment/nginx-deployment
```

**What you'll see:**
```
Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 2 old replicas are pending termination...
Waiting for deployment "nginx-deployment" rollout to finish: 1 old replicas are pending termination...
deployment "nginx-deployment" successfully rolled out
```

**Wait for:** `successfully rolled out` message

---

### Step 8: Verify New Pods Created

```bash
kubectl get pods
```

**Expected output:**
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-989f57c54-gnplb   1/1     Running   0          1m
nginx-deployment-989f57c54-lh8gr   1/1     Running   0          1m
nginx-deployment-989f57c54-n6bxr   1/1     Running   0          1m
```

**Notice:**
- ✅ Different hash: `989f57c54` (was `7c5d8f9b6c`)
- ✅ Recent AGE (just created)
- ✅ All `Running`

---

### Step 9: Confirm Rollback in History

```bash
kubectl rollout history deployment/nginx-deployment
```

**Expected output:**
```
deployment.apps/nginx-deployment
REVISION  CHANGE-CAUSE
1         <none>
3         kubectl set image deployment nginx-deployment nginx-container=nginx:1.18 --record=true
4         kubectl set image deployment nginx-deployment nginx-container=nginx:1.17 --record=true
```

**Notice:**
- ✅ Revision 2 disappeared (reused as Revision 4)
- ✅ New revision 4 created
- ✅ Revision 4 = copy of old Revision 2

---

### Understanding Revision Changes

**Before rollback:**
```
REVISION  VERSION
1         nginx:1.16
2         nginx:1.17 ← Previous
3         nginx:1.18 ← Current
```

**After rollback:**
```
REVISION  VERSION
1         nginx:1.16
3         nginx:1.18
4         nginx:1.17 ← Current (same as old Rev 2)
```

**Why Revision 2 disappeared:**
- Kubernetes reuses it as Revision 4
- Keeps history clean
- Shows it's now current

---

### Step 10: Verify Image Version

```bash
kubectl describe deployment nginx-deployment | grep -i image
```

**Expected output:**
```
    Image:         nginx:1.17
```

**Verify:**
- ✅ Back to `nginx:1.17` (not `nginx:1.18`)

---

### Step 11: Check Service (If Exists)

```bash
kubectl get svc
```

**Expected output:**
```
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes      ClusterIP   10.96.0.1       <none>        443/TCP        16m
nginx-service   NodePort    10.96.114.146   <none>        80:30008/TCP   15m
```

**If service exists:** Application accessible on port 30008

---

### Step 12: Test Application (Optional)

```bash
# Test from jump_host
curl http://localhost:30008

# Or using service IP
curl http://10.96.114.146:80
```

**Should return:** Nginx welcome page

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Verify deployment exists
   ↓
3. View current pods (note hash)
   ↓
4. Check rollout history
   ↓
5. View revision details (optional)
   ↓
6. Execute rollback command
   ↓
7. Monitor rollback status
   ↓
8. Verify new pods created
   ↓
9. Confirm history updated
   ↓
10. Verify image version
   ↓
11. Check service
   ↓
12. Test application
   ↓
✅ Rollback complete - Bug fixed!
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] Deployment exists: nginx-deployment
- [ ] Viewed rollout history
- [ ] Executed rollback command
- [ ] Rollout completed successfully
- [ ] New pods created (different hash)
- [ ] Old pods terminated
- [ ] All pods Running
- [ ] History shows new revision
- [ ] Image version confirmed (previous)
- [ ] Application working correctly

---

## 🔗 Related Commands

```bash
# Rollback operations
kubectl rollout undo deployment/nginx-deployment           # Rollback to previous
kubectl rollout undo deployment/nginx-deployment --to-revision=2  # Specific revision
kubectl rollout status deployment/nginx-deployment         # Monitor rollback
kubectl rollout history deployment/nginx-deployment        # View history
kubectl rollout history deployment/nginx-deployment --revision=3  # Specific revision

# Pause/Resume
kubectl rollout pause deployment/nginx-deployment          # Pause rollout
kubectl rollout resume deployment/nginx-deployment         # Resume rollout

# Viewing
kubectl get deployment nginx-deployment                    # Current state
kubectl describe deployment nginx-deployment               # Detailed info
kubectl get pods                                           # List pods
kubectl get pods --show-labels                             # With labels
kubectl logs pod-name                                      # Pod logs

# Label filtering
kubectl get pods -l app=nginx                             # Filter by label
kubectl get pods -l app=nginx-deployment                  # Different label
```

---

## 🛠️ Troubleshooting

### Issue: "No resources found" when filtering pods

**Command:**
```bash
kubectl get pods -l app=nginx
# No resources found in default namespace
```

**Cause:** Wrong label or label doesn't exist

**Solution:**
```bash
# View all pods (no filter)
kubectl get pods

# See actual labels
kubectl get pods --show-labels

# Use correct label
kubectl get pods -l app=nginx-deployment
```

---

### Common Label Mistakes

#### ❌ Wrong: Missing -l flag

```bash
kubectl get pods app=nginx
# Error: pods "app=nginx" not found
```

---

#### ✅ Correct: With -l flag

```bash
kubectl get pods -l app=nginx
# Lists pods with label app=nginx
```

---

### Issue: Rollback fails

**Error:**
```
error: no rollout history found for deployment "nginx-deployment"
```

**Cause:** No previous revisions exist

**Solution:**
```bash
# Check history
kubectl rollout history deployment/nginx-deployment

# If only 1 revision, can't rollback
```

---

### Issue: Wrong revision rolled back

**Check current revision:**
```bash
kubectl rollout history deployment/nginx-deployment
```

**Rollback to specific revision:**
```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

---

### Issue: Pods not updating

**Check status:**
```bash
kubectl rollout status deployment/nginx-deployment
kubectl get pods
kubectl describe deployment nginx-deployment
```

**Look for:**
- ImagePullBackOff
- CrashLoopBackOff
- Events with errors

---

## 💡 Best Practices

### 1. Always Check History First

```bash
# ✅ Good - know what you're rolling back to
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment

# ❌ Bad - blind rollback
kubectl rollout undo deployment/nginx-deployment
```

---

### 2. Use --record Flag on Updates

```bash
# ✅ Good - tracked in history
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.18 --record

# Shows in CHANGE-CAUSE column
```

**Makes history more useful!**

---

### 3. Monitor the Rollback

```bash
# ✅ Good - verify completion
kubectl rollout undo deployment/nginx-deployment
kubectl rollout status deployment/nginx-deployment

# ❌ Bad - fire and forget
kubectl rollout undo deployment/nginx-deployment
# No verification
```

---

### 4. Verify After Rollback

```bash
# ✅ Good - complete verification
kubectl get pods
kubectl describe deployment nginx-deployment | grep -i image
kubectl rollout history deployment/nginx-deployment

# ❌ Bad - assume it worked
# No verification
```

---

### 5. Test Application After Rollback

```bash
# ✅ Good - confirm functionality
kubectl get svc
curl http://service-ip:port

# ❌ Bad - assume working
# No testing
```

---

## 🎯 Rollback to Specific Revision

### View Available Revisions

```bash
kubectl rollout history deployment/nginx-deployment
```

**Output:**
```
REVISION  CHANGE-CAUSE
1         <none>
3         nginx:1.18
4         nginx:1.17
```

---

### Rollback to Revision 1

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

**Use case:** Jump back multiple versions

---

## 🎯 Rollback vs New Update

| Action | Command | Use Case |
|--------|---------|----------|
| **Rollback** | `kubectl rollout undo` | Quick fix for bugs |
| **New update** | `kubectl set image` | Planned version change |

**Rollback advantages:**
- ✅ One command
- ✅ Automatic (no version needed)
- ✅ Fast recovery

---

## 🎯 Revision Limits

**Default:** Kubernetes keeps last 10 revisions

**Change limit:**
```yaml
spec:
  revisionHistoryLimit: 5  # Keep only 5 revisions
```

**Why limit:**
- Saves cluster resources
- Keeps history manageable

---

## 🎯 Key Takeaways

1. **Rollback** = Undo deployment to previous version
2. **kubectl rollout undo** is the main command
3. **Zero downtime** during rollback
4. **New revision created** (not just reverting)
5. **Previous revision reused** as new current
6. **Monitor with** `rollout status`
7. **Verify** pods and image version after
8. **Can rollback** to any previous revision
9. **--to-revision** for specific version
10. **Always test** application after rollback

---

**Day 52 Complete!** ⏮️✨

**Remember:** Rollback is your safety net - Kubernetes makes it easy to undo deployments and restore working versions with zero downtime!