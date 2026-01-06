# Day 57: Print Environment Variables 📝

## Task Overview

Create a Kubernetes pod that uses environment variables to print a customized greeting message. This demonstrates how to pass configuration data to containers.

## Objectives

- Create a pod with environment variables
- Use the bash image to execute commands
- Print environment variables using a shell command
- Understand pod restart policies

## What You'll Learn

- Working with environment variables in Kubernetes
- Using the `env` field in pod specifications
- Executing commands inside containers
- Managing pod lifecycle with restart policies
- Viewing pod logs

## Why Are We Doing This?

**Environment Variables (EnvVars)** are like "sticky notes" 📝 inside a container that applications can read to know how to behave.

**Real-world benefits**:
- **Flexibility** - Change settings without rebuilding the application
- **Security** - Keep sensitive data (passwords, API keys) out of source code
- **Automation** - Configure applications dynamically based on environment

**Why `restartPolicy: Never`?** - This pod performs one quick task (printing text) and then stops. We don't want Kubernetes to keep restarting it forever, which would cause a crash loop.

## 🔧 Prerequisites

- Access to jump_host server (User: thor, Password: mjolnir123)
- kubectl configured to work with Kubernetes cluster
- Basic understanding of YAML syntax

## 📝 Step-by-Step Implementation

### Step 1: Login to Jump Host 

```bash
# Login credentials
User: thor
Password: mjolnir123
```

### Step 2: Create the Pod Configuration File 

Create a YAML file to define the pod:

```bash
vi pod.yaml
```

**Instructions**:
- Press `i` to enter insert mode
- Paste the content below
- Press `Esc`
- Type `:wq` and press Enter to save

### Step 3: Write the Pod Definition 

**pod.yaml content**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: print-envars-greeting
spec:
  containers:
  - name: print-env-container
    image: bash
    env:
    - name: GREETING
      value: "Welcome to"
    - name: COMPANY
      value: "Stratos"
    - name: GROUP
      value: "Industries"
    command: ["/bin/sh", "-c", 'echo "$(GREETING) $(COMPANY) $(GROUP)"']
  restartPolicy: Never
```

**Breaking down the configuration**:

```yaml
metadata:
  name: print-envars-greeting  # Pod name
spec:
  containers:                   # Container specifications
  - name: print-env-container   # Container name
    image: bash                 # Using bash image
    
    env:                        # Environment variables section
    - name: GREETING            # Variable 1
      value: "Welcome to"
    - name: COMPANY             # Variable 2
      value: "Stratos"
    - name: GROUP               # Variable 3
      value: "Industries"
    
    command:                    # Command to execute
      ["/bin/sh", "-c", 'echo "$(GREETING) $(COMPANY) $(GROUP)"']
    
  restartPolicy: Never          # Don't restart after completion
```

**What each part does**:
- `env` - Defines environment variables inside the container
- `command` - Runs a shell command that echoes the variables
- `$(GREETING)` - References the environment variable value
- `restartPolicy: Never` - Pod stops after completing its task

### Step 4: Apply the Configuration 🚀

Create the pod in Kubernetes:

```bash
kubectl apply -f pod.yaml
```

**Expected output**:
```
pod/print-envars-greeting created
```

### Step 5: Verify the Pod Status 

Check if the pod was created successfully:

```bash
# View pod status
kubectl get pods

# Check detailed pod information
kubectl describe pod print-envars-greeting
```

**Expected status**: The pod should show `Completed` status (not `Running`) because it finished its task.

### Step 6: View the Output 👀

Check the logs to see the greeting message:

```bash
kubectl logs -f print-envars-greeting
```

**Expected output**:
```
Welcome to Stratos Industries
```

## ⚠️ Common YAML Errors and Fixes

### Error 1: restartPolicy Indentation ❌

**The Error**:
```
Error from server (BadRequest): error when creating "pod.yaml": 
Pod in version "v1" cannot be handled as a Pod: 
strict decoding error: unknown field "restartPolicy"
```

**The Problem**: `restartPolicy` is not indented correctly.

```yaml
# ❌ WRONG - restartPolicy at root level
apiVersion: v1
kind: Pod
metadata:
  name: print-envars-greeting
spec:
  containers:
  - name: print-env-container
    image: bash
restartPolicy: Never  # Too far left!

# ✅ CORRECT - restartPolicy inside spec section
apiVersion: v1
kind: Pod
metadata:
  name: print-envars-greeting
spec:
  containers:
  - name: print-env-container
    image: bash
  restartPolicy: Never  # Aligned with 'containers' (2 spaces indent)
```

**The Rule**: `restartPolicy` must be indented at the same level as `containers` (inside the `spec` section).

### Error 2: Environment Variable Names

```yaml
# ❌ WRONG - lowercase variable names
env:
- name: greeting
  value: "Welcome to"

# ✅ CORRECT - UPPERCASE as specified
env:
- name: GREETING
  value: "Welcome to"
```

### Error 3: Command Syntax

```yaml
# ❌ WRONG - missing quotes or brackets
command: /bin/sh -c echo $(GREETING)

# ✅ CORRECT - exact format required
command: ["/bin/sh", "-c", 'echo "$(GREETING) $(COMPANY) $(GROUP)"']
```

## 🧪 Testing and Validation

### Check Pod Completion

```bash
# View pod status
kubectl get pods print-envars-greeting

# Expected output
NAME                     READY   STATUS      RESTARTS   AGE
print-envars-greeting    0/1     Completed   0          30s
```

### View Detailed Pod Information

```bash
# Get detailed information
kubectl describe pod print-envars-greeting

# Check events section for any issues
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Re-run the Logs Command

```bash
# View logs without following
kubectl logs print-envars-greeting

# View logs with timestamps
kubectl logs print-envars-greeting --timestamps=true
```

## 🔍 Understanding the Flow

```
1. Kubernetes creates pod
         ↓
2. Pod starts bash container
         ↓
3. Environment variables are set:
   - GREETING = "Welcome to"
   - COMPANY = "Stratos"
   - GROUP = "Industries"
         ↓
4. Command executes:
   echo "$(GREETING) $(COMPANY) $(GROUP)"
         ↓
5. Output: "Welcome to Stratos Industries"
         ↓
6. Pod completes (Status: Completed)
         ↓
7. Pod does NOT restart (restartPolicy: Never)
```

## 🎓 Key Concepts Learned

1. **Environment Variables** - Pass configuration data to containers
2. **Pod Commands** - Execute specific commands when container starts
3. **Variable Substitution** - Use `$(VAR_NAME)` to reference environment variables
4. **Restart Policies** - Control pod behavior after completion:
   - `Always` - Always restart (default)
   - `OnFailure` - Restart only if it fails
   - `Never` - Don't restart at all

## 🧹 Cleanup Commands

After completing the task, clean up resources:

```bash
# Delete the pod
kubectl delete pod print-envars-greeting

# Verify deletion
kubectl get pods
```

## 🔧 Troubleshooting Guide

### Pod is in CrashLoopBackOff

**Problem**: Pod keeps restarting
**Solution**: Check if `restartPolicy: Never` is set correctly

```bash
kubectl describe pod print-envars-greeting
```

### Pod shows Error status

**Problem**: Command failed to execute
**Solution**: Check the exact command syntax

```bash
# View logs to see error message
kubectl logs print-envars-greeting
```

### Can't see any output

**Problem**: Pod hasn't completed yet
**Solution**: Wait a few seconds and try again

```bash
# Check pod status first
kubectl get pods

# Then view logs
kubectl logs print-envars-greeting
```

## 📊 YAML Indentation Guide

```yaml
apiVersion: v1              # Root level (no spaces)
kind: Pod                   # Root level (no spaces)
metadata:                   # Root level (no spaces)
  name: pod-name            # 2 spaces (inside metadata)
spec:                       # Root level (no spaces)
  containers:               # 2 spaces (inside spec)
  - name: container-name    # 2 spaces + dash (list item)
    image: bash             # 4 spaces (inside container)
    env:                    # 4 spaces (inside container)
    - name: VAR_NAME        # 4 spaces + dash (list item)
      value: "value"        # 6 spaces (inside env item)
  restartPolicy: Never      # 2 spaces (inside spec, same level as containers)
```

## ✅ Validation Checklist

- [ ] pod.yaml file created with correct syntax
- [ ] All environment variables defined (GREETING, COMPANY, GROUP)
- [ ] Command syntax is exact as specified
- [ ] restartPolicy is set to Never
- [ ] restartPolicy is properly indented (inside spec)
- [ ] Pod created successfully
- [ ] Pod status shows "Completed"
- [ ] Logs display: "Welcome to Stratos Industries"

## 🎉 Success Criteria

- Pod named `print-envars-greeting` created
- Container named `print-env-container` using bash image
- Three environment variables configured correctly
- Greeting message printed successfully: **"Welcome to Stratos Industries"**
- Pod completes without restarting

## 📌 Important Notes

- Environment variable names must be in UPPERCASE
- The command must be exactly as specified (including quotes and brackets)
- `restartPolicy: Never` prevents crash loops
- Logs can only be viewed after the pod completes
- YAML indentation uses 2 spaces per level (not tabs)

## 🔗 Additional Resources

- [Kubernetes Environment Variables](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Container Commands](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)

---

**Day 57 Complete! You've successfully learned how to use environment variables in Kubernetes pods! 🎊**