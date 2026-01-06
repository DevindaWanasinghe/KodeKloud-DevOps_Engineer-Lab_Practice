# Day 56: Deploy Nginx Web Server on Kubernetes Cluster 🚀

## Task Overview

Deploy a highly available and scalable static website using Nginx on a Kubernetes cluster with multiple replicas.

## Objectives

- Create a Kubernetes Deployment with 3 Nginx replicas
- Expose the deployment using a NodePort service
- Ensure high availability and scalability

## What You'll Learn

- Understanding Kubernetes Deployments
- Creating and managing replicas for high availability
- Exposing applications using NodePort services
- Working with YAML configuration files

## Prerequisites

- Access to jump_host server
- kubectl configured to work with Kubernetes cluster
- Basic understanding of YAML syntax

## 💡 Why Are We Doing This?

**The Deployment**: Think of Kubernetes as a "Manager" for your website. We're creating a blueprint that tells Kubernetes: "I want 3 copies of my Nginx web server running at all times." If one fails, the other two keep the website alive (High Availability).

**The Service (NodePort)**: By default, applications inside Kubernetes are hidden. A Service acts like a "Front Door" that opens port 30011 on physical servers so you can access the website from your browser.

## 📝 Step-by-Step Implementation

### Step 1: Login to Jump Host 

```bash
# Login credentials
User: thor
Password: mjolnir123
```

The kubectl tool is already configured on this server.

### Step 2: Create the Deployment File 📄

Create a YAML file to define the web server deployment:

```bash
vi deployment.yaml
```

**Instructions**:
- Press `i` to enter insert mode
- Paste the content below
- Press `Esc`
- Type `:wq` and press Enter to save

**deployment.yaml content**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx-container
        image: nginx:latest
        ports:
        - containerPort: 80
```

**What this does**:
- `replicas: 3` - Creates 3 identical Nginx pods
- `nginx:latest` - Uses the latest Nginx image
- `containerPort: 80` - Nginx listens on port 80

### Step 3: Create the Service File 🚪

Create a service to expose the deployment:

```bash
vi service.yaml
```

**service.yaml content**:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30011
```

**What this does**:
- `type: NodePort` - Exposes the service on each node's IP
- `nodePort: 30011` - Makes the service accessible on port 30011
- `selector: app: nginx` - Connects to pods with label "app: nginx"

### Step 4: Apply the Configurations 

Deploy the resources to Kubernetes:

```bash
# Create the deployment
kubectl apply -f deployment.yaml

# Create the service
kubectl apply -f service.yaml
```

### Step 5: Verify the Deployment 

Check if everything is running correctly:

```bash
# Check pods (should see 3 nginx pods)
kubectl get pods

# Check deployment
kubectl get deployment nginx-deployment

# Check service
kubectl get svc nginx-service

# Detailed pod information
kubectl get pods -o wide
```

**Expected output for pods**:
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          1m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          1m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          1m
```

**Expected output for service**:
```
NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-service   NodePort   10.xx.xx.xx     <none>        80:30011/TCP   1m
```

## ⚠️ Common YAML Errors and Fixes

### Error 1: Missing Colon
```yaml
# ❌ Wrong
- name nginx-container

# ✅ Correct
- name: nginx-container
```

### Error 2: Wrong API Version
```yaml
# ❌ Wrong
apiVersion: app/v1

# ✅ Correct
apiVersion: apps/v1
```

### Error 3: Typo in apiVersion
```yaml
# ❌ Wrong (Letter L instead of colon)
apiVersionL v1

# ✅ Correct
apiVersion: v1
```

### Error 4: Incorrect Indentation
YAML is space-sensitive. Each level should be indented by 2 spaces.

```yaml
# ❌ Wrong indentation
spec:
replicas: 3

# ✅ Correct indentation
spec:
  replicas: 3
```

## 🧪 Testing the Deployment

Test if Nginx is responding:

```bash
# Get the node IP
kubectl get nodes -o wide

# Test the service (replace NODE_IP with actual IP)
curl http://NODE_IP:30011

# Or test from inside the cluster
kubectl run test-pod --image=busybox --rm -it --restart=Never -- wget -O- nginx-service:80
```

## Useful Troubleshooting Commands

```bash
# Check pod logs
kubectl logs <pod-name>

# Describe pod for detailed info
kubectl describe pod <pod-name>

# Describe service
kubectl describe svc nginx-service

# Check deployment status
kubectl rollout status deployment/nginx-deployment
```

## Architecture Diagram

```
Internet/Browser
       ↓
  Port 30011
       ↓
 nginx-service (NodePort)
       ↓
   [Load Balancer]
       ↓
   ↙    ↓    ↘
Pod1  Pod2  Pod3
(Nginx) (Nginx) (Nginx)
```

## 🎓 Key Concepts Learned

1. **Deployment** - Manages a set of identical pods and ensures the desired number of replicas
2. **Replica** - Multiple copies of pods for high availability
3. **Service** - Provides stable networking and load balancing
4. **NodePort** - Exposes service on a static port on each node
5. **YAML Syntax** - Proper formatting with colons and indentation

## ✅ Validation Checklist

- [ ] deployment.yaml created with correct syntax
- [ ] service.yaml created with correct syntax
- [ ] Deployment applied successfully
- [ ] Service applied successfully
- [ ] 3 nginx pods are running
- [ ] Service is accessible on port 30011
- [ ] All pods show status "Running"

## 🎉 Success Criteria

- 3 Nginx pods running simultaneously
- Service accessible via NodePort 30011
- High availability achieved (if one pod fails, others continue serving)

## 📌 Important Notes

- YAML files are indentation-sensitive (use 2 spaces per level)
- Always include the colon (`:`) after keys in YAML
- The `kubectl` tool on jump_host is pre-configured
- NodePort range in Kubernetes is typically 30000-32767

## 🔗 Additional Resources

- [Kubernetes Deployments Documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services Documentation](https://kubernetes.io/docs/concepts/services-networking/service/)
- [YAML Syntax Guide](https://yaml.org/spec/1.2/spec.html)

---

**Day 56 Complete! You've successfully deployed a highly available Nginx web server on Kubernetes! 🎊**