# Day 61: Init Containers in Kubernetes 

## Task Overview

Create a Kubernetes deployment that uses Init Containers to perform pre-configuration tasks before the main application container starts. The init container will create a welcome message file that the main container will continuously read and display.

## Objectives

- Create a deployment named `ic-deploy-devops`
- Configure an init container to create a message file
- Configure a main container to read and display the message
- Use a shared volume (emptyDir) between containers
- Understand the init container execution flow

## What You'll Learn

- Understanding Init Containers and their purpose
- Creating deployments with init containers
- Using emptyDir volumes for inter-container communication
- Container execution order and dependencies
- Sharing data between init and main containers

## What Are Init Containers?

**Init Containers** are like "setup assistants" 🔧 that run before your main application starts in the same Pod.

### The Setup Crew Analogy 
Think of making a movie:

**Init Container** = The setup crew that arrives early
- Sets up lights, cameras, props
- Prepares the stage
- Must finish their work before filming starts
- Leaves once setup is complete

**Main Container** = The actors who perform
- Arrives after setup is done
- Uses what the setup crew prepared
- Performs the actual work
- Stays running for the entire show

### Why Use Init Containers?

1. **Preparation** 📝 - Create files, download data, or configure settings before the app starts
2. **Waiting** ⏰ - Wait for external services (like databases) to be ready
3. **Security** 🔒 - Run privileged setup tasks separately from the main app
4. **Separation of Concerns** 🎯 - Keep setup logic separate from application logic

### Key Characteristics

```
Init Container Behavior:
- ✅ Runs BEFORE main container
- ✅ Must complete successfully
- ✅ Runs to completion (not continuously)
- ✅ Runs in sequence (if multiple)
- ✅ Shares volumes with main container
- ❌ Cannot run at the same time as main container
```

## Prerequisites

- Access to jump_host server (User: thor, Password: mjolnir123)
- kubectl configured to work with Kubernetes cluster
- Basic understanding of YAML and containers

## Why Are We Doing This?

**The Scenario**: Some applications need configuration files or data to exist before they can start. You can't always build these into the container image (they might be environment-specific or change frequently).

**The Solution**: Use an init container to create the necessary files, then the main container can use them immediately when it starts.

**Our Example**: 
- Init container writes a welcome message to a file
- Main container continuously reads and displays that message
- Both share a common volume to exchange the file

## 📝 Step-by-Step Implementation

### Step 1: Create the Deployment File 

Create a YAML file for the deployment:

```bash
vi ic-deploy.yaml
```

**Instructions**:
- Press `i` to enter insert mode
- Paste the content below
- Press `Esc`
- Type `:wq` and press Enter to save

### Step 2: Write the Configuration 

**ic-deploy.yaml content**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ic-deploy-devops
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ic-devops
  template:
    metadata:
      labels:
        app: ic-devops
    spec:
      volumes:
      - name: ic-volume-devops
        emptyDir: {}
      
      initContainers:
      - name: ic-msg-devops
        image: ubuntu:latest
        command: ['/bin/bash', '-c', 'echo Init Done - Welcome to xFusionCorp Industries > /ic/news']
        volumeMounts:
        - name: ic-volume-devops
          mountPath: /ic
      
      containers:
      - name: ic-main-devops
        image: ubuntu:latest
        command: ['/bin/bash', '-c', 'while true; do cat /ic/news; sleep 5; done']
        volumeMounts:
        - name: ic-volume-devops
          mountPath: /ic
```

### Breaking Down the Configuration 

**1. Deployment Metadata**:
```yaml
metadata:
  name: ic-deploy-devops        # Deployment name (as required)

spec:
  replicas: 1                   # Run 1 pod instance
  selector:
    matchLabels:
      app: ic-devops            # Find pods with this label
```

**2. Pod Template**:
```yaml
  template:
    metadata:
      labels:
        app: ic-devops          # Label for the pods
```

**3. Volumes Definition**:
```yaml
    spec:
      volumes:
      - name: ic-volume-devops  # Volume name (shared between containers)
        emptyDir: {}            # EmptyDir = temporary storage in pod
```

**What is emptyDir?** 🗂️
- A temporary directory created when pod starts
- Exists as long as the pod lives
- Deleted when pod is removed
- Perfect for sharing data between containers in the same pod
- Starts empty (hence the name)

**4. Init Container Configuration**:
```yaml
      initContainers:
      - name: ic-msg-devops                # Init container name
        image: ubuntu:latest               # Ubuntu image
        command:                           # Command to run
          ['/bin/bash', '-c', 'echo Init Done - Welcome to xFusionCorp Industries > /ic/news']
        volumeMounts:
        - name: ic-volume-devops           # Mount the shared volume
          mountPath: /ic                   # Mount at /ic directory
```

**What this does**: 
- Starts an Ubuntu container
- Runs a bash command that creates a file `/ic/news`
- Writes the welcome message into that file
- Exits after completion

**5. Main Container Configuration**:
```yaml
      containers:
      - name: ic-main-devops               # Main container name
        image: ubuntu:latest               # Ubuntu image
        command:                           # Command to run
          ['/bin/bash', '-c', 'while true; do cat /ic/news; sleep 5; done']
        volumeMounts:
        - name: ic-volume-devops           # Mount the same shared volume
          mountPath: /ic                   # Mount at /ic directory
```

**What this does**:
- Starts after init container finishes
- Runs an infinite loop
- Reads the `/ic/news` file every 5 seconds
- Prints the content (the welcome message)
- Keeps running continuously

### Step 3: Apply the Configuration 🚀

Deploy to Kubernetes:

```bash
kubectl apply -f ic-deploy.yaml
```

**Expected output**:
```
deployment.apps/ic-deploy-devops created
```

### Step 4: Monitor the Deployment 👀

Watch the pod initialization process:

```bash
# Watch pod creation in real-time
kubectl get pods -w
```

**You'll see status progression**:
```
NAME                               READY   STATUS     RESTARTS   AGE
ic-deploy-devops-xxxxxxxxx-xxxxx   0/1     Init:0/1   0          5s   ← Init container running
ic-deploy-devops-xxxxxxxxx-xxxxx   0/1     PodInitializing   0   10s  ← Init done, starting main
ic-deploy-devops-xxxxxxxxx-xxxxx   1/1     Running    0          15s  ← Main container running
```

Press `Ctrl+C` to stop watching.

### Step 5: Verify the Results ✅

Check if everything is working:

```bash
# Get pod name
kubectl get pods

# View the logs (should show the welcome message)
kubectl logs <pod-name>

# Follow logs in real-time
kubectl logs -f <pod-name>
```

**Expected output**:
```
Init Done - Welcome to xFusionCorp Industries
Init Done - Welcome to xFusionCorp Industries
Init Done - Welcome to xFusionCorp Industries
...
```

The message should repeat every 5 seconds! 🎉

## 🔍 Understanding the Execution Flow

```
1. Pod Creation Starts
        ↓
2. Volume Created (ic-volume-devops - emptyDir)
        ↓
3. Init Container Starts (ic-msg-devops)
        ↓
4. Init Container Mounts Volume at /ic
        ↓
5. Init Container Writes: /ic/news
   Content: "Init Done - Welcome to xFusionCorp Industries"
        ↓
6. Init Container Completes Successfully
        ↓
7. Main Container Starts (ic-main-devops)
        ↓
8. Main Container Mounts Same Volume at /ic
        ↓
9. Main Container Reads: /ic/news
        ↓
10. Main Container Prints Content Every 5 Seconds
        ↓
11. Loop Continues Indefinitely
```

## 🧪 Testing and Verification

### Check Pod Status

```bash
# Get detailed pod information
kubectl describe pod <pod-name>

# Look for init container section
kubectl describe pod <pod-name> | grep -A10 "Init Containers"

# Check main container section
kubectl describe pod <pod-name> | grep -A10 "Containers:"
```

### Verify Init Container Logs

```bash
# View init container logs
kubectl logs <pod-name> -c ic-msg-devops

# Should show nothing (command only writes to file)
```

### Verify Main Container Logs

```bash
# View main container logs
kubectl logs <pod-name> -c ic-main-devops

# Should show welcome message repeating
```

### Check Volume Mount

```bash
# Execute commands inside the main container
kubectl exec -it <pod-name> -- ls -la /ic

# Should show the 'news' file

# Read the file content
kubectl exec -it <pod-name> -- cat /ic/news

# Should show: Init Done - Welcome to xFusionCorp Industries
```

## ⚠️ Common Errors and Solutions

### Error 1: Pod Stuck in Init:0/1 ❌

**Symptom**: Pod status shows `Init:0/1` and never progresses

**Causes**:
- Init container command failed
- Syntax error in command
- Image pull failed

**How to diagnose**:
```bash
# Check init container logs
kubectl logs <pod-name> -c ic-msg-devops

# Describe pod for events
kubectl describe pod <pod-name>
```

**Common fixes**:
```bash
# Check if command syntax is correct
# Verify the echo command writes successfully
# Ensure volume is mounted correctly
```

### Error 2: Init:CrashLoopBackOff ❌

**Symptom**: Init container keeps restarting

**Causes**:
- Command returns non-zero exit code
- Wrong command syntax
- Missing dependencies

**Fix**:
```bash
# Check init container logs for errors
kubectl logs <pod-name> -c ic-msg-devops

# Verify command in YAML is correct
kubectl get deployment ic-deploy-devops -o yaml
```

### Error 3: Main Container Can't Read File ❌

**Symptom**: Main container logs show errors or empty output

**Causes**:
- Init container didn't write file successfully
- Volume not mounted correctly
- Wrong file path

**How to diagnose**:
```bash
# Check if file exists
kubectl exec -it <pod-name> -- ls -la /ic

# Try to read the file manually
kubectl exec -it <pod-name> -- cat /ic/news
```

### Error 4: Wrong Volume Mount Path ❌

**Problem**: Volume mounted at wrong location

**Symptoms**: File not found errors

**Fix**: Ensure both init and main containers use the same mount path (`/ic`)

## 🎓 Key Concepts Learned

1. **Init Containers** - Run before main containers to perform setup
2. **emptyDir Volume** - Temporary storage shared between containers
3. **Volume Mounts** - Attaching storage to specific paths in containers
4. **Container Commands** - Using bash commands in container definitions
5. **Pod Lifecycle** - Init → Main container execution flow
6. **Inter-Container Communication** - Sharing data via volumes

## 🔧 Advanced Use Cases for Init Containers

### 1. Wait for Service to be Ready
```yaml
initContainers:
- name: wait-for-db
  image: busybox
  command: ['sh', '-c', 'until nc -z database 5432; do sleep 2; done']
```

### 2. Clone Git Repository
```yaml
initContainers:
- name: git-clone
  image: alpine/git
  command: ['git', 'clone', 'https://github.com/repo.git', '/data']
  volumeMounts:
  - name: code
    mountPath: /data
```

### 3. Download Configuration
```yaml
initContainers:
- name: download-config
  image: busybox
  command: ['wget', '-O', '/config/app.conf', 'https://example.com/config']
  volumeMounts:
  - name: config
    mountPath: /config
```

## 🧹 Cleanup Commands

Remove the deployment:

```bash
# Delete the deployment
kubectl delete deployment ic-deploy-devops

# Verify deletion
kubectl get pods
kubectl get deployments
```

## 📊 Init Container vs Main Container

| Feature | Init Container | Main Container |
|---------|---------------|----------------|
| **Purpose** | Setup/preparation | Run application |
| **Execution** | Runs once to completion | Runs continuously |
| **Order** | Runs first (sequential) | Runs after all init containers |
| **Restart** | Restarts if fails | Restarts based on restart policy |
| **Networking** | Limited (no services ready) | Full networking available |
| **Logs** | Preserved after completion | Active while running |
| **Multiple** | Run in sequence | Run in parallel |

## 🔍 Useful Commands Reference

```bash
# View deployment details
kubectl describe deployment ic-deploy-devops

# Get pod name with label
kubectl get pods -l app=ic-devops

# Check init container status
kubectl get pod <pod-name> -o jsonpath='{.status.initContainerStatuses}'

# View specific container logs
kubectl logs <pod-name> -c ic-msg-devops
kubectl logs <pod-name> -c ic-main-devops

# Execute command in main container
kubectl exec -it <pod-name> -- /bin/bash

# Watch pod events
kubectl get events --field-selector involvedObject.name=<pod-name>

# Scale deployment
kubectl scale deployment ic-deploy-devops --replicas=3
```

## ✅ Validation Checklist

- [ ] ic-deploy.yaml file created
- [ ] Deployment named `ic-deploy-devops`
- [ ] Replicas set to 1
- [ ] Labels `app: ic-devops` configured
- [ ] Volume named `ic-volume-devops` (emptyDir type)
- [ ] Init container named `ic-msg-devops`
- [ ] Init container uses `ubuntu:latest`
- [ ] Init container writes message to `/ic/news`
- [ ] Main container named `ic-main-devops`
- [ ] Main container uses `ubuntu:latest`
- [ ] Main container reads from `/ic/news` every 5 seconds
- [ ] Both containers mount volume at `/ic`
- [ ] Pod status shows `Running`
- [ ] Logs display welcome message repeatedly

## 🎉 Success Criteria

- Deployment created successfully
- Pod shows status: `Running` (not `Init:0/1`)
- Init container completed without errors
- Main container logs show welcome message
- Message repeats every 5 seconds
- File `/ic/news` exists in main container

## 📌 Important Notes

- Init containers run **before** main containers (never simultaneously)
- Init containers must complete **successfully** or pod won't start
- Multiple init containers run **sequentially** (one after another)
- Main containers can access files created by init containers via shared volumes
- **emptyDir** volumes are deleted when pod is removed
- Init container logs are preserved even after completion
- Container names must be unique within a pod

## 🔗 Additional Resources

- [Kubernetes Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [EmptyDir Volumes](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir)

---

**Day 61 Complete! You've successfully learned how to use Init Containers in Kubernetes! 🎊**