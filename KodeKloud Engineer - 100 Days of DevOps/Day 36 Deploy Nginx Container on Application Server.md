# Day 36: Deploy Nginx Container on Application Server

## Task Overview
Deploy an Nginx container using the Alpine Linux base image on Application Server 3 and ensure it's running.

**Requirements:**
- Container name: `nginx_3`
- Image: `nginx:alpine`
- State: Running
- Server: Application Server 3

---

## 🐳 What is a Docker Container?

**Container = Lightweight, standalone, executable package with everything needed to run software**

**Key Concepts:**

| Term | Definition |
|------|------------|
| **Image** | Template/blueprint for containers |
| **Container** | Running instance of an image |
| **Tag** | Version identifier for images |
| **alpine** | Minimal Linux distribution (~5MB) |

**Container Lifecycle:**
```
Image (nginx:alpine)
    ↓ docker run
Container (nginx_3)
    ↓ Running state
Serves web traffic
```

---

## Why Alpine Linux?

**Alpine = Ultra-lightweight Linux distribution**

**Comparison:**

| Base Image | Size | Use Case |
|------------|------|----------|
| **nginx:alpine** | ~40MB | Production (recommended) |
| **nginx:latest** | ~140MB | Standard deployment |
| **nginx:debian** | ~180MB | Full-featured |

**Benefits:**
- Smaller attack surface
- Faster downloads
- Less storage needed
- Quicker startup
- Lower memory usage

---

## 🖥️ Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | - | thor | mjolnir123 |
| App Server 3 | stapp03.stratos.xfusioncorp.com | 172.16.238.12 | banner | BigGr33n |

**Container Details:**
- Name: `nginx_3`
- Image: `nginx:alpine`
- Port: 80 (default, internal)

---

## 📝 Implementation Steps

### Step 1: SSH to Jump Host (If Required)

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
# Password: mjolnir123
```

**Expected prompt:**
```
[thor@jump_host ~]$
```

---

### Step 2: SSH to Application Server 3

**From jump host:**
```bash
ssh banner@stapp03.stratos.xfusioncorp.com
# Password: BigGr33n
```

**Or directly (if allowed):**
```bash
ssh banner@172.16.238.12
# Password: BigGr33n
```

**Expected prompt:**
```
[banner@stapp03 ~]$
```

---

### Step 3: Switch to Root (If Needed)

```bash
sudo su -
# Password: BigGr33n
```

**Expected prompt:**
```
[root@stapp03 ~]#
```

**Note:** Some Docker commands may require root or sudo

---

### Step 4: Verify Docker Service Status

```bash
systemctl status docker
```

**Expected output (running):**
```
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2023-12-26 12:00:00 UTC; 10min ago
     Docs: https://docs.docker.com
 Main PID: 12345 (dockerd)
    Tasks: 8
   Memory: 45.2M
   CGroup: /system.slice/docker.service
           └─12345 /usr/bin/dockerd -H fd://

Dec 26 12:00:00 stapp03 systemd[1]: Started Docker Application Container Engine.
```

**Verify:**
- `Active: active (running)` - Service running
- Green dot (●) - Healthy

---

#### If Docker Not Running

**Start Docker:**
```bash
sudo systemctl start docker
```

**Enable Docker (auto-start on boot):**
```bash
sudo systemctl enable docker
```

**Verify again:**
```bash
systemctl status docker
```

---

### Step 5: Pull Nginx Alpine Image

```bash
docker pull nginx:alpine
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker pull` | Download image from Docker Hub |
| `nginx` | Image name (official Nginx) |
| `:alpine` | Tag (Alpine Linux version) |

**Expected output:**
```
alpine: Pulling from library/nginx
e7c96db7181b: Pull complete
50958466d97a: Pull complete
56174ae7ed1d: Pull complete
284842a36c0d: Pull complete
9b50e22c1e37: Pull complete
e12b1e8e3d0a: Pull complete
bf9e1ae7eab4: Pull complete
Digest: sha256:a59278fd22a9d411121e190b8cec8aa57b306aa3332459197777583beb728f59
Status: Downloaded newer image for nginx:alpine
docker.io/library/nginx:alpine
```

**What happens:**
1. Contacts Docker Hub
2. Downloads image layers
3. Extracts and stores locally
4. Ready for container creation

---

### Step 6: Verify Image Downloaded

```bash
docker images
```

**Expected output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
nginx        alpine    a64a6e03b055   2 weeks ago   41MB
```

**Verify:**
- nginx repository present
- alpine tag shown
- Image ID assigned
- Size ~40-45MB

---

### Step 7: Create and Run Container

```bash
docker run -d --name nginx_3 nginx:alpine
```

**Command breakdown:**

| Flag | Purpose |
|------|---------|
| `docker run` | Create and start container |
| `-d` | Detached mode (background) |
| `--name nginx_3` | Container name |
| `nginx:alpine` | Image to use |

**Expected output:**
```
1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w4x5y6z
```

**This is the container ID (long format)**

---

### Understanding Run Flags

#### -d (Detached Mode)

**Without -d:**
```bash
docker run --name nginx_3 nginx:alpine
# Terminal attached to container
# Logs displayed continuously
# Can't use terminal for other commands
```

**With -d:**
```bash
docker run -d --name nginx_3 nginx:alpine
# Container runs in background
# Terminal free for other commands
# Returns container ID
```

---

#### --name Flag

**With --name:**
```bash
docker run -d --name nginx_3 nginx:alpine
# Container named: nginx_3
# Easy to identify and manage
```

**Without --name:**
```bash
docker run -d nginx:alpine
# Container gets random name: silly_einstein
# Harder to manage
```

---

### Step 8: Verify Container Running

```bash
docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS     NAMES
1a2b3c4d5e6f   nginx:alpine   "/docker-entrypoint.…"   30 seconds ago   Up 29 seconds   80/tcp    nginx_3
```

**Column breakdown:**

| Column | Value | Meaning |
|--------|-------|---------|
| CONTAINER ID | 1a2b3c4d5e6f | Unique identifier (short) |
| IMAGE | nginx:alpine | Source image |
| COMMAND | /docker-entrypoint... | Startup command |
| CREATED | 30 seconds ago | Creation time |
| STATUS | Up 29 seconds | Running duration |
| PORTS | 80/tcp | Exposed ports |
| NAMES | nginx_3 | Container name |

**Verify:**
- Container ID present
- IMAGE is nginx:alpine
- STATUS shows "Up"
- NAMES is nginx_3

---

### Step 9: Additional Verification Commands

#### Show All Containers (Including Stopped)

```bash
docker ps -a
```

**Useful for:**
- Seeing stopped containers
- Checking container history
- Debugging issues

---

#### Filter by Container Name

```bash
docker ps -a | grep nginx_3
```

**Expected:**
```
1a2b3c4d5e6f   nginx:alpine   "/docker-entrypoint.…"   1 minute ago   Up 1 minute   80/tcp   nginx_3
```

---

#### Inspect Container Details

```bash
docker inspect nginx_3
```

**Shows:**
- Full configuration
- Network settings
- Mount points
- Environment variables
- State information

---

#### Check Container State

```bash
docker inspect nginx_3 | grep -i status
```

**Expected:**
```
            "Status": "running",
```

**Or:**
```bash
docker inspect -f '{{.State.Status}}' nginx_3
```

**Expected output:**
```
running
```

---

#### View Container Logs

```bash
docker logs nginx_3
```

**Expected:**
```
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
...
2023/12/26 12:00:00 [notice] 1#1: start worker processes
2023/12/26 12:00:00 [notice] 1#1: start worker process 29
```

**Shows:**
- Startup messages
- Nginx initialization
- Worker processes started
- Ready to serve traffic

---

#### Check Container Resource Usage

```bash
docker stats nginx_3 --no-stream
```

**Expected:**
```
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O     BLOCK I/O   PIDS
1a2b3c4d5e6f   nginx_3   0.00%     2.5MiB / 3.85GiB     0.06%     656B / 0B   0B / 0B     2
```

**Shows:**
- CPU usage
- Memory usage
- Network I/O
- Process count

---

### Step 10: Test Nginx Container (Optional)

#### Access from Host

```bash
# Get container IP
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' nginx_3
```

**Expected:**
```
172.17.0.2
```

---

```bash
# Test Nginx
curl http://172.17.0.2
```

**Expected:**
```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working.</p>
...
</body>
</html>
```

---

#### Execute Commands Inside Container

```bash
docker exec nginx_3 nginx -v
```

**Expected:**
```
nginx version: nginx/1.25.3
```

---

```bash
# Interactive shell
docker exec -it nginx_3 /bin/sh

# Inside container:
ls -la /usr/share/nginx/html/
exit
```

---

## 📊 Complete Workflow

```
1. SSH to jump host (if required)
   ↓
2. SSH to App Server 3
   ↓
3. Switch to root (if needed)
   ↓
4. Check Docker service status
   ↓
5. Start Docker (if needed)
   ↓
6. Pull nginx:alpine image
   ↓
7. Verify image downloaded
   ↓
8. Run container (detached, named)
   ↓
9. Verify container running (docker ps)
   ↓
10. Additional verification (inspect, logs)
   ↓
11. Optional: Test Nginx functionality
   ↓
Nginx container deployed and running
```

---

## Verification Checklist

- [ ] SSH access to App Server 3
- [ ] Docker service running
- [ ] nginx:alpine image pulled
- [ ] Image visible in docker images
- [ ] Container created with name nginx_3
- [ ] Container running (docker ps shows it)
- [ ] STATUS shows "Up"
- [ ] Container ID assigned
- [ ] Ports shows 80/tcp
- [ ] docker inspect shows "Status": "running"
- [ ] Logs show Nginx started
- [ ] Optional: curl test successful

---

## 🔗 Related Commands

```bash
# Image management
docker images                        # List images
docker pull nginx:alpine            # Pull image
docker rmi nginx:alpine             # Remove image
docker image inspect nginx:alpine   # Image details

# Container lifecycle
docker run -d --name name image     # Create and start
docker start nginx_3                # Start stopped container
docker stop nginx_3                 # Stop running container
docker restart nginx_3              # Restart container
docker rm nginx_3                   # Remove container
docker rm -f nginx_3                # Force remove (if running)

# Container information
docker ps                           # Running containers
docker ps -a                        # All containers
docker ps -q                        # Only container IDs
docker inspect nginx_3              # Detailed info
docker logs nginx_3                 # View logs
docker logs -f nginx_3              # Follow logs
docker stats nginx_3                # Resource usage

# Container interaction
docker exec nginx_3 command         # Run command
docker exec -it nginx_3 /bin/sh     # Interactive shell
docker cp file nginx_3:/path        # Copy file to container
docker cp nginx_3:/path file        # Copy file from container

# Cleanup
docker container prune              # Remove stopped containers
docker image prune                  # Remove unused images
docker system prune                 # Remove all unused objects
```

---

## 🛠️ Troubleshooting

### Issue: Docker service not running

**Error:**
```
Cannot connect to the Docker daemon at unix:///var/run/docker.sock
```

**Solution:**
```bash
# Start Docker
sudo systemctl start docker

# Enable on boot
sudo systemctl enable docker

# Verify
systemctl status docker
```

---

### Issue: Image pull fails

**Error:**
```
Error response from daemon: Get "https://registry-1.docker.io/v2/": dial tcp: lookup registry-1.docker.io: no such host
```

**Causes:**
- No internet connection
- DNS issues
- Firewall blocking

**Solution:**
```bash
# Check internet
ping 8.8.8.8

# Check DNS
ping registry-1.docker.io

# Check Docker status
systemctl status docker
```

---

### Issue: Container name already in use

**Error:**
```
docker: Error response from daemon: Conflict. The container name "/nginx_3" is already in use
```

**Solution:**
```bash
# Check existing containers
docker ps -a | grep nginx_3

# Remove existing container
docker rm nginx_3

# Or force remove if running
docker rm -f nginx_3

# Run again
docker run -d --name nginx_3 nginx:alpine
```

---

### Issue: Container exits immediately

**Symptom:**
```bash
docker ps
# nginx_3 not shown
```

**Check:**
```bash
docker ps -a
# Shows "Exited" status
```

**View logs:**
```bash
docker logs nginx_3
```

**Common causes:**
- Configuration error
- Missing dependencies
- Port already in use

**Solution depends on error in logs**

---

### Issue: Permission denied

**Error:**
```
Got permission denied while trying to connect to the Docker daemon socket
```

**Solution:**
```bash
# Use sudo
sudo docker ps

# Or add user to docker group
sudo usermod -aG docker banner

# Logout and login again for group to take effect
```

---

## 💡 Best Practices

### 1. Always Use Specific Tags

```bash
# ✅ Good - specific version
docker pull nginx:alpine

# ⚠️ Avoid - latest tag
docker pull nginx:latest
# Can change unexpectedly
```

---

### 2. Name Your Containers

```bash
# ✅ Good - named container
docker run -d --name nginx_3 nginx:alpine

# ❌ Bad - random name
docker run -d nginx:alpine
```

---

### 3. Run Containers in Detached Mode

```bash
# ✅ For services
docker run -d --name nginx_3 nginx:alpine

# ℹ️ For one-off tasks
docker run --rm nginx:alpine nginx -v
```

---

### 4. Monitor Container Health

```bash
# Check regularly
docker ps
docker stats nginx_3 --no-stream

# View logs
docker logs nginx_3

# Inspect state
docker inspect nginx_3
```

---

### 5. Clean Up Unused Resources

```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove all unused
docker system prune
```

---

## 📚 Docker Run Options

### Common Flags

| Flag | Purpose | Example |
|------|---------|---------|
| `-d` | Detached mode | `docker run -d nginx` |
| `--name` | Container name | `--name nginx_3` |
| `-p` | Port mapping | `-p 8080:80` |
| `-e` | Environment variable | `-e KEY=VALUE` |
| `-v` | Volume mount | `-v /host:/container` |
| `--rm` | Auto-remove on exit | `docker run --rm nginx` |
| `-it` | Interactive + TTY | `-it nginx /bin/sh` |
| `--restart` | Restart policy | `--restart always` |

---

### Port Mapping Example

```bash
# Map host port 8080 to container port 80
docker run -d --name nginx_3 -p 8080:80 nginx:alpine

# Access from host
curl http://localhost:8080
```

---

### Environment Variables

```bash
# Set environment variables
docker run -d --name nginx_3 \
  -e NGINX_HOST=example.com \
  -e NGINX_PORT=80 \
  nginx:alpine
```

---

### Volume Mounting

```bash
# Mount host directory
docker run -d --name nginx_3 \
  -v /host/data:/usr/share/nginx/html:ro \
  nginx:alpine
```

---

## 🎯 Understanding Container States

### State Diagram

```
[Created] ──start──> [Running] ──stop──> [Stopped]
    ↑                    ↓                   ↓
    └────────────────restart─────────────────┘
                         ↓
                     [Removed]
```

### State Commands

| State | Command | Reversible |
|-------|---------|-----------|
| Created → Running | `docker start` | Yes |
| Running → Stopped | `docker stop` | Yes |
| Stopped → Running | `docker start` | Yes |
| Any → Removed | `docker rm` | No ❌ |

---

## 🎯 Key Takeaways

1. **Alpine tag** = Minimal, efficient Linux base
2. **-d flag** = Detached mode (background)
3. **--name** = Easy identification and management
4. **docker ps** = Verify running containers
5. **Container ≠ Image** = Image is template, container is instance
6. **Always verify** Docker service running first
7. **nginx:alpine** = ~40MB vs ~140MB for standard
8. **docker logs** = Debug container issues

---

**Day 36 Complete!** 🐳✨

**Remember:** Containers are lightweight, portable, and efficient - perfect for modern application deployment!