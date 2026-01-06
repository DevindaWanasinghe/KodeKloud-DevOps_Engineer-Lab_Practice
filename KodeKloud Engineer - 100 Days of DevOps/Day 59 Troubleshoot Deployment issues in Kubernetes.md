# Day 59: Troubleshoot Deployment Issues in Kubernetes 

## Task Overview

A Redis application deployed on the Kubernetes cluster has stopped working due to configuration mistakes. Your mission is to identify and fix the issues to get the application running again.

## Objectives

- Investigate why pods are not in running state
- Identify configuration errors in the deployment
- Fix the deployment issues
- Restore the Redis application to working state

## What You'll Learn

- Kubernetes troubleshooting techniques
- Using kubectl describe and logs commands
- Editing deployments in real-time
- Identifying common configuration errors
- Understanding ConfigMaps and volumes

## 💡 What is Redis?

**Redis** stands for **REmote DIctionary Server**. Think of it as a "front desk" in a busy library.

**The Library Analogy**: Instead of the librarian walking to the back room every time someone asks for a popular book, they keep the top 10 most-read books right on the front desk. Redis is that "front desk."

**Key Characteristics**:
- **In-Memory Database** - Stores data in RAM (fast memory) instead of hard disk
- **Lightning Fast** - Can read/write data in less than a millisecond ⚡
- **Simple Data Structures** - Stores key-value pairs

**Real-World Uses**:
- 💾 **Caching** - Store frequently accessed data
- 🔐 **Session Storage** - Remember logged-in users
- 🏆 **Leaderboards** - Track real-time game scores
- 📊 **Real-time Analytics** - Process streaming data

## Prerequisites

- Access to jump_host server (User: thor, Password: mjolnir123)
- kubectl configured to work with Kubernetes cluster
- Basic understanding of Kubernetes resources

## Why Are We Doing This?

**Real-World Skill**: In production environments, things break! A single typo in a configuration file can take down an entire application. Learning to troubleshoot is the **most important skill** for a DevOps engineer.

**Being a Cloud Detective** 🕵️‍♂️: You need to:
- Identify what's broken
- Find the root cause
- Fix the issue
- Verify the solution works

## Troubleshooting Methodology

### The Detective Process

```
1. Check Status (Is it broken?)
        ↓
2. Investigate (How is it broken?)
        ↓
3. Identify Root Cause (Why is it broken?)
        ↓
4. Apply Fix (Fix it!)
        ↓
5. Verify (Is it working now?)
```

## 📝 Step-by-Step Troubleshooting

### Step 1: Check Pod Status 

First, check the health of your pods:

```bash
kubectl get pods
```

**What to look for**:
- Pod status: `Running`, `Error`, `CrashLoopBackOff`, `ContainerCreating`, `ImagePullBackOff`
- READY column: Should show `1/1` when healthy
- RESTARTS: High restart count indicates problems

**Common Status Issues**:
- `ContainerCreating` - Pod is stuck trying to start
- `ImagePullBackOff` - Cannot pull the container image
- `CrashLoopBackOff` - Container starts then crashes repeatedly
- `Error` - Container failed to start

### Step 2: Investigate the Deployment 

Get detailed information about the deployment:

```bash
kubectl describe deployment redis-deployment
```

**What to examine**:

1. **Image Name** (under `Containers` section)
   - Check for typos in image name
   - Verify image tag exists

2. **Volumes Section** (near bottom)
   - Check ConfigMap names
   - Verify volume mount paths

3. **Events Section** (at the very bottom)
   - Look for error messages
   - Check for resource issues

**Example Output Analysis**:
```yaml
Containers:
  redis-container:
    Image: redis:alpin  ❌ TYPO! Should be "alpine"
    
Volumes:
  config:
    Type: ConfigMap
    Name: redis-conig  ❌ TYPO! Should be "redis-config"
```

### Step 3: Verify ConfigMap Exists 

Check if the ConfigMap is available:

```bash
kubectl get configmap
```

**Expected output**:
```
NAME               DATA   AGE
kube-root-ca.crt   1      33m
redis-config       2      25m  ← This is the correct name
```

**Key Point**: The deployment references `redis-conig` but the actual ConfigMap is named `redis-config`. This mismatch causes the pod to wait indefinitely.

### Step 4: Check Pod Details 

For more specific pod information:

```bash
# Get detailed pod information
kubectl describe pod <pod-name>

# View pod logs (if container started)
kubectl logs <pod-name>

# View previous logs if pod crashed
kubectl logs <pod-name> --previous
```

### Step 5: Edit the Deployment to Fix Errors 

Open the deployment in edit mode:

```bash
kubectl edit deployment redis-deployment
```

**This opens a text editor (usually vi)**

#### Fix #1: Correct the Image Name

**Find this line**:
```yaml
    image: redis:alpin  ❌ Wrong
```

**Change it to**:
```yaml
    image: redis:alpine  ✅ Correct
```

#### Fix #2: Correct the ConfigMap Name

**Find this section** (near the bottom under `volumes:`):
```yaml
  volumes:
  - configMap:
      name: redis-conig  ❌ Wrong
```

**Change it to**:
```yaml
  volumes:
  - configMap:
      name: redis-config  ✅ Correct
```

**How to Edit in vi**:
1. Use arrow keys to navigate to the error
2. Press `i` to enter Insert mode
3. Make your changes
4. Press `Esc` to exit Insert mode
5. Type `:wq` and press Enter to save and quit

**Alternative - If vi is confusing**:
```bash
# Export to file, edit, then apply
kubectl get deployment redis-deployment -o yaml > redis-fix.yaml
# Edit the file with nano or any editor
nano redis-fix.yaml
# Apply the fixed version
kubectl apply -f redis-fix.yaml
```

### Step 6: Watch the Recovery 🍿

Monitor the pod as Kubernetes applies your fix:

```bash
kubectl get pods -w
```

**What happens**:
1. Old pod with errors terminates
2. New pod gets created
3. Status changes: `ContainerCreating` → `Running`
4. READY shows: `0/1` → `1/1`

Press `Ctrl+C` to stop watching.

### Step 7: Final Verification 

Confirm everything is working:

```bash
# Check deployment status
kubectl get deployment redis-deployment

# Check pod status
kubectl get pods

# Verify pod is healthy
kubectl describe pod <redis-pod-name>
```

**Success looks like**:
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
redis-deployment   1/1     1            1           25m

NAME                              READY   STATUS    RESTARTS   AGE
redis-deployment-xxxxxxxxx-xxxxx  1/1     Running   0          2m
```

## Common Errors and Fixes

### Error 1: ImagePullBackOff ❌

**Symptom**: Pod stuck in `ImagePullBackOff` status

**Causes**:
- Typo in image name (`redis:alpin` instead of `redis:alpine`)
- Image tag doesn't exist
- Private registry requires authentication

**How to diagnose**:
```bash
kubectl describe pod <pod-name>
# Look for: "Failed to pull image"
```

**Fix**:
```bash
kubectl edit deployment redis-deployment
# Correct the image name/tag
```

### Error 2: ConfigMap Not Found ❌

**Symptom**: Pod stuck in `ContainerCreating` status

**Causes**:
- Typo in ConfigMap name (`redis-conig` vs `redis-config`)
- ConfigMap doesn't exist
- Wrong namespace

**How to diagnose**:
```bash
# List all ConfigMaps
kubectl get configmap

# Check deployment for ConfigMap reference
kubectl describe deployment redis-deployment | grep -A5 Volumes
```

**Fix**:
```bash
# Option 1: Fix the deployment to use correct name
kubectl edit deployment redis-deployment

# Option 2: Create the missing ConfigMap (if it doesn't exist)
kubectl create configmap redis-conig --from-literal=key=value
```

### Error 3: CrashLoopBackOff ❌

**Symptom**: Pod starts then crashes repeatedly

**Causes**:
- Application configuration error
- Missing environment variables
- Port conflicts
- Insufficient resources

**How to diagnose**:
```bash
# Check logs for error messages
kubectl logs <pod-name>

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Error 4: Volume Mount Issues ❌

**Symptom**: Pod can't mount volumes

**Causes**:
- Wrong volume name
- Incorrect mount path
- ConfigMap/Secret doesn't exist

**How to diagnose**:
```bash
kubectl describe pod <pod-name>
# Look for: "MountVolume.SetUp failed"
```

## 🎓 Key Troubleshooting Commands

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `kubectl get pods` | Check pod status | "Is it broken?" |
| `kubectl describe pod <name>` | See detailed pod info | "How is it broken?" |
| `kubectl logs <name>` | View application logs | "What is the app saying?" |
| `kubectl describe deployment <name>` | Check deployment config | "What's the configuration?" |
| `kubectl get events` | View cluster events | "What happened recently?" |
| `kubectl edit deployment <name>` | Fix deployment live | "Let me fix it!" |
| `kubectl get configmap` | List ConfigMaps | "Does the ConfigMap exist?" |
| `kubectl get pods -w` | Watch pods in real-time | "Is my fix working?" |

## 🔍 Understanding the Errors

### Why "redis:alpin" Doesn't Work

```
Kubernetes searches Docker Hub for: redis:alpin
Docker Hub says: "No image found with that tag"
Pod Status: ImagePullBackOff (stuck waiting)
```

**The Fix**: Change to `redis:alpine` (official tag)

### Why "redis-conig" Doesn't Work

```
Pod tries to mount ConfigMap: redis-conig
Kubernetes searches: "Do I have a ConfigMap called 'redis-conig'?"
Answer: "No, I only have 'redis-config'"
Pod Status: ContainerCreating (stuck waiting)
```

**The Fix**: Change to `redis-config` (matches actual ConfigMap name)

## 🧪 Testing After Fix

### Verify Pod is Running

```bash
# Check pod status
kubectl get pods

# Expected output
NAME                              READY   STATUS    RESTARTS   AGE
redis-deployment-xxxxxxxxx-xxxxx  1/1     Running   0          2m
```

### Test Redis Connectivity

```bash
# Execute command inside the pod
kubectl exec -it <redis-pod-name> -- redis-cli ping

# Expected output
PONG
```

### Check Redis Configuration

```bash
# Check if ConfigMap is mounted correctly
kubectl exec -it <redis-pod-name> -- ls -la /redis-master

# View Redis config
kubectl exec -it <redis-pod-name> -- cat /redis-master/redis.conf
```

## 📊 Deployment Health Checklist

```bash
# Full health check
kubectl get deployment redis-deployment
kubectl get pods -l app=redis
kubectl get configmap redis-config
kubectl describe pod <redis-pod-name> | grep -A10 Events
kubectl logs <redis-pod-name> --tail=20
```

## 🎨 Visual Troubleshooting Flow

```
Problem Detected
      ↓
kubectl get pods (Check Status)
      ↓
Status: ContainerCreating or ImagePullBackOff?
      ↓
kubectl describe deployment (Find Configuration)
      ↓
Found Errors:
- Image: redis:alpin ❌
- ConfigMap: redis-conig ❌
      ↓
kubectl get configmap (Verify Correct Names)
      ↓
Correct Names:
- Image: redis:alpine ✅
- ConfigMap: redis-config ✅
      ↓
kubectl edit deployment (Fix Errors)
      ↓
kubectl get pods -w (Watch Recovery)
      ↓
Status: Running ✅
```

## 💡 Pro Tips

1. **Always check the Events section** - It's usually at the bottom of `kubectl describe` output
2. **ConfigMap names are case-sensitive** - `redis-config` ≠ `Redis-Config`
3. **Image tags matter** - `redis:latest` ≠ `redis:alpine`
4. **Use `-w` flag** - Watch pods update in real-time
5. **Check logs early** - Even if pod is running, logs show warnings
6. **Typos are common** - Double-check all names and tags

## ✅ Validation Checklist

- [ ] Identified pod is not in Running state
- [ ] Ran `kubectl describe deployment` to find errors
- [ ] Found image name typo: `redis:alpin` → `redis:alpine`
- [ ] Found ConfigMap typo: `redis-conig` → `redis-config`
- [ ] Verified correct ConfigMap name with `kubectl get configmap`
- [ ] Edited deployment with `kubectl edit`
- [ ] Fixed both typos
- [ ] Saved changes (`:wq` in vi)
- [ ] Watched pod recover with `kubectl get pods -w`
- [ ] Verified pod status is `Running`
- [ ] Verified READY shows `1/1`

## 🎉 Success Criteria

- Pod status shows `Running`
- READY column shows `1/1`
- No restarts occurring
- Redis application responding to commands
- ConfigMap correctly mounted
- Correct image pulled and running

## 📌 Important Notes

- Kubernetes is **case-sensitive** - `redis-config` ≠ `redis-conig`
- One typo can break an entire deployment
- The `kubectl edit` command opens vi by default (set `KUBE_EDITOR=nano` for easier editing)
- Changes take effect immediately after saving
- Old pods are terminated and new ones created automatically
- Alpine images are smaller, lightweight versions of applications

## 🔗 Additional Resources

- [Kubernetes Troubleshooting Guide](https://kubernetes.io/docs/tasks/debug/)
- [Redis Official Documentation](https://redis.io/documentation)
- [Kubectl Command Reference](https://kubernetes.io/docs/reference/kubectl/)
- [ConfigMaps in Kubernetes](https://kubernetes.io/docs/concepts/configuration/configmap/)

---

**Day 59 Complete! You've successfully troubleshot and fixed a broken Kubernetes deployment! 🎊**