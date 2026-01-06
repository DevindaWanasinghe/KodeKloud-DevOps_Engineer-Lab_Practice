# Day 63: Deploy Iron Gallery App on Kubernetes 

## Task Overview
Deploy a full-stack application (Iron Gallery) with frontend and database components on Kubernetes.

**Components:**
- **Namespace:** `iron-namespace-nautilus`
- **Frontend:** Iron Gallery (web application)
- **Backend:** Iron DB (MariaDB database)
- **Services:** External access + internal communication
- **Server:** Jump Host (kubectl configured)

---

## 💡 What Are We Doing and Why?

### The Big Picture 

**Iron Gallery = Photo gallery web application** 

```
Think of it like building a digital photo album:

Frontend (Gallery):
- Shows pictures to users
- User interface
- Like the storefront 🏪

Backend (Database):
- Stores image info
- Remembers settings
- Like the warehouse 🏭

Kubernetes:
- The manager keeping both running
- Ensures they stay healthy
- Scales when needed 🎯
```

---

### Why This Setup? 🤔

**Full-stack application example:**
```
1. Real-world scenario ✅
   - Most apps need frontend + backend
   - Teaching production patterns

2. Kubernetes fundamentals ✅
   - Namespaces (organization)
   - Deployments (running apps)
   - Services (networking)

3. Complete infrastructure 🏗️
   - Multiple components working together
   - Foundation for microservices
```

---

## Application Architecture

```
Users
    ↓
NodePort Service (32678)
    ↓
Iron Gallery Deployment
    ├── Pod: iron-gallery-container-nautilus
    │   ├── Image: kodekloud/irongallery:2.0
    │   ├── Volumes: config, images
    │   └── Limits: 100Mi memory, 50m CPU
    │
    └── Connected to →
        
ClusterIP Service (3306)
    ↓
Iron DB Deployment
    └── Pod: iron-db-container-nautilus
        ├── Image: kodekloud/irondb:2.0
        ├── Environment: MySQL settings
        └── Volume: database storage
```

---

## Understanding Namespaces

**Namespace = Separate room for your project** 📦

```
Kubernetes Cluster = Hotel 🏨

Default namespace = Lobby (shared space)
iron-namespace-nautilus = Private room (your project)

Benefits:
✅ Organization (keep projects separate)
✅ Resource isolation
✅ Access control
✅ No name conflicts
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

### Step 2: Create Namespace 🏠

```bash
kubectl create namespace iron-namespace-nautilus
```

**Expected output:**
```
namespace/iron-namespace-nautilus created
```

**Why create namespace:**
```
Keeps everything organized:
- All resources in one place
- Separate from other projects
- Easy to manage and delete

Think: Creating a project folder 📁
```

---

### Step 3: Verify Namespace Created ✅

```bash
kubectl get namespaces
```

**Expected output:**
```
NAME                       STATUS   AGE
default                    Active   10d
iron-namespace-nautilus    Active   10s
kube-system                Active   10d
```

**Or shorter:**
```bash
kubectl get ns
```

---

### Step 4: Create Iron Gallery Deployment 🖼️

**Create file:**
```bash
vi iron-gallery.yaml
```

**Paste this content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-gallery-deployment-nautilus
  namespace: iron-namespace-nautilus
  labels:
    run: iron-gallery
spec:
  replicas: 1
  selector:
    matchLabels:
      run: iron-gallery
  template:
    metadata:
      labels:
        run: iron-gallery
    spec:
      containers:
      - name: iron-gallery-container-nautilus
        image: kodekloud/irongallery:2.0
        resources:
          limits:
            memory: "100Mi"
            cpu: "50m"
        volumeMounts:
        - name: config
          mountPath: /usr/share/nginx/html/data
        - name: images
          mountPath: /usr/share/nginx/html/uploads
      volumes:
      - name: config
        emptyDir: {}
      - name: images
        emptyDir: {}
```

**Save:** Press `Esc`, type `:wq`, press `Enter`

---

## 🔍 Understanding Iron Gallery Deployment

### ⚠️ Critical: YAML Indentation!

**Common mistake:**
```yaml
# ❌ WRONG - volumes at wrong level
spec:
  replicas: 1
  template:
    spec:
      containers:
      - name: container
volumes:  # ← Too far left!
- name: config
```

**Correct:**
```yaml
# ✅ CORRECT - volumes inside template.spec
spec:
  replicas: 1
  template:
    spec:
      containers:
      - name: container
      volumes:  # ← Same level as containers!
      - name: config
```

---

### Metadata Section

```yaml
metadata:
  name: iron-gallery-deployment-nautilus
  namespace: iron-namespace-nautilus
  labels:
    run: iron-gallery
```

**Explanation:**
- `name` - Deployment name (must be exact!)
- `namespace` - Where to create it
- `labels` - Tags for organization

---

### Replicas

```yaml
spec:
  replicas: 1
```

**Means:** Run 1 copy of the pod

**Why 1:**
```
For testing/development ✅
Production might use 3-5 for high availability
```

---

### Selector

```yaml
selector:
  matchLabels:
    run: iron-gallery
```

**Purpose:** How Deployment finds its pods

**Must match** template labels!

---

### Pod Template

```yaml
template:
  metadata:
    labels:
      run: iron-gallery
  spec:
    containers:
    - name: iron-gallery-container-nautilus
      image: kodekloud/irongallery:2.0
```

**This is the pod blueprint:**
- Labels: Must match selector!
- Container name: Must be exact!
- Image: Must include tag `:2.0`

---

### Resource Limits

```yaml
resources:
  limits:
    memory: "100Mi"
    cpu: "50m"
```

**Why limit resources:**
```
Prevents one pod from consuming all cluster resources
100Mi = 100 megabytes RAM
50m = 0.05 CPU cores (50 millicores)
```

---

### Volume Mounts

```yaml
volumeMounts:
- name: config
  mountPath: /usr/share/nginx/html/data
- name: images
  mountPath: /usr/share/nginx/html/uploads
```

**Purpose:** Where volumes appear inside container

**Paths:**
- `/usr/share/nginx/html/data` - Config storage
- `/usr/share/nginx/html/uploads` - Image uploads

---

### Volumes

```yaml
volumes:
- name: config
  emptyDir: {}
- name: images
  emptyDir: {}
```

**⚠️ CRITICAL:** Must be at same level as `containers`!

**Purpose:**
- Temporary storage for app data
- Persists during pod restarts
- Deleted when pod deleted

---

### Step 5: Apply Iron Gallery Deployment 🚀

```bash
kubectl apply -f iron-gallery.yaml
```

**Expected output:**
```
deployment.apps/iron-gallery-deployment-nautilus created
```

---

### Step 6: Create Iron DB Deployment 🗄️

**Create file:**
```bash
vi iron-db.yaml
```

**Paste this content:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: iron-db-deployment-nautilus
  namespace: iron-namespace-nautilus
  labels:
    db: mariadb
spec:
  replicas: 1
  selector:
    matchLabels:
      db: mariadb
  template:
    metadata:
      labels:
        db: mariadb
    spec:
      containers:
      - name: iron-db-container-nautilus
        image: kodekloud/irondb:2.0
        env:
        - name: MYSQL_DATABASE
          value: database_blog
        - name: MYSQL_ROOT_PASSWORD
          value: RootPass@123!
        - name: MYSQL_PASSWORD
          value: UserPass@456!
        - name: MYSQL_USER
          value: blog_admin
        volumeMounts:
        - name: db
          mountPath: /var/lib/mysql
      volumes:
      - name: db
        emptyDir: {}
```

**Save:** Press `Esc`, type `:wq`, press `Enter`

---

## 🔍 Understanding Iron DB Deployment

### Environment Variables

```yaml
env:
- name: MYSQL_DATABASE
  value: database_blog
- name: MYSQL_ROOT_PASSWORD
  value: RootPass@123!
- name: MYSQL_PASSWORD
  value: UserPass@456!
- name: MYSQL_USER
  value: blog_admin
```

**Purpose:** Configure MySQL/MariaDB

**Explanation:**
- `MYSQL_DATABASE` - Database name to create
- `MYSQL_ROOT_PASSWORD` - Root user password
- `MYSQL_USER` - Custom user (not root)
- `MYSQL_PASSWORD` - Custom user password

**Why complex passwords:**
```
Security best practice! 🔐
Use strong passwords in production
Example pattern: Mix letters, numbers, symbols
```

---

### Database Volume

```yaml
volumeMounts:
- name: db
  mountPath: /var/lib/mysql

volumes:
- name: db
  emptyDir: {}
```

**Why `/var/lib/mysql`:**
```
Standard MySQL/MariaDB data directory
Where database files are stored
Critical for data persistence
```

---

### Step 7: Apply Iron DB Deployment 💾

```bash
kubectl apply -f iron-db.yaml
```

**Expected output:**
```
deployment.apps/iron-db-deployment-nautilus created
```

---

### Step 8: Create Services (Networking) 🔌

**Create file:**
```bash
vi iron-services.yaml
```

**Paste this content:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: iron-db-service-nautilus
  namespace: iron-namespace-nautilus
spec:
  type: ClusterIP
  selector:
    db: mariadb
  ports:
  - protocol: TCP
    port: 3306
    targetPort: 3306
---
apiVersion: v1
kind: Service
metadata:
  name: iron-gallery-service-nautilus
  namespace: iron-namespace-nautilus
spec:
  type: NodePort
  selector:
    run: iron-gallery
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 32678
```

**Save:** Press `Esc`, type `:wq`, press `Enter`

---

## 🔍 Understanding Services

### Database Service (ClusterIP)

```yaml
metadata:
  name: iron-db-service-nautilus
spec:
  type: ClusterIP
  selector:
    db: mariadb
  ports:
  - port: 3306
    targetPort: 3306
```

**Purpose:** Internal access to database

**ClusterIP:**
```
Only accessible within cluster
Other pods can connect
NOT accessible from outside
Perfect for databases! 🔒
```

---

### Gallery Service (NodePort)

```yaml
metadata:
  name: iron-gallery-service-nautilus
spec:
  type: NodePort
  selector:
    run: iron-gallery
  ports:
  - port: 80
    targetPort: 80
    nodePort: 32678
```

**Purpose:** External access to web app

**NodePort:**
```
Accessible from outside cluster
Opens specific port on every node
Port 32678 must be exact!
Users can visit the app! 🌐
```

---

### Port Explanation

```
nodePort: 32678
   ↓
Node IP:32678
   ↓
Service port: 80
   ↓
Container targetPort: 80
   ↓
Application
```

---

### Step 9: Apply Services 🔗

```bash
kubectl apply -f iron-services.yaml
```

**Expected output:**
```
service/iron-db-service-nautilus created
service/iron-gallery-service-nautilus created
```

---

### Step 10: Verify All Resources 🔍

**Check everything in namespace:**
```bash
kubectl get all -n iron-namespace-nautilus
```

**Expected output:**
```
NAME                                                   READY   STATUS    RESTARTS   AGE
pod/iron-db-deployment-nautilus-xxx                    1/1     Running   0          2m
pod/iron-gallery-deployment-nautilus-xxx               1/1     Running   0          3m

NAME                                  TYPE        CLUSTER-IP      PORT(S)        AGE
service/iron-db-service-nautilus      ClusterIP   10.96.100.50    3306/TCP       1m
service/iron-gallery-service-nautilus NodePort    10.96.100.51    80:32678/TCP   1m

NAME                                              READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/iron-db-deployment-nautilus       1/1     1            1           2m
deployment.apps/iron-gallery-deployment-nautilus  1/1     1            1           3m
```

**Verify:**
- ✅ 2 Pods Running
- ✅ 2 Services created
- ✅ 2 Deployments ready

---

### Step 11: Check Pods Specifically 🔎

```bash
kubectl get pods -n iron-namespace-nautilus
```

**Expected:**
```
NAME                                                READY   STATUS    RESTARTS   AGE
iron-db-deployment-nautilus-xxx                     1/1     Running   0          3m
iron-gallery-deployment-nautilus-xxx                1/1     Running   0          3m
```

---

### Step 12: Check Services 🌐

```bash
kubectl get services -n iron-namespace-nautilus
```

**Or shorter:**
```bash
kubectl get svc -n iron-namespace-nautilus
```

**Expected:**
```
NAME                            TYPE        CLUSTER-IP     PORT(S)        AGE
iron-db-service-nautilus        ClusterIP   10.96.100.50   3306/TCP       2m
iron-gallery-service-nautilus   NodePort    10.96.100.51   80:32678/TCP   2m
```

---

### Step 13: Access Iron Gallery 🎉

**Get cluster node IP:**
```bash
kubectl get nodes -o wide
```

**Access in browser:**
```
http://<NODE_IP>:32678
```

**Expected:** Iron Gallery installation page! 🎊

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Create namespace
   ↓
3. Verify namespace created
   ↓
4. Create iron-gallery.yaml
   ↓
5. Apply gallery deployment
   ↓
6. Create iron-db.yaml
   ↓
7. Apply database deployment
   ↓
8. Create iron-services.yaml
   ↓
9. Apply services
   ↓
10. Verify all resources
   ↓
11. Check pods running
   ↓
12. Check services created
   ↓
13. Access via browser
   ↓
✅ Full-stack app deployed!
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] Namespace created: iron-namespace-nautilus
- [ ] Gallery deployment: iron-gallery-deployment-nautilus
- [ ] Gallery labels: run=iron-gallery
- [ ] Gallery image: kodekloud/irongallery:2.0
- [ ] Gallery resources: 100Mi memory, 50m CPU
- [ ] Gallery volumes: config, images
- [ ] DB deployment: iron-db-deployment-nautilus
- [ ] DB labels: db=mariadb
- [ ] DB image: kodekloud/irondb:2.0
- [ ] DB environment variables set
- [ ] DB volume: mounted at /var/lib/mysql
- [ ] DB service: ClusterIP on port 3306
- [ ] Gallery service: NodePort 32678
- [ ] Both pods: Running 1/1
- [ ] Application accessible

---

## 🔗 Related Commands

```bash
# Namespace operations
kubectl get namespaces                               # List namespaces
kubectl get ns                                       # Short form
kubectl create namespace name                        # Create namespace
kubectl delete namespace name                        # Delete namespace

# Resources in namespace
kubectl get all -n iron-namespace-nautilus          # All resources
kubectl get pods -n iron-namespace-nautilus         # Pods only
kubectl get svc -n iron-namespace-nautilus          # Services only
kubectl get deployments -n iron-namespace-nautilus  # Deployments only

# Describe resources
kubectl describe pod name -n namespace              # Pod details
kubectl describe svc name -n namespace              # Service details
kubectl logs pod-name -n namespace                  # Pod logs

# Delete resources
kubectl delete -f file.yaml                         # Delete from file
kubectl delete pod name -n namespace                # Delete pod
kubectl delete deployment name -n namespace         # Delete deployment
```

---

## 🛠️ Troubleshooting

### Issue: YAML indentation error

**Error:**
```
unknown field "spec.volumes"
```

**Cause:** `volumes` not at correct indentation level

**Fix:**
```yaml
# ✅ CORRECT
spec:
  containers:
  - name: container
  volumes:  # ← Same level as containers!
  - name: vol
```

---

### Issue: No resources found in default namespace

**Symptom:**
```bash
kubectl get pods
# No resources found in default namespace
```

**Cause:** Resources in different namespace!

**Fix:**
```bash
# Add -n flag
kubectl get pods -n iron-namespace-nautilus
```

---

### Issue: Image pull error

**Check:**
```bash
kubectl describe pod pod-name -n iron-namespace-nautilus
```

**Look for:** `ImagePullBackOff` or `ErrImagePull`

**Verify image name exactly:**
```yaml
# ✅ Correct
image: kodekloud/irongallery:2.0

# ❌ Wrong
image: kodekloud/irongallery  # Missing tag!
```

---

### Issue: Pod CrashLoopBackOff

**Check logs:**
```bash
kubectl logs pod-name -n iron-namespace-nautilus
```

**Common causes:**
- Missing environment variables
- Wrong volume paths
- Application errors

---

## 💡 Best Practices

### 1. Always Use Namespaces

```bash
# ✅ Good - organized
kubectl apply -f file.yaml -n iron-namespace-nautilus

# ⚠️ Works but messy
kubectl apply -f file.yaml  # Goes to default
```

---

### 2. Use Resource Limits

```yaml
# ✅ Good - prevents resource hogging
resources:
  limits:
    memory: "100Mi"
    cpu: "50m"
```

---

### 3. Use Complex Passwords

```yaml
# ✅ Good - secure
MYSQL_PASSWORD: RootPass@123!

# ❌ Bad - insecure
MYSQL_PASSWORD: password
```

---

### 4. Label Everything

```yaml
# ✅ Good - easy to find
labels:
  run: iron-gallery
  app: gallery
  tier: frontend
```

---

## 🎯 Key Takeaways

1. **Namespaces** organize resources 📦
2. **Deployments** manage pods 🚀
3. **Services** enable networking 🔌
4. **ClusterIP** for internal access 🔒
5. **NodePort** for external access 🌐
6. **EmptyDir** for temporary storage 📁
7. **Labels** must match selectors 🏷️
8. **YAML indentation** is critical! ⚠️
9. **Resource limits** prevent issues 🎯
10. **Full-stack apps** need multiple components 🏗️

---

**Day 63 Complete!** 🎉✨

**Remember:** Full-stack applications need careful coordination between frontend, backend, and networking components - Kubernetes makes managing all these pieces together much easier!