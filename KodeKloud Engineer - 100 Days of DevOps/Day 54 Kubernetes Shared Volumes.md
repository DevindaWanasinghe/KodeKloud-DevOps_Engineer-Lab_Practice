# Day 54: Kubernetes Shared Volumes 📦

## Task Overview
Create a pod with two containers sharing a volume to demonstrate data sharing between containers.

**Requirements:**
- Pod name: `volume-share-devops`
- Container 1: `volume-container-devops-1` (ubuntu:latest)
- Container 2: `volume-container-devops-2` (ubuntu:latest)
- Shared volume: `volume-share` (emptyDir)
- Mount path 1: `/tmp/ecommerce`
- Mount path 2: `/tmp/demo`
- Test: Create file in container 1, verify in container 2
- Server: Jump Host (kubectl configured)

---

## 💡 What Are We Doing and Why?

### The Goal

**Create one pod with two containers that share a folder**

```
Container 1 puts file in → Shared Volume ← Container 2 sees file instantly!
```

**Simple analogy:**
```
Think of it like a shared USB drive 🔌

Container 1 = Your laptop
Container 2 = Your friend's laptop
Shared Volume = USB drive plugged into both!

You write file on USB → Friend sees it instantly
```

---

### Why Do This? 🤔

**Real-world use cases:**

1. **Log Collection**
```
Container A (App): Writes logs
Container B (Logger): Reads and sends logs
```

2. **Data Processing** 
```
Container A (Downloader): Downloads files
Container B (Processor): Processes files
```

3. **Configuration Sharing** 
```
Container A (Config updater): Updates config
Container B (App): Uses latest config
```

---

## Pod Architecture

```
volume-share-devops Pod
│
├── Shared Volume (emptyDir)
│   └── volume-share
│       ├── Accessible as /tmp/ecommerce (in Container 1)
│       └── Accessible as /tmp/demo (in Container 2)
│
├── Container 1: volume-container-devops-1
│   ├── Image: ubuntu:latest
│   ├── Command: sleep 3600
│   └── Mount: /tmp/ecommerce → volume-share
│
└── Container 2: volume-container-devops-2
    ├── Image: ubuntu:latest
    ├── Command: sleep 3600
    └── Mount: /tmp/demo → volume-share
```

---

## Understanding EmptyDir Volume

**EmptyDir = Temporary shared folder** 📁

**Characteristics:**
- ✅ Created when pod starts
- ✅ Shared between all containers in pod
- ✅ Lives as long as pod lives
- ❌ Deleted when pod deleted

**Simple explanation:**
```
EmptyDir is like RAM disk - fast, temporary storage
Perfect for sharing data between containers
Gets wiped when pod restarts
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | Dynamic | thor | mjolnir123 |

---

## 📝 Implementation Steps

### Step 1: SSH to Jump Host 🔑

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
# Password: mjolnir123
```

**Expected prompt:**
```
thor@jump_host ~$
```

---

### Step 2: Create YAML Configuration File 📄

**Create the file:**
```bash
vi volume-share.yaml
```

**Or use cat:**
```bash
cat > volume-share.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: volume-share-devops
spec:
  volumes:
  - name: volume-share
    emptyDir: {}
  
  containers:
  - name: volume-container-devops-1
    image: ubuntu:latest
    command: ["/bin/bash", "-c", "sleep 3600"]
    volumeMounts:
    - name: volume-share
      mountPath: /tmp/ecommerce

  - name: volume-container-devops-2
    image: ubuntu:latest
    command: ["/bin/bash", "-c", "sleep 3600"]
    volumeMounts:
    - name: volume-share
      mountPath: /tmp/demo
EOF
```

**Press `Ctrl+D` if using cat, or `:wq` if using vi**

---

## 🔍 Understanding the YAML File

### Line-by-Line Breakdown

#### 📌 Basic Information

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-share-devops
```

**What it means:**
- `apiVersion: v1` - Core Kubernetes API
- `kind: Pod` - We're creating a Pod
- `name: volume-share-devops` - Pod name (must be exact!)

---

#### 📦 Volume Definition

```yaml
spec:
  volumes:
  - name: volume-share
    emptyDir: {}
```

**What it means:**
- `volumes:` - Define volumes for pod
- `name: volume-share` - Volume name (used by containers)
- `emptyDir: {}` - Volume type (temporary storage)

**Think of it as:** Creating the USB drive 🔌

---

#### 🐳 Container 1 Definition

```yaml
containers:
- name: volume-container-devops-1
  image: ubuntu:latest
  command: ["/bin/bash", "-c", "sleep 3600"]
  volumeMounts:
  - name: volume-share
    mountPath: /tmp/ecommerce
```

---

##### Container Name

```yaml
name: volume-container-devops-1
```

**Must be exact!** (required by task)

---

##### Image

```yaml
image: ubuntu:latest
```

**Why ubuntu:latest:**
- Simple Linux container
- Has bash shell
- Perfect for testing
- `latest` tag required by task!

---

##### Command

```yaml
command: ["/bin/bash", "-c", "sleep 3600"]
```

**Why sleep:**
```
Without sleep → Container starts → Nothing to do → Exits immediately
With sleep → Container starts → Sleeps for 1 hour → Stays running
```

**Breakdown:**
- `/bin/bash` - Run bash shell
- `-c` - Execute following command
- `sleep 3600` - Sleep for 3600 seconds (1 hour)

---

##### Volume Mount

```yaml
volumeMounts:
- name: volume-share
  mountPath: /tmp/ecommerce
```

**What it means:**
- `name: volume-share` - Which volume to mount
- `mountPath: /tmp/ecommerce` - Where to mount it

**Think of it as:** Plugging USB into specific folder 📂

---

#### 🐳 Container 2 Definition

```yaml
- name: volume-container-devops-2
  image: ubuntu:latest
  command: ["/bin/bash", "-c", "sleep 3600"]
  volumeMounts:
  - name: volume-share
    mountPath: /tmp/demo
```

**Same as Container 1, but:**
- Different name: `volume-container-devops-2`
- Different mount path: `/tmp/demo`
- **Same volume:** `volume-share`

---

### How Sharing Works 🔄

```
Same volume, different paths:

Container 1 view:
/tmp/ecommerce/ ← Mounted here
    └── volume-share (actual storage)

Container 2 view:
/tmp/demo/ ← Mounted here
    └── volume-share (same storage!)

They're looking at the SAME folder!
Just from different "doors" 🚪
```

---

### Step 3: Verify YAML File 👀

```bash
cat volume-share.yaml
```

**Check for:**
- ✅ Pod name: `volume-share-devops`
- ✅ Volume name: `volume-share`
- ✅ Volume type: `emptyDir`
- ✅ Container 1 name: `volume-container-devops-1`
- ✅ Container 2 name: `volume-container-devops-2`
- ✅ Image: `ubuntu:latest` (both containers)
- ✅ Mount path 1: `/tmp/ecommerce`
- ✅ Mount path 2: `/tmp/demo`

---

### Step 4: Apply Configuration 🚀

```bash
kubectl apply -f volume-share.yaml
```

**Expected output:**
```
pod/volume-share-devops created
```

**What happens:**
```
1. Kubernetes reads YAML
   ↓
2. Creates EmptyDir volume
   ↓
3. Pulls ubuntu:latest image
   ↓
4. Starts Container 1
   ↓
5. Mounts volume at /tmp/ecommerce
   ↓
6. Starts Container 2
   ↓
7. Mounts volume at /tmp/demo
   ↓
✅ Pod running with shared volume!
```

---

### Step 5: Verify Pod Created ✅

```bash
kubectl get pods
```

**Expected output:**
```
NAME                   READY   STATUS    RESTARTS   AGE
volume-share-devops    2/2     Running   0          30s
```

**Verify:**
- ✅ Name: `volume-share-devops`
- ✅ Ready: `2/2` (both containers running)
- ✅ Status: `Running`

---

### Understanding Pod Status

| Status | Meaning | Action |
|--------|---------|--------|
| `ContainerCreating` | Starting up | Wait ⏳ |
| `Running 2/2` | Both ready ✅ | Proceed |
| `Running 1/2` | One failed ❌ | Check logs |
| `CrashLoopBackOff` | Container crashing | Fix config |

---

### Step 6: Check Pod Details 🔍

```bash
kubectl describe pod volume-share-devops
```

**Look for Volumes section:**
```
Volumes:
  volume-share:
    Type:       EmptyDir (temporary directory)
    Medium:
    SizeLimit:  <unset>
```

**Look for Mounts section:**
```
Container 1 Mounts:
  /tmp/ecommerce from volume-share (rw)

Container 2 Mounts:
  /tmp/demo from volume-share (rw)
```

**Verify:** Both containers mount same volume!

---

### Step 7: Enter Container 1 🚪

```bash
kubectl exec -it volume-share-devops -c volume-container-devops-1 -- /bin/bash
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl exec` | Execute command in container |
| `-it` | Interactive terminal |
| `volume-share-devops` | Pod name |
| `-c volume-container-devops-1` | Container name |
| `-- /bin/bash` | Command to run |

**Expected:**
```
root@volume-share-devops:/#
```

**You're now INSIDE Container 1!** 🎉

---

### Step 8: Create Test File 📝

**Inside Container 1, run:**
```bash
echo "Hello from Container 1" > /tmp/ecommerce/ecommerce.txt
```

**What this does:**
- Creates file: `ecommerce.txt`
- Content: "Hello from Container 1"
- Location: `/tmp/ecommerce/` (Container 1's view)

---

### Step 9: Verify File in Container 1 ✅

```bash
ls -l /tmp/ecommerce/
```

**Expected output:**
```
total 4
-rw-r--r-- 1 root root 23 Dec 17 10:00 ecommerce.txt
```

---

```bash
cat /tmp/ecommerce/ecommerce.txt
```

**Expected output:**
```
Hello from Container 1
```

**File created successfully!** ✅

---

### Step 10: Exit Container 1 🚪

```bash
exit
```

**Back to jump_host:**
```
thor@jump_host ~$
```

---

### Step 11: Enter Container 2 🚪

```bash
kubectl exec -it volume-share-devops -c volume-container-devops-2 -- /bin/bash
```

**Expected:**
```
root@volume-share-devops:/#
```

**You're now INSIDE Container 2!** 🎉

---

### Step 12: Verify File in Container 2 🎊

**The magic moment!** ✨

```bash
ls -l /tmp/demo/
```

**Expected output:**
```
total 4
-rw-r--r-- 1 root root 23 Dec 17 10:00 ecommerce.txt
```

**File is there!** 🎉

---

```bash
cat /tmp/demo/ecommerce.txt
```

**Expected output:**
```
Hello from Container 1
```

**🌟 SUCCESS! File created in Container 1 is visible in Container 2!**

---

### Understanding What Happened 🔍

```
Container 1 action:
echo "Hello" > /tmp/ecommerce/ecommerce.txt
    ↓
Writes to shared volume
    ↓
Container 2 view:
cat /tmp/demo/ecommerce.txt
    ↓
Reads from same shared volume
    ↓
Sees the same file!

They're using the SAME storage,
just accessing it from different paths! 📁
```

---

### Step 13: Exit Container 2 🚪

```bash
exit
```

**Back to jump_host:**
```
thor@jump_host ~$
```

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Create volume-share.yaml
   ↓
3. Define pod with 2 containers
   ↓
4. Define shared volume (emptyDir)
   ↓
5. Mount volume at different paths
   ↓
6. Apply configuration
   ↓
7. Verify pod running (2/2)
   ↓
8. Enter Container 1
   ↓
9. Create test file
   ↓
10. Verify file in Container 1
   ↓
11. Exit Container 1
   ↓
12. Enter Container 2
   ↓
13. Verify file in Container 2
   ↓
14. Exit Container 2
   ↓
✅ Shared volume working!
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] Created volume-share.yaml
- [ ] Pod name: volume-share-devops
- [ ] Volume name: volume-share
- [ ] Volume type: emptyDir
- [ ] Container 1: volume-container-devops-1
- [ ] Container 2: volume-container-devops-2
- [ ] Both images: ubuntu:latest
- [ ] Mount path 1: /tmp/ecommerce
- [ ] Mount path 2: /tmp/demo
- [ ] Pod status: Running 2/2
- [ ] File created in Container 1
- [ ] File visible in Container 2
- [ ] File content matches

---

## 🔗 Related Commands

```bash
# Pod operations
kubectl get pods                                    # List pods
kubectl get pod volume-share-devops                 # Specific pod
kubectl describe pod volume-share-devops            # Details
kubectl delete pod volume-share-devops              # Delete pod

# Container access
kubectl exec -it pod -c container -- /bin/bash      # Interactive shell
kubectl exec pod -c container -- ls /path           # Run command
kubectl logs pod -c container                       # View logs

# File operations (inside container)
echo "text" > /path/file.txt                        # Create file
cat /path/file.txt                                  # Read file
ls -l /path                                         # List files
rm /path/file.txt                                   # Delete file

# Testing
kubectl exec pod -c container1 -- ls /tmp/ecommerce # Check from C1
kubectl exec pod -c container2 -- ls /tmp/demo      # Check from C2
```

---

## 🛠️ Troubleshooting

### Issue: Pod stuck in ContainerCreating

**Check:**
```bash
kubectl describe pod volume-share-devops
```

**Look for:**
- Image pull issues
- Volume mount problems

**Solution:**
```bash
# Check events
kubectl get events --sort-by='.lastTimestamp'
```

---

### Issue: Container exits immediately

**Symptom:**
```
NAME                   READY   STATUS       RESTARTS   AGE
volume-share-devops    1/2     CrashLoop    3          2m
```

**Cause:** Missing sleep command

**Check YAML:**
```yaml
# Must have sleep command
command: ["/bin/bash", "-c", "sleep 3600"]
```

---

### Issue: File not visible in Container 2

**Check mount paths:**
```bash
# In Container 1
kubectl exec volume-share-devops -c volume-container-devops-1 -- ls /tmp/ecommerce

# In Container 2
kubectl exec volume-share-devops -c volume-container-devops-2 -- ls /tmp/demo
```

**Verify both use same volume name in YAML**

---

### Issue: Wrong container name

**Error:**
```
container not found ("volume-container-devops")
```

**Check exact names:**
```bash
kubectl get pod volume-share-devops -o jsonpath='{.spec.containers[*].name}'
```

**Use exact names with `-c` flag**

---

## 💡 Best Practices

### 1. Always Use sleep for Test Containers

```yaml
# ✅ Good - stays running
command: ["/bin/bash", "-c", "sleep 3600"]

# ❌ Bad - exits immediately
# No command
```

---

### 2. Use Descriptive Volume Names

```yaml
# ✅ Good - clear purpose
- name: volume-share
- name: shared-logs
- name: shared-config

# ⚠️ Works but unclear
- name: vol1
- name: data
```

---

### 3. Document Mount Paths

```yaml
# ✅ Good - with comments
volumeMounts:
- name: volume-share
  mountPath: /tmp/ecommerce  # Container 1's view
```

---

### 4. Test Both Directions

```bash
# ✅ Good - test both ways
# Create in C1, read in C2
# Create in C2, read in C1
```

---

## 🎯 Volume Types Comparison

| Type | Persistence | Use Case |
|------|-------------|----------|
| **emptyDir** | Pod lifetime | Temporary sharing ✅ |
| **hostPath** | Node lifetime | Node-specific data |
| **persistentVolume** | Permanent | Databases, files |
| **configMap** | Permanent | Configuration |
| **secret** | Permanent | Sensitive data |

**For this task:** emptyDir perfect for temporary sharing!

---

## 🎯 Real-World Example

### Log Collection Architecture

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: logging-pod
spec:
  volumes:
  - name: log-volume
    emptyDir: {}
  
  containers:
  - name: app-container
    image: my-app:latest
    volumeMounts:
    - name: log-volume
      mountPath: /var/log/app
  
  - name: log-shipper
    image: fluentd:latest
    volumeMounts:
    - name: log-volume
      mountPath: /logs
```

**How it works:**
1. App writes logs to `/var/log/app`
2. Fluentd reads from `/logs`
3. Same volume, different paths
4. Fluentd ships logs to central server

---

## 🎯 Key Takeaways

1. **EmptyDir** = temporary shared storage 📦
2. **Same volume** can be mounted at different paths 📂
3. **Multiple containers** can share data in one pod 🔄
4. **Data persists** within pod lifetime ⏳
5. **Perfect for** temporary data sharing 🎯
6. **Sleep command** keeps containers running 😴
7. **-c flag** specifies container in multi-container pod 🎯
8. **Volume deleted** when pod deleted 🗑️
9. **Both containers** see same files instantly ⚡
10. **No network needed** for sharing (same pod!) 🚀

---

**Day 54 Complete!** 📦✨

**Remember:** EmptyDir volumes are perfect for sharing temporary data between containers in the same pod - they see the same files instantly through different mount paths!