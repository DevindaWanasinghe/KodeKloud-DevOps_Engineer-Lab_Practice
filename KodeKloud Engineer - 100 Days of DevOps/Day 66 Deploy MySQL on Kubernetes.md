# Day 66: Deploy MySQL on Kubernetes 🗄️

## Task Overview
Deploy a MySQL database on Kubernetes with persistent storage, secrets for credentials, and NodePort service.

**Requirements:**
- PersistentVolume: `mysql-pv` (250Mi)
- PersistentVolumeClaim: `mysql-pv-claim` (250Mi)
- Deployment: `mysql-deployment`
- Service: `mysql` (NodePort 30007)
- Secrets: Root password, user credentials, database name
- Mount path: `/var/lib/mysql`

**Critical:** PV must bind to PVC (not dynamic provisioning!)

---

##  What Are We Doing and Why?

### What is MySQL? 🗄️

**MySQL = Popular relational database**

```
Like a digital filing cabinet:
- Stores data in tables 
- Relationships between data
- SQL queries to find info

Used by: WordPress, Facebook, YouTube, etc.
```

---

### Why Persistent Storage? 

```
Without PersistentVolume:
Pod restarts → Data lost! ❌

Think: Computer crashes
- RAM data gone 
- Hard drive data stays ✅

With PersistentVolume:
Pod restarts → Data safe! ✅
Container deleted → Data safe! ✅
Pod deleted → Data stays! ✅

Like plugging in external hard drive! 
```

---

### Why Secrets? 

```
Without Secrets:
password: YUIidhb667  ← Visible in YAML! ❌
Anyone can read it!

With Secrets:
password: <stored in secret>  ← Encrypted! ✅
Base64 encoded
Separate from code

Like a locked password manager! 
```

---

## MySQL Architecture

```
MySQL Deployment
    ↓
Pod (mysql-deployment)
    ├── Container: mysql:5.7
    │   ├── Port: 3306
    │   ├── Environment variables (from Secrets):
    │   │   ├── MYSQL_ROOT_PASSWORD
    │   │   ├── MYSQL_DATABASE
    │   │   ├── MYSQL_USER
    │   │   └── MYSQL_PASSWORD
    │   └── Volume mount: /var/lib/mysql
    └── Storage:
        └── PersistentVolumeClaim (mysql-pv-claim)
            └── PersistentVolume (mysql-pv)
                └── HostPath: /mnt/data
```

---

## Common Mistake: Dynamic Provisioning

### The Problem You Had Before

```
What happened:
1. Created PV: mysql-pv ✅
2. Created PVC: mysql-pv-claim ✅
3. But they didn't connect! ❌

Kubernetes said:
"I'll create a new volume for you!" 
(Dynamic Provisioning)

Result:
mysql-pv: Available (unused)
mysql-pv-claim: Bound to auto-created volume
Task failed! ❌
```

---

### The Solution: StorageClassName

```
Without storageClassName:
PV: mysql-pv (no class)
PVC: (no class) → Creates dynamic volume

With storageClassName:
PV: mysql-pv (class: manual)
PVC: (class: manual) → Binds to mysql-pv 

They find each other! 🔗
```

---

## 🖥️ Server Information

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

### Step 2: Create Secrets 

**Root password secret:**
```bash
kubectl create secret generic mysql-root-pass \
  --from-literal=password=YUIidhb667
```

**User credentials secret:**
```bash
kubectl create secret generic mysql-user-pass \
  --from-literal=username=kodekloud_cap \
  --from-literal=password=ksH85UJjhb
```

**Database name secret:**
```bash
kubectl create secret generic mysql-db-url \
  --from-literal=database=kodekloud_db5
```

---

### Understanding Secrets Creation

**Command format:**
```bash
kubectl create secret generic <name> --from-literal=key=value
```

**Breakdown:**
- `kubectl create secret` - Create secret
- `generic` - Generic type (key-value pairs)
- `<name>` - Secret name (referenced in deployment)
- `--from-literal=key=value` - Store key-value pair

**Multiple key-value pairs:**
```bash
kubectl create secret generic mysql-user-pass \
  --from-literal=username=kodekloud_cap \
  --from-literal=password=ksH85UJjhb
  # Two key-value pairs in one secret!
```

---

### Step 3: Verify Secrets Created ✅

```bash
kubectl get secrets
```

**Expected output:**
```
NAME                TYPE     DATA   AGE
mysql-root-pass     Opaque   1      30s
mysql-user-pass     Opaque   2      20s
mysql-db-url        Opaque   1      10s
```

**Verify:**
- ✅ `mysql-root-pass` - 1 key (password)
- ✅ `mysql-user-pass` - 2 keys (username, password)
- ✅ `mysql-db-url` - 1 key (database)

---

### Step 4: Create Storage Configuration 

**Create file:**
```bash
vi mysql-storage.yaml
```

**⚠️ CRITICAL: Include storageClassName!**

**Paste this content:**
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  storageClassName: manual
  capacity:
    storage: 250Mi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 250Mi
```

**Save:** Press `Esc`, type `:wq`, press `Enter`

---

## 🔍 Understanding PersistentVolume

### Complete PV Configuration

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  storageClassName: manual
  capacity:
    storage: 250Mi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/mnt/data"
```

---

### Name

```yaml
metadata:
  name: mysql-pv
```

**Must be exact:** `mysql-pv`

**Why critical:** Validation checks this exact name!

---

### StorageClassName

```yaml
storageClassName: manual
```

**MOST IMPORTANT FIELD!**

**Why needed:**
```
Without it:
- PVC creates dynamic volume
- mysql-pv remains unused
- Task fails! ❌

With it:
- PVC binds to mysql-pv
- No dynamic provisioning
- Task succeeds! ✅
```

---

### Capacity

```yaml
capacity:
  storage: 250Mi
```

**Must match requirement:** 250Mi

**Units:**
- Mi = Mebibyte (1024² bytes)
- Gi = Gibibyte (1024³ bytes)
- 250Mi = ~262 MB

---

### Access Modes

```yaml
accessModes:
  - ReadWriteOnce
```

**Options:**

| Mode | Abbreviation | Meaning |
|------|--------------|---------|
| ReadWriteOnce | RWO | One node, read-write ✅ |
| ReadOnlyMany | ROX | Multiple nodes, read-only |
| ReadWriteMany | RWX | Multiple nodes, read-write |

**For MySQL:** RWO is correct (single database instance)

---

### HostPath

```yaml
hostPath:
  path: "/mnt/data"
```

**What it means:**
```
Uses directory on Kubernetes node
Path: /mnt/data on node
Simple, local storage

Good for: Testing, development
Not for: Production (use cloud storage)
```

---

## 🔍 Understanding PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 250Mi
```

---

### StorageClassName (Critical!)

```yaml
storageClassName: manual
```

**Must match PV!**

```
PV storageClassName: manual
PVC storageClassName: manual
Match → They bind! ✅

Different classes → No binding! ❌
```

---

### Resources Request

```yaml
resources:
  requests:
    storage: 250Mi
```

**What it means:**
- Requesting 250Mi storage
- Must match or be less than PV capacity
- PV: 250Mi, PVC: 250Mi ✅

---

### Step 5: Apply Storage Configuration 🚀

```bash
kubectl apply -f mysql-storage.yaml
```

**Expected output:**
```
persistentvolume/mysql-pv created
persistentvolumeclaim/mysql-pv-claim created
```

---

### Step 6: Verify Storage Binding 🔗

```bash
kubectl get pv
```

**Expected output:**
```
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                    STORAGECLASS   AGE
mysql-pv   250Mi      RWO            Retain           Bound    default/mysql-pv-claim   manual         30s
```

**CRITICAL CHECK:**
- ✅ STATUS: `Bound` (not Available!)
- ✅ CLAIM: `default/mysql-pv-claim`
- ✅ STORAGECLASS: `manual`

---

```bash
kubectl get pvc
```

**Expected output:**
```
NAME             STATUS   VOLUME     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
mysql-pv-claim   Bound    mysql-pv   250Mi      RWO            manual         30s
```

**CRITICAL CHECK:**
- ✅ STATUS: `Bound`
- ✅ VOLUME: `mysql-pv` (not pvc-xxxx!)
- ✅ STORAGECLASS: `manual`

---

### Troubleshooting: PV Not Bound

**If PV shows Available:**
```
NAME       STATUS      CLAIM
mysql-pv   Available   
```

**Cause:** StorageClassName mismatch or missing

**Fix:**
```bash
# Delete and recreate with storageClassName
kubectl delete pvc mysql-pv-claim
kubectl delete pv mysql-pv

# Edit yaml to include storageClassName: manual
vi mysql-storage.yaml

# Apply again
kubectl apply -f mysql-storage.yaml
```

---

### Step 7: Create MySQL Deployment 🗄️

**Create file:**
```bash
vi mysql-deployment.yaml
```

**Paste this content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deployment
spec:
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:5.7
        ports:
        - containerPort: 3306
          name: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-root-pass
              key: password
        - name: MYSQL_DATABASE
          valueFrom:
            secretKeyRef:
              name: mysql-db-url
              key: database
        - name: MYSQL_USER
          valueFrom:
            secretKeyRef:
              name: mysql-user-pass
              key: username
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-user-pass
              key: password
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-persistent-storage
        persistentVolumeClaim:
          claimName: mysql-pv-claim
```

---

## Understanding MySQL Deployment

### Image

```yaml
image: mysql:5.7
```

**Why mysql:5.7:**
- Stable version
- Well-tested
- Compatible
- Alternative: `mysql:8.0`

---

### Port Configuration

```yaml
ports:
- containerPort: 3306
  name: mysql
```

**Port 3306:**
```
Standard MySQL port
Like:
- HTTP: 80
- HTTPS: 443
- Redis: 6379
- MySQL: 3306
```

---

### Environment Variables (from Secrets)

#### Root Password

```yaml
- name: MYSQL_ROOT_PASSWORD
  valueFrom:
    secretKeyRef:
      name: mysql-root-pass
      key: password
```

**How it works:**
```
1. Looks for secret: mysql-root-pass
2. Gets value from key: password
3. Sets as: MYSQL_ROOT_PASSWORD=YUIidhb667
4. MySQL uses it as root password
```

---

#### Database Name

```yaml
- name: MYSQL_DATABASE
  valueFrom:
    secretKeyRef:
      name: mysql-db-url
      key: database
```

**What it does:**
```
MySQL creates database: kodekloud_db5
Automatically on startup!
```

---

#### User Credentials

```yaml
- name: MYSQL_USER
  valueFrom:
    secretKeyRef:
      name: mysql-user-pass
      key: username

- name: MYSQL_PASSWORD
  valueFrom:
    secretKeyRef:
      name: mysql-user-pass
      key: password
```

**What it does:**
```
MySQL creates user: kodekloud_cap
With password: ksH85UJjhb
Grants access to kodekloud_db5
```

---

### Volume Mount

```yaml
volumeMounts:
- name: mysql-persistent-storage
  mountPath: /var/lib/mysql
```

**Why /var/lib/mysql:**
```
Standard MySQL data directory
Where database files stored:
- Tables
- Indexes
- Logs
- Configuration

Must persist for data survival!
```

---

### Volume Reference

```yaml
volumes:
- name: mysql-persistent-storage
  persistentVolumeClaim:
    claimName: mysql-pv-claim
```

**How it connects:**
```
1. Volume named: mysql-persistent-storage
2. References PVC: mysql-pv-claim
3. PVC bound to PV: mysql-pv
4. PV uses hostPath: /mnt/data

Complete chain! 🔗
```

---

### Step 8: Apply MySQL Deployment 

```bash
kubectl apply -f mysql-deployment.yaml
```

**Expected output:**
```
deployment.apps/mysql-deployment created
```

---

### Step 9: Verify Pod Running 

```bash
kubectl get pods
```

**Expected output:**
```
NAME                               READY   STATUS    RESTARTS   AGE
mysql-deployment-f89dd4b8c-czrzr   1/1     Running   0          30s
```

**Verify:**
- ✅ READY: `1/1`
- ✅ STATUS: `Running`

---

### Step 10: Create MySQL Service 

**Create file:**
```bash
vi mysql-service.yaml
```

**Paste this content:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: NodePort
  selector:
    app: mysql
  ports:
  - port: 3306
    targetPort: 3306
    nodePort: 30007
```

---

## Understanding MySQL Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: NodePort
  selector:
    app: mysql
  ports:
  - port: 3306
    targetPort: 3306
    nodePort: 30007
```

---

### Service Type: NodePort

```yaml
type: NodePort
```

**What it does:**
```
Opens port on all nodes
External access to database
Port: 30007 (specified)

Access: <node-ip>:30007
```

---

### Selector

```yaml
selector:
  app: mysql
```

**Matches deployment label:**
```
Deployment labels: app=mysql
Service selector: app=mysql
Match → Connection! ✅
```

---

### Ports

```yaml
ports:
- port: 3306
  targetPort: 3306
  nodePort: 30007
```

**Port flow:**
```
External request
    ↓
NodePort: 30007 (node level)
    ↓
Service Port: 3306 (service level)
    ↓
TargetPort: 3306 (container level)
    ↓
MySQL
```

---

### Step 11: Apply MySQL Service 

```bash
kubectl apply -f mysql-service.yaml
```

**Expected output:**
```
service/mysql created
```

---

### Step 12: Verify Service Created 

```bash
kubectl get svc mysql
```

**Expected output:**
```
NAME    TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
mysql   NodePort   10.96.100.100   <none>        3306:30007/TCP   30s
```

**Verify:**
- ✅ TYPE: `NodePort`
- ✅ PORT(S): `3306:30007/TCP`

---

##  Complete Workflow

```
1. SSH to jump_host
   ↓
2. Create secrets (3 secrets)
   ↓
3. Verify secrets created
   ↓
4. Create mysql-storage.yaml
   ↓
5. Include storageClassName: manual (CRITICAL!)
   ↓
6. Apply storage configuration
   ↓
7. Verify PV bound to PVC
   ↓
8. Create mysql-deployment.yaml
   ↓
9. Configure environment from secrets
   ↓
10. Mount PVC as volume
   ↓
11. Apply deployment
   ↓
12. Verify pod running
   ↓
13. Create mysql-service.yaml
   ↓
14. Set NodePort to 30007
   ↓
15. Apply service
   ↓
16. Verify service created
   ↓
✅ MySQL deployed with persistent storage!
```

---

## Final Verification Checklist

```bash
# 1. Check PV (must be Bound!)
kubectl get pv
# STATUS: Bound ✅
# CLAIM: default/mysql-pv-claim ✅
# STORAGECLASS: manual ✅

# 2. Check PVC (must bind to mysql-pv!)
kubectl get pvc
# STATUS: Bound ✅
# VOLUME: mysql-pv ✅ (NOT pvc-xxxx!)

# 3. Check Secrets
kubectl get secrets
# mysql-root-pass ✅
# mysql-user-pass ✅
# mysql-db-url ✅

# 4. Check Pod
kubectl get pods
# STATUS: Running ✅
# READY: 1/1 ✅

# 5. Check Service
kubectl get svc mysql
# TYPE: NodePort ✅
# PORT(S): 3306:30007/TCP ✅
```

---

## 🔗 Related Commands

```bash
# Secrets
kubectl get secrets                          # List secrets
kubectl describe secret mysql-root-pass      # Details
kubectl get secret mysql-root-pass -o yaml   # Full YAML

# Storage
kubectl get pv                               # List PersistentVolumes
kubectl get pvc                              # List PersistentVolumeClaims
kubectl describe pv mysql-pv                 # PV details
kubectl describe pvc mysql-pv-claim          # PVC details

# Deployment & Pods
kubectl get deployments                      # List deployments
kubectl get pods                             # List pods
kubectl describe pod pod-name                # Pod details
kubectl logs pod-name                        # Pod logs

# Service
kubectl get svc                              # List services
kubectl describe svc mysql                   # Service details

# MySQL operations
kubectl exec -it pod-name -- mysql -u root -p   # Access MySQL
# Password: YUIidhb667
```

---

## 🛠️ Troubleshooting

### Issue: PV Shows "Available" Not "Bound"

**Symptom:**
```
NAME       STATUS      CLAIM
mysql-pv   Available   
```

**Cause:** PVC using dynamic provisioning

**Fix:**
```bash
# Add storageClassName to both PV and PVC
# Delete and recreate
kubectl delete pvc mysql-pv-claim
kubectl delete pv mysql-pv
# Edit yaml, apply again
```

---

### Issue: Pod CrashLoopBackOff

**Check logs:**
```bash
kubectl logs pod-name
```

**Common causes:**
- Missing secrets
- Wrong secret names
- PVC not bound
- Invalid root password

---

### Issue: Can't Connect to MySQL

**Check service:**
```bash
kubectl get svc mysql
# Verify nodePort: 30007
```

**Test connection:**
```bash
kubectl exec -it pod-name -- mysql -u root -p
# Enter password: YUIidhb667
```

---

## 💡 Best Practices

### 1. Always Use storageClassName

```yaml
# ✅ Good - explicit binding
spec:
  storageClassName: manual

# ❌ Bad - dynamic provisioning
spec:
  # No storageClassName
```

---

### 2. Use Secrets for Passwords

```yaml
# ✅ Good - from secret
env:
- name: MYSQL_ROOT_PASSWORD
  valueFrom:
    secretKeyRef:
      name: mysql-root-pass
      key: password

# ❌ Bad - plain text
env:
- name: MYSQL_ROOT_PASSWORD
  value: "YUIidhb667"
```

---

### 3. Specify MySQL Version

```yaml
# ✅ Good - specific version
image: mysql:5.7

# ⚠️ Avoid - unpredictable
image: mysql:latest
```

---

## 🎯 Key Takeaways

1. **PersistentVolume** = persistent storage 💾
2. **PVC** binds to PV 🔗
3. **storageClassName** prevents dynamic provisioning ⚠️
4. **Secrets** protect passwords 🔐
5. **secretKeyRef** loads values from secrets 🔑
6. **Environment variables** configure MySQL 🐬
7. **/var/lib/mysql** = MySQL data directory 📁
8. **NodePort 30007** = external access 🚪
9. **PV must show Bound** status ✅
10. **Validation checks** exact names! 📋

---

**Day 66 Complete!** 🎉✨

**Remember:** The storageClassName field is CRITICAL - without it, Kubernetes creates a dynamic volume and your manually created PV remains unused, causing the task to fail!