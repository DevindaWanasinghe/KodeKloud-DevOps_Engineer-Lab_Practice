# Day 53: Troubleshoot Nginx and PHP-FPM in Kubernetes

## Task Overview
Fix a broken Nginx and PHP-FPM setup in a multi-container pod and deploy a PHP application.

**Requirements:**
- Pod name: `nginx-phpfpm`
- ConfigMap name: `nginx-config`
- Issue: Pod running but website not working
- Action: Fix configuration and deploy index.php
- Test: Access website via UI button
- Server: Jump Host (kubectl configured)

---

## What is Nginx + PHP-FPM?

**Nginx + PHP-FPM = Web server + PHP processor**

**Architecture:**
```
Client Request
    ↓
Nginx (Port 8099)
    ↓ (PHP request)
PHP-FPM (Port 9000)
    ↓
Process PHP
    ↓
Return to Nginx
    ↓
Response to Client
```

---

## Multi-Container Pod

**Pod structure:**
```
nginx-phpfpm Pod
├── nginx-container
│   ├── Nginx web server
│   ├── Mount: /var/www/html (shared volume)
│   └── Mount: /etc/nginx/nginx.conf (ConfigMap)
└── php-fpm-container
    ├── PHP-FPM processor
    └── Mount: /usr/share/nginx/html (shared volume)
```

---

## ⚠️ The Problem

### Issue: Path Mismatch

```
Nginx container:
  Shared volume mounted at: /var/www/html
  Tells PHP to execute: /var/www/html/index.php

PHP-FPM container:
  Shared volume mounted at: /usr/share/nginx/html
  Looks for file at: /var/www/html/index.php ❌

Result: File not found! (404 error)
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | Dynamic | thor | mjolnir123 |

**File to deploy:**
- Source: `/home/thor/index.php`
- Destination: Nginx document root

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

### Step 2: Check Pod Status

```bash
kubectl get pod nginx-phpfpm
```

**Expected output:**
```
NAME           READY   STATUS    RESTARTS   AGE
nginx-phpfpm   2/2     Running   0          107s
```

**What it shows:**
- `2/2` - Both containers running
- `Running` - Pod is up
- **But website doesn't work!**

---

### Step 3: Check Container Logs

#### Check Nginx Container

```bash
kubectl logs nginx-phpfpm -c nginx-container
```

**Expected output:**
```
/docker-entrypoint.sh: Configuration complete; ready for start up
```

**Shows:** Nginx started successfully

---

#### Check PHP-FPM Container

```bash
kubectl logs nginx-phpfpm -c php-fpm-container
```

**Expected output:**
```
[17-Dec-2025 06:27:47] NOTICE: fpm is running, pid 1
[17-Dec-2025 06:27:47] NOTICE: ready to handle connections
```

**Shows:** PHP-FPM ready

**Conclusion:** Both containers healthy, but not communicating properly!

---

### Step 4: Describe Pod (Find the Issue)

```bash
kubectl describe pod nginx-phpfpm
```

**Look for Mounts section:**

**php-fpm-container:**
```
Mounts:
  /usr/share/nginx/html from shared-files (rw)
```

**nginx-container:**
```
Mounts:
  /etc/nginx/nginx.conf from nginx-config-volume (rw,path="nginx.conf")
  /var/www/html from shared-files (rw)
```

**⚠️ PROBLEM FOUND:**
- Nginx: `/var/www/html`
- PHP-FPM: `/usr/share/nginx/html`
- **Different paths for same volume!**

---

### Understanding the Path Mismatch

```
When Nginx processes PHP:
1. User requests: index.php
2. Nginx looks at: /var/www/html/index.php
3. Nginx tells PHP-FPM: "Execute /var/www/html/index.php"
4. PHP-FPM looks at: /var/www/html/
5. PHP-FPM's volume is at: /usr/share/nginx/html/
6. PHP-FPM says: "File not found!" ❌

Solution:
Tell PHP-FPM the correct path: /usr/share/nginx/html/
```

---

### Step 5: View ConfigMap

```bash
kubectl get configmap nginx-config -o yaml
```

**Look for this section:**
```yaml
location ~ \.php$ {
  include fastcgi_params;
  fastcgi_param REQUEST_METHOD $request_method;
  fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
  fastcgi_pass 127.0.0.1:9000;
}
```

**Problem line:**
```yaml
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```

**Why problem:**
- `$document_root` = `/var/www/html` (Nginx's path)
- But PHP-FPM needs: `/usr/share/nginx/html` (PHP's path)

---

### Step 6: Edit ConfigMap

```bash
kubectl edit configmap nginx-config
```

**Find this line:**
```nginx
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```

**Change to:**
```nginx
fastcgi_param SCRIPT_FILENAME /usr/share/nginx/html$fastcgi_script_name;
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

**Expected output:**
```
configmap/nginx-config edited
```

---

### Understanding the Fix

**Before (broken):**
```
Nginx tells PHP-FPM:
"Execute /var/www/html/index.php"
     ↓
PHP-FPM looks at /var/www/html/
     ↓
Volume is at /usr/share/nginx/html/
     ↓
File not found! ❌
```

**After (fixed):**
```
Nginx tells PHP-FPM:
"Execute /usr/share/nginx/html/index.php"
     ↓
PHP-FPM looks at /usr/share/nginx/html/
     ↓
Volume is at /usr/share/nginx/html/
     ↓
File found! ✅
```

---

### Step 7: Delete Pod (Apply Changes)

```bash
kubectl delete pod nginx-phpfpm
```

**Why delete:**
- ConfigMap changes need pod restart
- Fastest way to apply configuration

**Expected output:**
```
pod "nginx-phpfpm" deleted
```

---

### Step 8: Recreate Pod

**Check if pod auto-recreates:**
```bash
kubectl get pods
```

**If shows:** `No resources found`

**Pod was standalone (not managed by Deployment)**

**Recreate manually:**
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx-phpfpm
  labels:
    app: php-app
spec:
  volumes:
    - name: shared-files
      emptyDir: {}
    - name: nginx-config-volume
      configMap:
        name: nginx-config
  containers:
    - name: php-fpm-container
      image: php:7.2-fpm-alpine
      volumeMounts:
        - name: shared-files
          mountPath: /usr/share/nginx/html
    - name: nginx-container
      image: nginx:latest
      volumeMounts:
        - name: shared-files
          mountPath: /var/www/html
        - name: nginx-config-volume
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf
EOF
```

---

### Understanding the Pod Manifest

#### Volumes

```yaml
volumes:
  - name: shared-files
    emptyDir: {}
```

**What it is:**
- Temporary storage
- Shared between containers
- Exists while pod lives
- Deleted when pod deleted

---

```yaml
  - name: nginx-config-volume
    configMap:
      name: nginx-config
```

**What it is:**
- Mounts ConfigMap as volume
- Contains nginx.conf
- Read-only configuration

---

#### PHP-FPM Container

```yaml
- name: php-fpm-container
  image: php:7.2-fpm-alpine
  volumeMounts:
    - name: shared-files
      mountPath: /usr/share/nginx/html
```

**Mounts:** Shared volume at `/usr/share/nginx/html`

---

#### Nginx Container

```yaml
- name: nginx-container
  image: nginx:latest
  volumeMounts:
    - name: shared-files
      mountPath: /var/www/html
    - name: nginx-config-volume
      mountPath: /etc/nginx/nginx.conf
      subPath: nginx.conf
```

**Mounts:**
- Shared volume at `/var/www/html`
- ConfigMap at `/etc/nginx/nginx.conf`

---

### Step 9: Verify Pod Running

```bash
kubectl get pods
```

**Wait until shows:**
```
NAME           READY   STATUS    RESTARTS   AGE
nginx-phpfpm   2/2     Running   0          30s
```

**Both containers must be Running!**

---

### Step 10: Copy index.php File

```bash
kubectl cp /home/thor/index.php nginx-phpfpm:/var/www/html/index.php -c nginx-container
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `kubectl cp` | Copy files |
| `/home/thor/index.php` | Source (jump host) |
| `nginx-phpfpm:` | Target pod |
| `/var/www/html/index.php` | Destination path |
| `-c nginx-container` | Target container |

**Why this works:**
- File copied to `/var/www/html/` (Nginx's view)
- Same as `/usr/share/nginx/html/` (PHP's view)
- Both see same file via shared volume!

---

### Step 11: Verify File Copied

```bash
kubectl exec nginx-phpfpm -c nginx-container -- ls -l /var/www/html
```

**Expected output:**
```
total 4
-rw-r--r-- 1 root root 125 Dec 17 07:00 index.php
```

**Verify:** `index.php` present

---

### Step 12: Verify from PHP Container

```bash
kubectl exec nginx-phpfpm -c php-fpm-container -- ls -l /usr/share/nginx/html
```

**Expected output:**
```
total 4
-rw-r--r-- 1 root root 125 Dec 17 07:00 index.php
```

**Same file visible from both containers!**

---

### Step 13: Test Nginx Configuration

```bash
kubectl exec nginx-phpfpm -c nginx-container -- nginx -t
```

**Expected output:**
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

---

### Step 14: Check Nginx is Listening

```bash
kubectl exec nginx-phpfpm -c nginx-container -- netstat -tulpn | grep 8099
```

**Expected output:**
```
tcp        0      0 0.0.0.0:8099            0.0.0.0:*               LISTEN      1/nginx
```

**Nginx listening on port 8099**

---

### Step 15: Test Website

**Click "Website" button in UI**

**Expected:** PHP page loads successfully!

**Or test with curl:**
```bash
# Get pod IP
kubectl get pod nginx-phpfpm -o wide

# Test
curl http://<POD_IP>:8099
```

---

## 📊 Complete Workflow

```
1. SSH to jump_host
   ↓
2. Check pod status (2/2 Running)
   ↓
3. Check container logs (both healthy)
   ↓
4. Describe pod (find path mismatch)
   ↓
5. View ConfigMap (see wrong SCRIPT_FILENAME)
   ↓
6. Edit ConfigMap (fix path)
   ↓
7. Delete pod (apply changes)
   ↓
8. Recreate pod (with fixed config)
   ↓
9. Wait for pod running
   ↓
10. Copy index.php to pod
   ↓
11. Verify file from both containers
   ↓
12. Test nginx config
   ↓
13. Access website
   ↓
✅ Website working!
```

---

## ✅ Verification Checklist

- [ ] SSH access to jump_host
- [ ] Pod running (2/2)
- [ ] Both container logs healthy
- [ ] Identified path mismatch
- [ ] ConfigMap SCRIPT_FILENAME fixed
- [ ] Pod deleted and recreated
- [ ] Pod status: Running 2/2
- [ ] index.php copied successfully
- [ ] File visible in nginx container
- [ ] File visible in php-fpm container
- [ ] Nginx configuration valid
- [ ] Nginx listening on 8099
- [ ] Website accessible

---

## 🔗 Related Commands

```bash
# Pod operations
kubectl get pods                                  # List pods
kubectl get pod nginx-phpfpm -o wide             # With IP
kubectl describe pod nginx-phpfpm                # Detailed info
kubectl logs nginx-phpfpm -c nginx-container     # Container logs
kubectl exec nginx-phpfpm -c container -- cmd    # Execute command

# File operations
kubectl cp source pod:dest -c container          # Copy to pod
kubectl exec pod -c container -- ls path         # List files
kubectl exec pod -c container -- cat file        # View file

# ConfigMap operations
kubectl get configmap nginx-config               # List ConfigMap
kubectl get configmap nginx-config -o yaml       # View YAML
kubectl edit configmap nginx-config              # Edit ConfigMap
kubectl describe configmap nginx-config          # Details

# Debugging
kubectl exec pod -c container -- nginx -t        # Test nginx config
kubectl exec pod -c container -- netstat -tulpn  # Check ports
kubectl exec pod -c container -- ps aux          # Check processes
```

---

## 🛠️ Troubleshooting

### Issue: Pod shows 2/2 but website doesn't work

**Check logs:**
```bash
kubectl logs nginx-phpfpm -c nginx-container
kubectl logs nginx-phpfpm -c php-fpm-container
```

**Check mounts:**
```bash
kubectl describe pod nginx-phpfpm | grep -A 5 Mounts
```

**Look for:** Path mismatch in mount points

---

### Issue: 502 Bad Gateway

**Cause:** PHP-FPM not reachable

**Check:**
```bash
# Verify fastcgi_pass in ConfigMap
kubectl get configmap nginx-config -o yaml | grep fastcgi_pass

# Should show: 127.0.0.1:9000
```

---

### Issue: 404 File Not Found

**Cause:** Wrong SCRIPT_FILENAME path

**Fix:**
```bash
# Edit ConfigMap
kubectl edit configmap nginx-config

# Change to absolute path
fastcgi_param SCRIPT_FILENAME /usr/share/nginx/html$fastcgi_script_name;
```

---

### Issue: kubectl cp fails

**Error:**
```
error: unable to upgrade connection: container not found
```

**Check container name:**
```bash
kubectl get pod nginx-phpfpm -o jsonpath='{.spec.containers[*].name}'

# Use correct name with -c flag
```

---

### Issue: File not visible in PHP container

**Check both paths:**
```bash
# Nginx view
kubectl exec nginx-phpfpm -c nginx-container -- ls /var/www/html

# PHP view
kubectl exec nginx-phpfpm -c php-fpm-container -- ls /usr/share/nginx/html
```

**If different:** Volume not shared properly

---

## 💡 Best Practices

### 1. Use Same Mount Path

```yaml
# ✅ Good - same path
containers:
  - name: nginx
    volumeMounts:
      - mountPath: /usr/share/nginx/html
  - name: php-fpm
    volumeMounts:
      - mountPath: /usr/share/nginx/html
```

---

### 2. Use Absolute Paths

```nginx
# ✅ Good - absolute path
fastcgi_param SCRIPT_FILENAME /usr/share/nginx/html$fastcgi_script_name;

# ❌ Bad - relative (can mismatch)
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```

---

### 3. Verify After ConfigMap Changes

```bash
# ✅ Good - always verify
kubectl edit configmap nginx-config
kubectl delete pod nginx-phpfpm
kubectl get pods
kubectl exec nginx-phpfpm -c nginx-container -- nginx -t
```

---

### 4. Test Communication

```bash
# ✅ Good - test PHP-FPM reachable
kubectl exec nginx-phpfpm -c nginx-container -- nc -zv 127.0.0.1 9000
```

---

## 🎯 Key Takeaways

1. **Multi-container pods** share network and volumes
2. **Path mismatch** common issue with shared volumes
3. **SCRIPT_FILENAME** must match PHP container's path
4. **fastcgi_pass** should be `127.0.0.1:9000` (localhost)
5. **ConfigMap changes** need pod restart
6. **kubectl cp** works with shared volumes
7. **EmptyDir** volumes shared between containers
8. **subPath** mounts specific file from ConfigMap
9. **Always verify** from both containers
10. **Test nginx config** before accessing website

---

**Day 53 Complete!** 🔧✨

**Remember:** In multi-container pods, ensure all containers use the same path for shared volumes, or configure applications to use correct absolute paths!