# Day 62: Manage Secrets in Kubernetes 🔐

## Task Overview

Create and manage Kubernetes Secrets to securely store sensitive information (license keys, passwords) and mount them into pods so applications can access them without exposing the data in configuration files.

## Objectives

- Create a generic secret named `ecommerce` from an existing file
- Create a pod named `secret-nautilus`
- Mount the secret into the container at `/opt/apps`
- Verify the secret is accessible inside the container

## What You'll Learn

- Understanding Kubernetes Secrets
- Creating secrets from files
- Mounting secrets as volumes in pods
- Accessing secrets inside containers
- Security best practices for sensitive data

## What Are Kubernetes Secrets?

**Kubernetes Secrets** are like a **digital vault** 🔐 for storing sensitive information.

### The Problem Without Secrets

```
❌ Bad Practice:
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    env:
    - name: LICENSE_KEY
      value: "ABC123XYZ789"  # Hardcoded! Anyone can see this!
```

This is dangerous because:
- License keys are visible in configuration files
- Anyone with access to YAML files can see passwords
- Secrets get committed to Git repositories
- Hard to rotate/change credentials

### The Solution: Kubernetes Secrets

```
✅ Good Practice:
1. Store license key in a Secret (encrypted)
2. Reference the Secret in pod configuration
3. Application reads from mounted file
4. Credentials never appear in code
```

**Think of it like**: Instead of writing your password on sticky notes everywhere, you put it in a password manager and applications retrieve it when needed.

## Prerequisites

- Access to jump_host server (User: thor, Password: mjolnir123)
- kubectl configured to work with Kubernetes cluster
- File `/opt/ecommerce.txt` exists on jump_host (already created for you)
- Basic understanding of YAML and volumes

## Why Are We Doing This?

**Security** 🛡️:
- License keys and passwords should NEVER be hardcoded
- Secrets are stored in encrypted form in etcd (Kubernetes database)
- Only pods that need access can mount the secrets

**Mounting** 📂:
- The secret appears as a file inside the container
- Application reads it like any normal file
- No special code needed to decrypt

**Flexibility** 🔄:
- Update secrets without rebuilding containers
- Different secrets for different environments (dev, staging, prod)
- Easy to rotate credentials

## 📝 Step-by-Step Implementation

### Step 1: Verify the Secret File Exists 

First, check that the license file exists:

```bash
# Check if the file exists
ls -la /opt/ecommerce.txt

# View the content (to see what we're storing)
cat /opt/ecommerce.txt
```

**What you'll see**: The file contains a license key or password that needs to be kept secure.

### Step 2: Create the Secret from File 🔑

Create a Kubernetes secret using the file content:

```bash
kubectl create secret generic ecommerce --from-file=/opt/ecommerce.txt
```

**Breaking down the command**:
```bash
kubectl create secret generic    # Create a generic type secret
ecommerce                        # Name of the secret
--from-file=/opt/ecommerce.txt   # Source file containing the data
```

**Expected output**:
```
secret/ecommerce created
```

**What this does**:
- Reads the content of `/opt/ecommerce.txt`
- Creates a secret named `ecommerce`
- Stores the file content in the secret
- The filename becomes the key, content becomes the value

### Step 3: Verify the Secret Was Created 

Check that the secret exists:

```bash
# List all secrets
kubectl get secrets

# View secret details (data is base64 encoded)
kubectl describe secret ecommerce

# See the actual structure (optional)
kubectl get secret ecommerce -o yaml
```

**Expected output**:
```
NAME        TYPE     DATA   AGE
ecommerce   Opaque   1      10s
```

**Note**: The actual data is base64-encoded for storage, but Kubernetes decodes it automatically when mounted.

### Step 4: Create the Pod Configuration File 

Create a YAML file to define the pod:

```bash
vi secret-pod.yaml
```

**Instructions**:
- Press `i` to enter insert mode
- Paste the content below
- Press `Esc`
- Type `:wq` and press Enter to save

**secret-pod.yaml content**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-nautilus
spec:
  containers:
  - name: secret-container-nautilus
    image: fedora:latest
    command: ["/bin/bash", "-c", "sleep 3600"]
    volumeMounts:
    - name: secret-volume
      mountPath: "/opt/apps"
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: ecommerce
```

### Breaking Down the Configuration 

**1. Pod Metadata**:
```yaml
metadata:
  name: secret-nautilus           # Pod name (as required)
```

**2. Container Configuration**:
```yaml
spec:
  containers:
  - name: secret-container-nautilus  # Container name (as required)
    image: fedora:latest            # Fedora with latest tag
    command: ["/bin/bash", "-c", "sleep 3600"]  # Keep container running
```

**Why `sleep 3600`?** 
- Keeps the container alive for 1 hour (3600 seconds)
- Without this, Fedora container would exit immediately
- We need it running to verify the secret mounting

**3. Volume Mount**:
```yaml
    volumeMounts:
    - name: secret-volume           # Name matches volume definition below
      mountPath: "/opt/apps"        # Where to mount inside container
      readOnly: true                # Secret is read-only (security best practice)
```

**What this does**: Creates a directory `/opt/apps` inside the container where the secret files will appear.

**4. Volume Definition**:
```yaml
  volumes:
  - name: secret-volume             # Volume name
    secret:
      secretName: ecommerce         # References the secret we created
```

**What this does**: Tells Kubernetes to use the `ecommerce` secret as the source for this volume.

### Step 5: Apply the Pod Configuration 🚀

Deploy the pod:

```bash
kubectl apply -f secret-pod.yaml
```

**Expected output**:
```
pod/secret-nautilus created
```

### Step 6: Verify the Pod is Running ✅

Wait for the pod to be ready:

```bash
# Check pod status
kubectl get pods

# Watch pod status in real-time
kubectl get pods -w
```

**Expected output**:
```
NAME              READY   STATUS    RESTARTS   AGE
secret-nautilus   1/1     Running   0          30s
```

Wait until `STATUS` shows `Running` before proceeding.

### Step 7: Verify Secret is Mounted 🔍

Check if the secret is accessible inside the container:

```bash
# List files in the mounted directory
kubectl exec secret-nautilus -it -- ls -la /opt/apps

# View the secret content
kubectl exec secret-nautilus -it -- cat /opt/apps/ecommerce.txt
```

**Expected output**:
```
# ls command shows:
total 12
drwxrwxrwt 3 root root  120 Jan 04 10:30 .
drwxr-xr-x 4 root root   32 Jan 04 10:30 ..
drwxr-xr-x 2 root root   80 Jan 04 10:30 ..2025_01_04_10_30
lrwxrwxrwx 1 root root   31 Jan 04 10:30 ..data -> ..2025_01_04_10_30
lrwxrwxrwx 1 root root   22 Jan 04 10:30 ecommerce.txt -> ..data/ecommerce.txt

# cat command shows:
[Your license key/password content from the file]
```

## 🔍 Understanding How Secrets Are Mounted

### The Mounting Process

```
Host: /opt/ecommerce.txt (original file)
        ↓
kubectl create secret (encoded and stored in etcd)
        ↓
Secret Object: ecommerce
        ↓
Volume Definition in Pod (references secret)
        ↓
VolumeMount in Container (mount point: /opt/apps)
        ↓
Container: /opt/apps/ecommerce.txt (accessible as file)
```

### Secret File Structure

When a secret is mounted:
```
/opt/apps/
├── ecommerce.txt         → Symlink to actual data
├── ..data               → Symlink to versioned directory
└── ..2025_01_04_10_30   → Actual directory with data
    └── ecommerce.txt     → Real file with content
```

**Why symlinks?** Kubernetes uses symlinks to enable atomic updates of secrets without restarting containers.

## 🧪 Additional Verification Steps

### Check Pod Details

```bash
# Get detailed pod information
kubectl describe pod secret-nautilus

# Check specifically for volume mounts
kubectl describe pod secret-nautilus | grep -A10 Mounts

# Check volume sources
kubectl describe pod secret-nautilus | grep -A10 Volumes
```

### Enter the Container Interactively

```bash
# Get a bash shell inside the container
kubectl exec -it secret-nautilus -- /bin/bash

# Once inside, you can:
ls -la /opt/apps
cat /opt/apps/ecommerce.txt
pwd
exit
```

### Test Secret Accessibility

```bash
# Verify file permissions (should be read-only)
kubectl exec secret-nautilus -- stat /opt/apps/ecommerce.txt

# Try to modify the file (should fail - read-only)
kubectl exec secret-nautilus -- sh -c 'echo "test" >> /opt/apps/ecommerce.txt'
# Expected: Read-only file system error
```

## ⚠️ Common Errors and Solutions

### Error 1: Secret Not Found ❌

**Symptom**: Pod shows `CreateContainerConfigError`

**Error message**: `secret "ecommerce" not found`

**Cause**: Secret wasn't created or wrong name used

**How to diagnose**:
```bash
# Check if secret exists
kubectl get secrets

# Check pod events
kubectl describe pod secret-nautilus
```

**Fix**:
```bash
# Create the secret
kubectl create secret generic ecommerce --from-file=/opt/ecommerce.txt

# Verify creation
kubectl get secret ecommerce
```

### Error 2: File Not Found ❌

**Symptom**: `Error: open /opt/ecommerce.txt: no such file or directory`

**Cause**: The source file doesn't exist on jump_host

**Fix**:
```bash
# Check if file exists
ls -la /opt/ecommerce.txt

# If missing, create a test file
echo "license-key-12345" > /opt/ecommerce.txt

# Then create secret
kubectl create secret generic ecommerce --from-file=/opt/ecommerce.txt
```

### Error 3: Pod in CrashLoopBackOff ❌

**Symptom**: Pod keeps restarting

**Cause**: No `sleep` command - container exits immediately

**Fix**: Ensure the command in YAML includes sleep:
```yaml
command: ["/bin/bash", "-c", "sleep 3600"]
```

### Error 4: Permission Denied When Reading Secret ❌

**Symptom**: Cannot read file inside container

**Cause**: Incorrect mount path or permissions

**How to diagnose**:
```bash
# Check if directory exists
kubectl exec secret-nautilus -- ls -la /opt

# Check mount point
kubectl describe pod secret-nautilus | grep -A5 Mounts
```

### Error 5: Secret Already Exists ❌

**Symptom**: `Error: secrets "ecommerce" already exists`

**Solution**: Delete and recreate, or update:
```bash
# Option 1: Delete and recreate
kubectl delete secret ecommerce
kubectl create secret generic ecommerce --from-file=/opt/ecommerce.txt

# Option 2: Use kubectl replace
kubectl create secret generic ecommerce --from-file=/opt/ecommerce.txt --dry-run=client -o yaml | kubectl replace -f -
```

## 🎓 Key Concepts Learned

1. **Secrets** - Kubernetes objects for storing sensitive data
2. **Generic Secrets** - Secrets created from literal values or files
3. **Secret Mounting** - Making secrets available as files in containers
4. **Volume Mounts** - Attaching volumes to specific container paths
5. **Read-Only Mounts** - Preventing modification of sensitive data
6. **Base64 Encoding** - How Kubernetes stores secret data
7. **Atomic Updates** - Using symlinks for zero-downtime secret updates

## 🔒 Security Best Practices

### Do's ✅

- ✅ Always use secrets for sensitive data
- ✅ Mount secrets as read-only (`readOnly: true`)
- ✅ Use RBAC to control who can view secrets
- ✅ Enable encryption at rest for etcd
- ✅ Rotate secrets regularly
- ✅ Use different secrets for different environments

### Don'ts ❌

- ❌ Never commit secrets to Git
- ❌ Don't hardcode credentials in container images
- ❌ Don't expose secrets in logs
- ❌ Don't give broad access to secrets
- ❌ Don't use ConfigMaps for sensitive data
- ❌ Don't forget to clean up unused secrets

## 🧹 Cleanup Commands

Remove all resources:

```bash
# Delete the pod
kubectl delete pod secret-nautilus

# Delete the secret
kubectl delete secret ecommerce

# Verify deletion
kubectl get pods
kubectl get secrets
```

## 🔧 Advanced Secret Operations

### View Secret Data (Base64 Encoded)

```bash
# View secret in YAML format
kubectl get secret ecommerce -o yaml

# Decode base64 manually
kubectl get secret ecommerce -o jsonpath='{.data.ecommerce\.txt}' | base64 -d
```

### Create Secret from Literal Value

```bash
# Create secret from command line (without file)
kubectl create secret generic my-secret --from-literal=password=mysecretpassword
```

### Create Secret from Multiple Files

```bash
# Create secret with multiple key-value pairs
kubectl create secret generic multi-secret \
  --from-file=license=/opt/ecommerce.txt \
  --from-file=config=/opt/config.txt
```

### Update Existing Secret

```bash
# Edit secret interactively
kubectl edit secret ecommerce

# Replace secret from file
kubectl create secret generic ecommerce \
  --from-file=/opt/ecommerce.txt \
  --dry-run=client -o yaml | kubectl apply -f -
```

## 📊 Secret Types in Kubernetes

| Type | Purpose | Example Use Case |
|------|---------|------------------|
| `Opaque` | Generic (default) | Passwords, license keys |
| `kubernetes.io/service-account-token` | Service account tokens | Authentication |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials | Pull private images |
| `kubernetes.io/tls` | TLS certificates | HTTPS endpoints |
| `kubernetes.io/ssh-auth` | SSH credentials | Git operations |
| `kubernetes.io/basic-auth` | Basic authentication | HTTP auth |

## 🔍 Useful Commands Reference

```bash
# Create secret from file
kubectl create secret generic <name> --from-file=<path>

# Create secret from literal
kubectl create secret generic <name> --from-literal=key=value

# List all secrets
kubectl get secrets

# View secret details (without data)
kubectl describe secret <name>

# View secret data (base64 encoded)
kubectl get secret <name> -o yaml

# Decode secret data
kubectl get secret <name> -o jsonpath='{.data.<key>}' | base64 -d

# Delete secret
kubectl delete secret <name>

# Use secret as environment variable (alternative to volume)
env:
- name: LICENSE_KEY
  valueFrom:
    secretKeyRef:
      name: ecommerce
      key: ecommerce.txt
```

## ✅ Validation Checklist

- [ ] File `/opt/ecommerce.txt` exists on jump_host
- [ ] Secret `ecommerce` created successfully
- [ ] Secret contains data from the file
- [ ] Pod `secret-nautilus` created
- [ ] Container name is `secret-container-nautilus`
- [ ] Image used is `fedora:latest`
- [ ] Container has sleep command
- [ ] Secret mounted at `/opt/apps`
- [ ] Volume mount is read-only
- [ ] Pod status shows `Running`
- [ ] Can list files in `/opt/apps` inside container
- [ ] Can read secret content using `cat`
- [ ] Secret file contains correct license key

## 🎉 Success Criteria

- Secret `ecommerce` exists and contains file data
- Pod `secret-nautilus` is in `Running` state
- Can execute commands inside the container
- File `/opt/apps/ecommerce.txt` is accessible
- File content matches original `/opt/ecommerce.txt`
- Secret is mounted as read-only

## 📌 Important Notes

- Secrets are **base64-encoded**, not encrypted by default
- Enable **encryption at rest** in production clusters
- Secrets are **namespace-scoped**
- Maximum secret size is **1MB**
- Secrets are stored in **etcd** (Kubernetes database)
- Mounted secrets update automatically (with slight delay)
- **readOnly: true** prevents container from modifying secrets
- File permissions on mounted secrets: **0444** (read-only for all)

## 🔗 Additional Resources

- [Kubernetes Secrets Documentation](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Managing Secrets Securely](https://kubernetes.io/docs/tasks/configmap-secret/)
- [Encrypting Secret Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [Using Secrets as Files](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod)

---

**Day 62 Complete! You've successfully learned how to manage secrets securely in Kubernetes! 🎊**