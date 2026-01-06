# Day 64: Fix Python App Deployed on Kubernetes Cluster 🐍

## Task Overview
Troubleshoot and fix a misconfigured Python Flask application deployment on Kubernetes.

**Given:**
- Deployment name: `python-deployment-xfusion`
- Image: `poroko/flask-demo-app`
- Service: Already deployed
- Issue: Application not accessible
- **Requirements:** nodePort `32345`, targetPort Flask default port

---

## What Are We Doing and Why?

### The Problem 

```
Deployment exists ✅
Service exists ✅
BUT... Application NOT working! ❌

Why? Misconfiguration! 🔧
```

**Common issues in Kubernetes:**
```
1. Wrong image name 🖼️
2. Wrong ports 🔌
3. Wrong selectors 🏷️
4. Missing resources 📦
```

---

### Why This Task Matters 

**Real-world scenario:**
```
In production, things break! 💥

As DevOps engineer, you must:
✅ Diagnose issues
✅ Read logs and events
✅ Fix configurations
✅ Verify solutions

Think: Doctor diagnosing patient 👨‍⚕️
```

---

## Understanding Flask Apps

**Flask = Python web framework** 

```
Default behavior:
- Runs on port 5000
- Lightweight web server
- Popular for APIs and web apps

Like a mini web server! 
```

---

## Port Mapping in Kubernetes

```
User's Browser
    ↓
NodePort: 32345 (Street Address 🏠)
    ↓
Service Port: 80 (Front Desk 🛎️)
    ↓
TargetPort: 5000 (Room Number 🚪)
    ↓
Container Port: 5000 (Flask App 🐍)
```

**All ports must match!** ⚡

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

### Step 2: Check Current Pod Status 

```bash
kubectl get pods
```

**Possible outputs:**

#### Scenario A: ErrImagePull
```
NAME                                         READY   STATUS         RESTARTS   AGE
python-deployment-xfusion-5dcd4fff84-qjjv6   0/1     ErrImagePull   0          5m55s
```

**Means:** Wrong image name! 🖼️

---

#### Scenario B: CrashLoopBackOff
```
NAME                                         READY   STATUS              RESTARTS   AGE
python-deployment-xfusion-xxx                0/1     CrashLoopBackOff    3          5m
```

**Means:** Container starts then crashes! 💥

---

#### Scenario C: Running but Not Accessible
```
NAME                                         READY   STATUS    RESTARTS   AGE
python-deployment-xfusion-74f98d699b-v7x2g   1/1     Running   0          4m13s
```

**Means:** App running, but port misconfiguration! 🔌

---

### Step 3: Fix the Deployment Image 

**If ErrImagePull, edit deployment:**
```bash
kubectl edit deployment python-deployment-xfusion
```

**Find this line:**
```yaml
image: poroko/flask-app-demo  # ❌ Wrong!
```

**Change to:**
```yaml
image: poroko/flask-demo-app  # ✅ Correct!
```

**Notice the difference:**
```
Wrong: flask-app-demo
Right: flask-demo-app

Order matters! 🎯
```

---

### Understanding Image Names

```
Format: registry/repository:tag

poroko/flask-demo-app
│      │               │
│      │               └─ Image name
│      └─ Repository/Organization
└─ Registry (Docker Hub)

Common mistakes:
❌ flask-app-demo
❌ flask-demo-apps
❌ flaskdemoapp
✅ flask-demo-app
```

---

### Step 4: Verify Deployment Fixed 

```bash
kubectl get pods
```

**Wait for new pod:**
```
NAME                                         READY   STATUS    RESTARTS   AGE
python-deployment-xfusion-74f98d699b-v7x2g   1/1     Running   0          30s
```

**What happened:**
```
1. You edited deployment
   ↓
2. Kubernetes deleted old pod
   ↓
3. Created new pod (new name!)
   ↓
4. Pulled correct image
   ↓
5. Started successfully ✅
```

---

### Step 5: Find the Service Name 

```bash
kubectl get services
```

**Or shorter:**
```bash
kubectl get svc
```

**Expected output:**
```
NAME                      TYPE        CLUSTER-IP      PORT(S)          AGE
kubernetes                ClusterIP   10.96.0.1       443/TCP          10d
python-service-xfusion    NodePort    10.96.105.113   8080:32345/TCP   10m
```

**Note the service name:** `python-service-xfusion` ⚡

---

### Understanding Service Names

```
Deployment name: python-deployment-xfusion
Service name:    python-service-xfusion

They're different! 📝
Common pattern: replace "deployment" with "service"
```

---

### Step 6: Check Current Service Configuration 

```bash
kubectl describe service python-service-xfusion
```

**Look for:**
```
Type:                     NodePort
Port:                     <unset>  8080/TCP
TargetPort:               8080/TCP    ← ❌ Wrong!
NodePort:                 <unset>  32345/TCP
Selector:                 app=python_app
```

---

### The Problem Identified! 

```
Current Configuration:
Service Port: 8080
TargetPort: 8080  ← Wrong!
NodePort: 32345  ← Correct!

Container Reality:
Flask App runs on: 5000  ← Actual port!

Result: Traffic goes to port 8080
        But Flask listening on 5000
        Connection fails! ❌
```

---

### Hotel Analogy 🏨

```
Imagine a hotel:

NodePort (32345):
- Street Address 🏠
- People use this to find building
- ✅ Correct in current config

Service Port (8080):
- Front Desk 🛎️
- Where requests arrive
- Doesn't matter much

TargetPort (8080):
- Room Number 🚪
- Where service sends visitors
- ❌ WRONG! Flask is in room 5000!

Flask App (5000):
- Actual room where app lives
- Waiting for visitors
- No one can find it! 😢
```

---

### Step 7: Edit the Service 🔧

```bash
kubectl edit svc python-service-xfusion
```

**Find the ports section:**
```yaml
spec:
  ports:
  - nodePort: 32345
    port: 8080
    protocol: TCP
    targetPort: 8080  # ← Change this!
```

---

**Change to:**
```yaml
spec:
  ports:
  - nodePort: 32345
    port: 80           # ← Changed to standard HTTP
    protocol: TCP
    targetPort: 5000   # ← Fixed to Flask default!
  selector:
    app: python_app    # ← Verify this matches deployment
  type: NodePort       # ← Verify NodePort type
```

---

### Understanding the Changes 📝

#### Port: 80

```yaml
port: 80
```

**What it means:**
- Service listens on port 80
- Standard HTTP port
- Makes URLs cleaner
- Not critical for functionality

---

#### TargetPort: 5000 (Critical!)

```yaml
targetPort: 5000
```

**What it means:**
- **Where traffic is forwarded to**
- Must match container port!
- Flask default is 5000
- **This fixes the connection!** ⚡

---

#### NodePort: 32345

```yaml
nodePort: 32345
```

**What it means:**
- External access port
- Already correct!
- Users access via: `http://node-ip:32345`

---

### Complete Service Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: python-service-xfusion
  namespace: default
spec:
  type: NodePort
  selector:
    app: python_app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 5000
    nodePort: 32345
```

---

### Step 8: Verify Service Fixed ✅

```bash
kubectl get svc python-service-xfusion
```

**Expected output:**
```
NAME                     TYPE       CLUSTER-IP      PORT(S)        AGE
python-service-xfusion   NodePort   10.96.105.113   80:32345/TCP   15m
```

**Verify:**
- ✅ TYPE: `NodePort`
- ✅ PORT(S): `80:32345/TCP`

---

### Step 9: Describe Service for Details 🔍

```bash
kubectl describe svc python-service-xfusion
```

**Check these fields:**
```
Type:                     NodePort
Port:                     <unset>  80/TCP
TargetPort:               5000/TCP     ← ✅ Fixed!
NodePort:                 <unset>  32345/TCP
Selector:                 app=python_app
Endpoints:                10.244.0.5:5000  ← Pod IP:Port
```

**Endpoints shows:** Service found the pod! ✅

---

### Step 10: Verify Pod Labels Match 🏷️

```bash
kubectl get pods --show-labels
```

**Expected:**
```
NAME                                         READY   STATUS    LABELS
python-deployment-xfusion-74f98d699b-v7x2g   1/1     Running   app=python_app
```

**Service selector:** `app: python_app`  
**Pod label:** `app=python_app`  
**Match:** ✅

---

### Step 11: Test Application Access 🌐

**Get node IP:**
```bash
kubectl get nodes -o wide
```

**Test with curl:**
```bash
curl http://<NODE_IP>:32345
```

**Or test from within cluster:**
```bash
kubectl run test-pod --rm -it --image=busybox -- wget -O- http://python-service-xfusion:80
```

**Expected:** Flask app response! 🎉

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Check pod status
   ↓
3. Identify issue (ErrImagePull)
   ↓
4. Edit deployment
   ↓
5. Fix image name
   ↓
6. Wait for new pod
   ↓
7. Find service name
   ↓
8. Check service config
   ↓
9. Identify port mismatch
   ↓
10. Edit service
   ↓
11. Fix targetPort to 5000
   ↓
12. Verify service updated
   ↓
13. Check endpoints
   ↓
14. Test application
   ↓
✅ Application accessible!
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] Pod status: Running 1/1
- [ ] Image: poroko/flask-demo-app
- [ ] Container port: 5000
- [ ] Service name: python-service-xfusion
- [ ] Service type: NodePort
- [ ] Service port: 80
- [ ] TargetPort: 5000
- [ ] NodePort: 32345
- [ ] Selector matches pod labels
- [ ] Endpoints populated
- [ ] Application accessible

---

## 🔗 Related Commands

```bash
# Pod operations
kubectl get pods                            # List pods
kubectl get pods --show-labels              # With labels
kubectl describe pod pod-name               # Detailed info
kubectl logs pod-name                       # View logs

# Deployment operations
kubectl get deployments                     # List deployments
kubectl edit deployment name                # Edit deployment
kubectl describe deployment name            # Details

# Service operations
kubectl get services                        # List services
kubectl get svc                            # Short form
kubectl edit svc name                      # Edit service
kubectl describe svc name                  # Details

# Debugging
kubectl get all                            # All resources
kubectl get events                         # Recent events
kubectl port-forward svc/name 8080:80     # Test locally
```

---

## 🛠️ Troubleshooting

### Issue: ErrImagePull

**Symptom:**
```
STATUS: ErrImagePull or ImagePullBackOff
```

**Cause:** Wrong image name

**Fix:**
```bash
kubectl edit deployment python-deployment-xfusion
# Change to: poroko/flask-demo-app
```

---

### Issue: Service Not Found

**Error:**
```
Error from server (NotFound): services "python-deployment-xfusion" not found
```

**Cause:** Wrong service name

**Fix:**
```bash
# Find correct name
kubectl get svc

# Use actual name
kubectl edit svc python-service-xfusion
```

---

### Issue: Pod Logs Not Found

**Error:**
```
pods "python-deployment-xfusion-xxx" not found
```

**Cause:** Old pod deleted after deployment edit

**Fix:**
```bash
# Get new pod name
kubectl get pods

# Use new name
kubectl logs new-pod-name
```

---

### Issue: Connection Refused

**Symptom:** curl fails or timeout

**Check:**
```bash
# Verify targetPort
kubectl describe svc python-service-xfusion

# Should show:
TargetPort: 5000/TCP  ← Must be Flask port!
```

---

### Issue: No Endpoints

**Check service:**
```bash
kubectl describe svc python-service-xfusion
```

**If Endpoints: <none>:**
```
Cause: Selector doesn't match pod labels

Fix:
1. Check service selector
2. Check pod labels
3. Ensure they match!
```

---

## 💡 Best Practices

### 1. Always Check Image Names

```yaml
# ✅ Good - exact name
image: poroko/flask-demo-app

# ❌ Bad - typo
image: poroko/flask-app-demo
```

---

### 2. Use Standard Ports When Possible

```yaml
# ✅ Good - standard HTTP
port: 80

# ⚠️ Works but non-standard
port: 8080
```

---

### 3. TargetPort Must Match Container

```yaml
# In Deployment
containers:
- containerPort: 5000  # Flask default

# In Service
ports:
- targetPort: 5000  # ✅ Must match!
```

---

### 4. Verify Selectors Match Labels

```yaml
# Service selector
selector:
  app: python_app

# Pod labels
metadata:
  labels:
    app: python_app  # ✅ Must match!
```

---

## 🎯 Common Flask Ports

| Port | Use Case |
|------|----------|
| **5000** | Flask default (development) ✅ |
| 8000 | Alternative |
| 8080 | Alternative |
| 80 | Production (with reverse proxy) |

**For this task:** Use **5000** (Flask default)

---

## 🎯 Key Takeaways

1. **ErrImagePull** = wrong image name 🖼️
2. **TargetPort** must match container port 🔌
3. **Selectors** must match pod labels 🏷️
4. **Flask default** port is 5000 🐍
5. **NodePort** for external access 🌐
6. **Service names** ≠ deployment names 📝
7. **Always verify** endpoints populated ✅
8. **Pod names change** when deployment updates 🔄
9. **Troubleshooting** = systematic checking 🔍
10. **Port mismatches** common issue! ⚡

---

**Day 64 Complete!** 🎉✨

**Remember:** In Kubernetes troubleshooting, systematically check image names, port configurations, and label selectors - most issues come from mismatched configurations!