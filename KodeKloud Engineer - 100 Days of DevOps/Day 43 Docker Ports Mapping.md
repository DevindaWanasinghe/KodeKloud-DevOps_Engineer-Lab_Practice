# Day 43: Docker Ports Mapping

## Task Overview
Deploy an Nginx container with port mapping to make it accessible from the host system.

**Requirements:**
- Image: `nginx:alpine-perl`
- Container name: `cluster`
- Port mapping: Host 8088 → Container 80
- State: Running
- Server: Application Server 2

---

## 🔌 What is Port Mapping?

**Port Mapping = Connect host port to container port**

**Purpose:**
- Make container services accessible from outside
- Route traffic from host to container
- Enable external access to containerized apps
- Allow multiple containers on same host

**Real-world analogy:**
```
Hotel (Host)
├── Room 8088 (Host Port)
│   └── Phone extension → Room 80 (Container Port)
└── Guest (Container) answers on extension 80
```

---

## 📊 Port Mapping Concepts

### Without Port Mapping

```
External World
    ↓
Host (172.16.238.11)
    ↓
Container (172.17.0.2:80)
    ❌ Not accessible from outside
```

---

### With Port Mapping

```
External World
    ↓
Host:8088 (172.16.238.11:8088)
    ↓ [Port Mapping]
Container:80 (172.17.0.2:80)
    ✅ Accessible via host:8088
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | - | thor | mjolnir123 |
| App Server 2 | stapp02.stratos.xfusioncorp.com | 172.16.238.11 | steve | Am3ric@ |

**Container Details:**
- Image: `nginx:alpine-perl`
- Name: `cluster`
- Host port: `8088`
- Container port: `80`

---

## 📝 Implementation Steps

### Step 1: SSH to Jump Host

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
# Password: mjolnir123
```

**Expected prompt:**
```
[thor@jump_host ~]$
```

---

### Step 2: SSH to Application Server 2

```bash
ssh steve@stapp02.stratos.xfusioncorp.com
# Password: Am3ric@
```

**Or using IP:**
```bash
ssh steve@172.16.238.11
# Password: Am3ric@
```

**Expected prompt:**
```
[steve@stapp02 ~]$
```

---

### Step 3: Switch to Root User

```bash
sudo su -
# Password: Am3ric@
```

**Expected prompt:**
```
[root@stapp02 ~]#
```

**Why root:**
- Docker socket permissions
- Port binding (< 1024)
- System operations

---

### Step 4: Verify Docker Service

```bash
systemctl status docker
```

**Expected output:**
```
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled)
   Active: active (running) since Thu 2023-12-26 12:00:00 UTC
```

**Verify:**
-  `Active: active (running)`
-  Green status indicator

---

#### If Docker Not Running

```bash
# Start Docker
systemctl start docker

# Enable on boot
systemctl enable docker

# Verify
systemctl status docker
```

---

### Step 5: Pull Nginx Image

```bash
docker pull nginx:alpine-perl
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker pull` | Download image |
| `nginx` | Image name |
| `alpine-perl` | Specific tag |

**Expected output:**
```
alpine-perl: Pulling from library/nginx
e7c96db7181b: Pull complete
50958466d97a: Pull complete
56174ae7ed1d: Pull complete
284842a36c0d: Pull complete
9b50e22c1e37: Pull complete
Digest: sha256:abc123def456...
Status: Downloaded newer image for nginx:alpine-perl
docker.io/library/nginx:alpine-perl
```

---

### Understanding Image Tags

```
nginx:alpine-perl
│     │
│     └─ Tag (Alpine Linux + Perl)
└─ Repository name

Alpine-perl variant:
- Alpine Linux base
- Includes Perl interpreter
- Smaller than standard nginx
- Used for Perl scripts in nginx
```

---

### Step 6: Verify Image Downloaded

```bash
docker images | grep nginx
```

**Expected output:**
```
REPOSITORY   TAG           IMAGE ID       CREATED       SIZE
nginx        alpine-perl   abc123def456   2 weeks ago   50.3MB
```

**Or:**
```bash
docker images nginx
```

**Verify:**
- Repository: `nginx`
- Tag: `alpine-perl`
- Size: ~50MB

---

### Step 7: Create and Run Container

```bash
docker run -d --name cluster -p 8088:80 nginx:alpine-perl
```

**Command breakdown:**

| Flag | Value | Purpose |
|------|-------|---------|
| `-d` | - | Detached (background) mode |
| `--name` | `cluster` | Container name |
| `-p` | `8088:80` | Port mapping (host:container) |
| Image | `nginx:alpine-perl` | Image to use |

**Expected output:**
```
abc123def456789012345678901234567890123456789012345678901234
```

**This is the container ID**

---

### Understanding Port Mapping Syntax

#### Basic Syntax

```
-p HOST_PORT:CONTAINER_PORT
-p 8088:80
   │     │
   │     └─ Container listens on port 80
   └─ Host binds to port 8088
```

---

#### Advanced Syntax

```bash
# Bind to all interfaces
-p 8088:80

# Bind to specific IP
-p 127.0.0.1:8088:80

# Bind to specific IP and interface
-p 172.16.238.11:8088:80

# Random host port
-p 80

# UDP port
-p 8088:80/udp

# Multiple ports
-p 8088:80 -p 4443:443
```

---

### Port Mapping Flow

```
Request to: 172.16.238.11:8088
    ↓
Host OS receives request
    ↓
Docker forwards to: container_ip:80
    ↓
Nginx in container responds
    ↓
Response sent back through host:8088
    ↓
Client receives response
```

---

### Step 8: Verify Container Running

```bash
docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE              COMMAND                  CREATED          STATUS          PORTS                    NAMES
abc123def456   nginx:alpine-perl  "/docker-entrypoint.…"   30 seconds ago   Up 29 seconds   0.0.0.0:8088->80/tcp     cluster
```

**Verify:**
- Container name: `cluster`
- Status: `Up`
- Ports: `0.0.0.0:8088->80/tcp`
- Image: `nginx:alpine-perl`

---

### Understanding Ports Column

```
0.0.0.0:8088->80/tcp
│       │    │  │   │
│       │    │  │   └─ Protocol (TCP)
│       │    │  └─ Container port
│       │    └─ Mapping arrow
│       └─ Host port
└─ Listen on all interfaces (0.0.0.0)
```

**Variations:**
```
0.0.0.0:8088->80/tcp       # All interfaces
127.0.0.1:8088->80/tcp     # Localhost only
:::8088->80/tcp            # IPv6
```

---

### Step 9: Test Nginx (localhost)

```bash
curl http://localhost:8088
```

**Expected output:**
```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>
...
</body>
</html>
```

---

### Step 10: Test with Server IP

```bash
curl http://172.16.238.11:8088
```

**Should show same nginx welcome page**

---

### Step 11: Test with Headers

```bash
curl -I http://localhost:8088
```

**Expected output:**
```
HTTP/1.1 200 OK
Server: nginx/1.25.3
Date: Thu, 26 Dec 2023 12:00:00 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Tue, 19 Dec 2023 10:00:00 GMT
Connection: keep-alive
ETag: "658136e4-267"
Accept-Ranges: bytes
```

**Verify:**
- Status: `200 OK`
- Server: `nginx`

---

### Step 12: Check Container Logs

```bash
docker logs cluster
```

**Expected output:**
```
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
...
2023/12/26 12:00:00 [notice] 1#1: start worker processes
2023/12/26 12:00:00 [notice] 1#1: start worker process 29
172.16.238.11 - - [26/Dec/2023:12:00:01 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/7.68.0"
```

**Last line shows curl request**

---

### Step 13: Inspect Container

```bash
docker inspect cluster
```

**Key sections:**
```json
{
    "Name": "/cluster",
    "State": {
        "Status": "running",
        "Running": true
    },
    "NetworkSettings": {
        "Ports": {
            "80/tcp": [
                {
                    "HostIp": "0.0.0.0",
                    "HostPort": "8088"
                }
            ]
        },
        "IPAddress": "172.17.0.2"
    }
}
```

---

### Step 14: Check Listening Ports

```bash
netstat -tlnp | grep 8088
```

**Expected output:**
```
tcp6  0  0  :::8088  :::*  LISTEN  12345/docker-proxy
```

**Or using ss:**
```bash
ss -tlnp | grep 8088
```

---

## 📊 Complete Workflow

```
1. SSH to jump host
   ↓
2. SSH to App Server 2
   ↓
3. Switch to root
   ↓
4. Verify Docker running
   ↓
5. Pull nginx:alpine-perl image
   ↓
6. Verify image downloaded
   ↓
7. Run container with port mapping
   ↓
8. Verify container running
   ↓
9. Test with curl (localhost)
   ↓
10. Test with curl (server IP)
   ↓
11. Check container logs
   ↓
12. Verify port listening
   ↓
Container running and accessible
```

---

## Verification Checklist

- [ ] SSH access to jump host
- [ ] SSH access to App Server 2
- [ ] Switched to root user
- [ ] Docker service running
- [ ] nginx:alpine-perl image pulled
- [ ] Image visible in docker images
- [ ] Container created with name cluster
- [ ] Container running (docker ps)
- [ ] Port mapping shows 8088->80
- [ ] curl localhost:8088 works
- [ ] curl server-ip:8088 works
- [ ] Container logs visible
- [ ] Port 8088 listening on host

---

## 🔗 Related Commands

```bash
# Pull images
docker pull image:tag                    # Pull specific tag
docker pull image                        # Pull latest
docker images                            # List images

# Run with port mapping
docker run -d -p 8088:80 image          # Basic mapping
docker run -d -p 127.0.0.1:8088:80 image # Specific IP
docker run -d -p 8088:80 -p 4443:443 image # Multiple ports
docker run -d -P image                   # Random ports
docker run -d --network=host image      # Use host network

# Container management
docker ps                                # Running containers
docker ps -a                             # All containers
docker logs container                    # View logs
docker logs -f container                 # Follow logs
docker inspect container                 # Details
docker stop container                    # Stop container
docker start container                   # Start stopped container
docker restart container                 # Restart container
docker rm container                      # Remove container

# Port inspection
docker port container                    # Show port mappings
netstat -tlnp | grep port               # Check port listening
ss -tlnp | grep port                    # Alternative
lsof -i :port                           # Processes using port
```

---

## 🛠️ Troubleshooting

### Issue: Port already in use

**Error:**
```
Error starting container: Bind for 0.0.0.0:8088 failed: port is already allocated
```

**Solution:**
```bash
# Check what's using port
netstat -tlnp | grep 8088
ss -tlnp | grep 8088

# Kill process or use different port
docker run -d --name cluster -p 8089:80 nginx:alpine-perl
```

---

### Issue: Cannot access from outside

**Problem:**
curl localhost:8088 works, but external access fails

**Solution:**
```bash
# Check firewall
systemctl status firewalld

# Allow port through firewall
firewall-cmd --add-port=8088/tcp --permanent
firewall-cmd --reload

# Or disable firewall (testing only)
systemctl stop firewalld
```

---

### Issue: Container exits immediately

**Symptom:**
```bash
docker ps
# cluster not shown
```

**Check:**
```bash
docker ps -a
# Shows "Exited" status

# View logs
docker logs cluster
```

**Common cause:** Configuration error in nginx

---

### Issue: Name conflict

**Error:**
```
Error: The container name "/cluster" is already in use
```

**Solution:**
```bash
# Remove existing container
docker rm cluster

# Or force remove if running
docker rm -f cluster

# Then create again
docker run -d --name cluster -p 8088:80 nginx:alpine-perl
```

---

### Issue: Image not found

**Error:**
```
Unable to find image 'nginx:alpine-perl' locally
```

**Solution:**
```bash
# Pull explicitly
docker pull nginx:alpine-perl

# Verify it exists
docker images nginx

# Check exact tag name
# Visit: https://hub.docker.com/_/nginx/tags
```

---

## 💡 Best Practices

### 1. Use Specific Image Tags

```bash
# ✅ Good - specific tag
docker run -d -p 8088:80 nginx:alpine-perl

# ⚠️ Avoid - latest tag
docker run -d -p 8088:80 nginx:latest
```

---

### 2. Name Your Containers

```bash
# ✅ Good - named container
docker run -d --name cluster -p 8088:80 nginx:alpine-perl

# ❌ Bad - random name
docker run -d -p 8088:80 nginx:alpine-perl
```

---

### 3. Use High Ports for Non-Root

```bash
# ✅ Good - high port (no root needed)
-p 8088:80

# ⚠️ Requires root - low port
-p 80:80
```

---

### 4. Document Port Mappings

```bash
# Create port mapping documentation
cat > /opt/container-ports.txt <<EOF
Container: cluster
Host Port: 8088
Container Port: 80
Purpose: Nginx web server
Access: http://172.16.238.11:8088
EOF
```

---

### 5. Test After Deployment

```bash
# Always test locally first
curl http://localhost:8088

# Then test with IP
curl http://172.16.238.11:8088

# Check headers
curl -I http://localhost:8088
```

---

## 📚 Port Mapping Scenarios

### Scenario 1: Multiple Services

```bash
# Web server
docker run -d --name web -p 8080:80 nginx:alpine

# Database
docker run -d --name db -p 5432:5432 postgres

# API
docker run -d --name api -p 3000:3000 node-app
```

---

### Scenario 2: Load Balancer Setup

```bash
# Backend 1
docker run -d --name backend1 -p 8081:80 nginx

# Backend 2
docker run -d --name backend2 -p 8082:80 nginx

# Backend 3
docker run -d --name backend3 -p 8083:80 nginx

# Load balancer
docker run -d --name lb -p 80:80 nginx-lb
```

---

### Scenario 3: Development Environment

```bash
# Frontend
docker run -d --name frontend -p 3000:3000 react-app

# Backend API
docker run -d --name api -p 8000:8000 django-app

# Database
docker run -d --name db -p 5432:5432 postgres
```

---

## 🎯 Port Mapping Patterns

### Pattern 1: Same Port

```bash
# Host 80 → Container 80
docker run -d -p 80:80 nginx
```

**Use:** Production (standard ports)

---

### Pattern 2: Different Port

```bash
# Host 8080 → Container 80
docker run -d -p 8080:80 nginx
```

**Use:** Multiple services, port conflicts

---

### Pattern 3: Localhost Only

```bash
# Only accessible from host
docker run -d -p 127.0.0.1:8080:80 nginx
```

**Use:** Internal services, development

---

### Pattern 4: Random Port

```bash
# Docker assigns random host port
docker run -d -P nginx

# Check assigned port
docker port container
```

**Use:** Testing, temporary services

---

## 🎯 Understanding 0.0.0.0

```
0.0.0.0:8088->80/tcp
│
└─ Listen on ALL interfaces

Accessible from:
✅ localhost (127.0.0.1)
✅ Server IP (172.16.238.11)
✅ External IPs
✅ Docker bridge (172.17.0.1)
```

---

## 🎯 Key Takeaways

1. **Port mapping** connects host port to container port
2. **Syntax:** `-p host_port:container_port`
3. **0.0.0.0** means listen on all interfaces
4. **docker ps** shows port mappings
5. **Always test** with curl after deployment
6. **Use high ports** (>1024) to avoid root
7. **Name containers** for easy management
8. **Check port availability** before mapping
9. **Firewall rules** may block external access
10. **docker port** command shows mappings

---

**Day 43 Complete!** 🔌✨

**Remember:** Port mapping is essential for making containerized services accessible - always verify with docker ps and test with curl!