# Day 58: Deploy Grafana on Kubernetes Cluster 

## Task Overview

Deploy Grafana, a powerful visualization and analytics platform, on a Kubernetes cluster using a deployment and expose it via a NodePort service.

## Objectives

- Create a deployment named `grafana-deployment-devops`
- Deploy Grafana using the official Grafana image
- Expose the application using a NodePort service on port 32000
- Access the Grafana login page

##  What You'll Learn

- Deploying monitoring tools on Kubernetes
- Creating deployments with custom names
- Exposing applications using NodePort services
- Accessing web applications running in Kubernetes

## What is Grafana?

**Grafana** is like a "Mission Control Center" 🚀 or "Dashboard" for your applications and infrastructure.

**Think of it this way**: Applications and servers produce tons of raw data every second (CPU usage, memory, network traffic, errors). This data looks like a confusing mess of numbers. Grafana turns those messy numbers into beautiful, easy-to-read charts and graphs.

**What Grafana Does**:
- **Connects to Data Sources** - Plugs into databases like Prometheus, MySQL, or Elasticsearch
- **Visualizes Data** - Turns raw data into line graphs, heatmaps, pie charts, and maps
- **Alerts You** - Sends notifications when metrics cross thresholds
- **Unifies Everything** - Shows data from multiple sources on one screen

**Why Use Grafana in Kubernetes?**
- Monitor pod health and see if containers are crashing
- Track traffic and requests hitting your cluster in real-time
- Identify which applications use too much resources (CPU, RAM)
- Spot problems before they cause outages

## Prerequisites

- Access to jump_host server (User: thor, Password: mjolnir123)
- kubectl configured to work with Kubernetes cluster
- Basic understanding of YAML syntax

## Why Are We Doing This?

**The Deployment**: Acts like an "instruction manual" for Kubernetes. It tells the cluster: "I want you to run the Grafana application using this image, and keep it running." If the application crashes, the Deployment automatically restarts it.

**The Service (NodePort)**: By default, apps inside Kubernetes are hidden. A Service acts like a doorway. NodePort specifically opens port 32000 on the server's IP address so you can access Grafana from your browser.

## 📝 Step-by-Step Implementation

### Step 1: Login to Jump Host 

```bash
# Login credentials
User: thor
Password: mjolnir123
```

### Step 2: Create the Deployment File 📄

Create a YAML file for the Grafana deployment:

```bash
vi grafana-deployment.yaml
```

**Instructions**:
- Press `i` to enter insert mode
- Paste the content below
- Press `Esc`
- Type `:wq` and press Enter to save

**grafana-deployment.yaml content**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-deployment-devops
  labels:
    app: grafana
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
      - name: grafana-container
        image: grafana/grafana:latest
        ports:
        - containerPort: 3000
```

**Breaking down the configuration**:

```yaml
metadata:
  name: grafana-deployment-devops  # Deployment name (as required)
  labels:
    app: grafana                   # Label to identify Grafana resources

spec:
  replicas: 1                      # Run 1 instance of Grafana
  selector:
    matchLabels:
      app: grafana                 # Find pods with this label
  
  template:                        # Pod template
    metadata:
      labels:
        app: grafana               # Label for the pods
    spec:
      containers:
      - name: grafana-container    # Container name
        image: grafana/grafana:latest  # Official Grafana image
        ports:
        - containerPort: 3000      # Grafana listens on port 3000
```

**Note**: Grafana naturally runs on port 3000 inside its container.

### Step 3: Create the Service File 🔌

Create a service to expose Grafana:

```bash
vi grafana-service.yaml
```

**grafana-service.yaml content**:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: grafana-service
spec:
  type: NodePort
  selector:
    app: grafana
  ports:
    - port: 80
      targetPort: 3000
      nodePort: 32000
```

**Breaking down the service**:

```yaml
spec:
  type: NodePort              # Expose on a static port on each node
  selector:
    app: grafana              # Route traffic to pods with this label
  ports:
    - port: 80                # Service port
      targetPort: 3000        # Container port (Grafana's port)
      nodePort: 32000         # External port (as required)
```

**Port Mapping**: External port 32000 → Service port 80 → Container port 3000

### Step 4: Apply the Configurations 

Deploy the resources to Kubernetes:

```bash
# Create the deployment
kubectl apply -f grafana-deployment.yaml

# Create the service
kubectl apply -f grafana-service.yaml
```

**Expected output**:
```
deployment.apps/grafana-deployment-devops created
service/grafana-service created
```

### Step 5: Verify the Deployment 

Check if everything is running correctly:

```bash
# Check all resources
kubectl get all

# Check deployment status
kubectl get deployment grafana-deployment-devops

# Check pods (wait for STATUS: Running)
kubectl get pods

# Check service
kubectl get svc grafana-service
```

**Expected output for service**:
```
NAME              TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
grafana-service   NodePort   10.xx.xx.xx     <none>        80:32000/TCP   1m
```

### Step 6: Access the Grafana Login Page 

Once the pod shows `Running` status, access Grafana:

```bash
# Get the node IP address
kubectl get nodes -o wide

# Or check the cluster info
kubectl cluster-info
```

**Access in Browser**:
```
http://<NODE-IP>:32000
```

**Default Grafana Credentials** (if needed):
- Username: `admin`
- Password: `admin`

## ⚠️ Common Errors and Solutions

### Error 1: File Does Not Exist ❌

**Error Message**:
```
error: the path "grafana-deployment.yaml" does not exist
```

**Cause**: The file wasn't created or saved properly.

**Solution 1 - Verify file exists**:
```bash
# List files in current directory
ls

# Search for grafana files
ls | grep grafana
```

**Solution 2 - Create file using cat command** (easier method):
```bash
cat <<EOF > grafana-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana-deployment-devops
  labels:
    app: grafana
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
      - name: grafana-container
        image: grafana/grafana:latest
        ports:
        - containerPort: 3000
EOF
```

**Solution 3 - Check if you saved the file in vi**:
- After pasting content, press `Esc`
- Type `:wq` (write and quit)
- Press `Enter`

### Error 2: Filename Typo ❌

**Problem**: File named `grafna-deployment.yaml` (missing 'a')

**Check with ls**:
```bash
ls
# Output might show: grafna-deployment.yaml  # Wrong spelling!
```

**Solution - Rename the file**:
```bash
# Rename to correct spelling
mv grafna-deployment.yaml grafana-deployment.yaml

# Now apply it
kubectl apply -f grafana-deployment.yaml
```

### Error 3: Pod is in ImagePullBackOff

**Cause**: Cannot pull the Grafana image

**Solution**:
```bash
# Check pod details
kubectl describe pod <pod-name>

# Use a specific version if latest fails
# Edit deployment and change image to: grafana/grafana:9.5.0
kubectl edit deployment grafana-deployment-devops
```

### Error 4: Cannot Access Grafana in Browser

**Cause**: Firewall or incorrect node IP

**Solution**:
```bash
# Verify pod is running
kubectl get pods

# Check if service is exposed correctly
kubectl get svc grafana-service

# Test from inside the cluster
kubectl run test-pod --image=busybox --rm -it --restart=Never -- wget -O- http://grafana-service:80
```

## 🧪 Testing and Validation

### Verify Deployment Health

```bash
# Check deployment status
kubectl get deployment grafana-deployment-devops

# Expected output
NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
grafana-deployment-devops   1/1     1            1           2m
```

### Check Pod Logs

```bash
# Get pod name
kubectl get pods

# View logs
kubectl logs <grafana-pod-name>

# Follow logs in real-time
kubectl logs -f <grafana-pod-name>
```

### Test Service Connectivity

```bash
# Describe service to see endpoints
kubectl describe svc grafana-service

# Check if pod is behind the service
kubectl get endpoints grafana-service
```

### Port Forward (Alternative Access Method)

If NodePort doesn't work, use port forwarding:

```bash
# Forward local port 3000 to pod port 3000
kubectl port-forward deployment/grafana-deployment-devops 3000:3000

# Access at: http://localhost:3000
```

## 🔍 Understanding the Architecture

```
Browser (You)
      ↓
http://NODE-IP:32000
      ↓
Kubernetes Node (Port 32000)
      ↓
grafana-service (NodePort)
      ↓
Service Port 80 → Container Port 3000
      ↓
grafana-deployment-devops
      ↓
grafana-container (Pod)
      ↓
Grafana Application (Running on port 3000)
```

## 🎓 Key Concepts Learned

1. **Grafana** - Visualization and analytics platform for monitoring
2. **Deployment** - Manages pod lifecycle and ensures desired state
3. **NodePort Service** - Exposes application on a static port across all nodes
4. **Port Mapping** - External port → Service port → Container port
5. **Image Pulling** - Kubernetes pulls container images from registries
6. **Labels and Selectors** - Connect services to pods

## 🧹 Cleanup Commands

After completing the task:

```bash
# Delete the service
kubectl delete svc grafana-service

# Delete the deployment
kubectl delete deployment grafana-deployment-devops

# Verify deletion
kubectl get all
```

## 🔧 Useful Troubleshooting Commands

```bash
# Get all resources in default namespace
kubectl get all

# Describe deployment for details
kubectl describe deployment grafana-deployment-devops

# Check events for errors
kubectl get events --sort-by=.metadata.creationTimestamp

# Check pod status and restart count
kubectl get pods -o wide

# Execute commands inside the pod
kubectl exec -it <pod-name> -- /bin/bash
```

## 📊 File Creation Best Practices

**Method 1 - Using vi editor**:
```bash
vi filename.yaml
# Press 'i', paste content, press 'Esc', type ':wq', press Enter
```

**Method 2 - Using cat command** (recommended for beginners):
```bash
cat <<EOF > filename.yaml
# Paste your content here
EOF
```

**Method 3 - Using echo**:
```bash
echo "content here" > filename.yaml
```

**Always verify file creation**:
```bash
ls -la
cat filename.yaml
```

## ✅ Validation Checklist

- [ ] grafana-deployment.yaml created (check spelling!)
- [ ] grafana-service.yaml created
- [ ] Deployment name is `grafana-deployment-devops`
- [ ] Service type is `NodePort`
- [ ] NodePort is set to `32000`
- [ ] Deployment applied successfully
- [ ] Service applied successfully
- [ ] Pod status shows "Running"
- [ ] Service shows port mapping `80:32000/TCP`
- [ ] Can access Grafana login page at `http://<NODE-IP>:32000`

## 🎉 Success Criteria

- Deployment `grafana-deployment-devops` created and running
- Service `grafana-service` exposing port 32000
- Grafana login page accessible via browser
- Pod running without errors

## 📌 Important Notes

- Always verify file names with `ls` before running kubectl commands
- Grafana's default port inside container is 3000
- NodePort range in Kubernetes is 30000-32767
- Default Grafana credentials: admin/admin (not required for this task)
- File names are case-sensitive in Linux
- Missing even one letter in filename will cause "file not found" error

## 🔗 Additional Resources

- [Grafana Official Documentation](https://grafana.com/docs/)
- [Grafana Docker Image](https://hub.docker.com/r/grafana/grafana)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)

---

**Day 58 Complete! You've successfully deployed Grafana on Kubernetes! 🎊**