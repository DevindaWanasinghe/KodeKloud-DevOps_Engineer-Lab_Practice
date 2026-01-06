# Day 35: Install Docker Packages and Start Docker Service

## Task Overview
Install Docker CE and Docker Compose on App Server 3, and start the Docker service for containerizing applications.

**Requirements:**
1. Install `docker-ce` package
2. Install `docker-compose-plugin` package
3. Start Docker service
4. Enable Docker service on boot

---

## 🐳 What is Docker?

**Docker = Platform for developing, shipping, and running applications in containers**

**Key Concepts:**

| Component | Description |
|-----------|-------------|
| **Container** | Lightweight, isolated application environment |
| **Image** | Template for creating containers |
| **Docker Engine** | Runtime that runs containers |
| **Docker Compose** | Tool for multi-container applications |

**Why Docker?**
-  Consistent environments (dev = prod)
-  Fast deployment
-  Resource efficient
-  Portable applications
-  Microservices architecture

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 3 | stapp03 | 172.16.238.12 | banner | BigGr33n |

**Packages to Install:**
- `docker-ce` - Docker Community Edition (engine)
- `docker-compose-plugin` - Docker Compose plugin

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 3

```bash
ssh banner@stapp03
# Password: BigGr33n
```

**Or using IP:**
```bash
ssh banner@172.16.238.12
# Password: BigGr33n
```

**Expected prompt:**
```
[banner@stapp03 ~]$
```

---

### Step 2: Install Repository Management Utilities

```bash
sudo yum install -y yum-utils
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Run with admin privileges |
| `yum install` | Package installation command |
| `-y` | Auto-answer yes to prompts |
| `yum-utils` | Repository management utilities |

**What gets installed:**
- `yum-config-manager` - Add/manage repositories
- Repository management tools
- Dependency utilities

**Expected output:**
```
Loaded plugins: fastestmirror, ovl
Loading mirror speeds from cached hostfile
...
Installed:
  yum-utils.noarch 0:1.1.31-54.el7_8

Complete!
```

---

### Why yum-utils is Required

**Without yum-utils:**
```bash
sudo yum-config-manager --add-repo <URL>
# Error: bash: yum-config-manager: command not found
```

**With yum-utils:**
```bash
sudo yum-config-manager --add-repo <URL>
# Success: Repository added
```

**What yum-utils provides:**
- `yum-config-manager` command
- Repository configuration tools
- Package group management
- Debug and analysis utilities

---

### Step 3: Add Docker CE Repository

```bash
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `yum-config-manager` | Repository management tool |
| `--add-repo` | Add new repository |
| `<URL>` | Docker's official CentOS repository |

**Expected output:**
```
Loaded plugins: fastestmirror, ovl
adding repo from: https://download.docker.com/linux/centos/docker-ce.repo
grabbing file https://download.docker.com/linux/centos/docker-ce.repo to /etc/yum.repos.d/docker-ce.repo
repo saved to /etc/yum.repos.d/docker-ce.repo
```

---

### Why Repository Setup is Required

**Docker packages location:**
```
Default CentOS repos:
└── base, updates, extras
    ├── Does NOT include docker-ce ❌
    └── Only has old docker packages

Docker official repo:
└── download.docker.com
    ├── Includes docker-ce ✅
    ├── Latest versions
    └── Official packages
```

**Without repository:**
```bash
sudo yum install docker-ce
# Error: No package docker-ce available
```

**With repository:**
```bash
sudo yum install docker-ce
# Success: Installing docker-ce from docker-ce-stable repo
```

---

### Step 4: Verify Repository Added

```bash
yum repolist
```

**Expected output (should include):**
```
repo id                    repo name
base/7/x86_64              CentOS-7 - Base
docker-ce-stable/7/x86_64  Docker CE Stable - x86_64
extras/7/x86_64            CentOS-7 - Extras
updates/7/x86_64           CentOS-7 - Updates
```

**Verify:**
-  `docker-ce-stable` repository listed
-  Repository is enabled
-  Ready to install Docker packages

---

### Step 5: Install Docker CE and Docker Compose

```bash
sudo yum install -y docker-ce docker-compose-plugin
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo yum install` | Install packages |
| `-y` | Auto-confirm |
| `docker-ce` | Docker Community Edition engine |
| `docker-compose-plugin` | Docker Compose plugin |

**Expected output:**
```
Loaded plugins: fastestmirror, ovl
Loading mirror speeds from cached hostfile
Resolving Dependencies
--> Running transaction check
---> Package docker-ce.x86_64 0:24.0.7-1.el7 will be installed
---> Package docker-compose-plugin.x86_64 0:2.23.0-1.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved
...

Installed:
  docker-ce.x86_64 0:24.0.7-1.el7
  docker-compose-plugin.x86_64 0:2.23.0-1.el7

Dependency Installed:
  containerd.io.x86_64 0:1.6.26-3.1.el7
  docker-ce-cli.x86_64 0:24.0.7-1.el7
  ...

Complete!
```

---

### GPG Key Acceptance

**If prompted:**
```
Retrieving key from https://download.docker.com/linux/centos/gpg
Importing GPG key 0x621E9F35:
 Userid     : "Docker Release (CE rpm) <docker@docker.com>"
 Fingerprint: 060a 61c5 1b55 8a7f 742b 77aa c52f eb6b 621e 9f35
 From       : https://download.docker.com/linux/centos/gpg
Is this ok [y/N]: y
```

**Type:** `y` and press Enter

**What it does:**
- Verifies package authenticity
- Ensures packages from official source
- Security measure

---

### What Gets Installed

#### Docker CE Package
```
docker-ce (Docker Engine)
├── containerd.io (Container runtime)
├── docker-ce-cli (Command-line interface)
├── docker-ce-rootless-extras (Optional)
└── Dependencies (libraries, tools)
```

#### Docker Compose Plugin
```
docker-compose-plugin
├── Provides: docker compose command
├── Multi-container orchestration
└── YAML-based configuration
```

---

### Step 6: Verify Installation

```bash
# Check Docker version
docker --version
```

**Expected output:**
```
Docker version 24.0.7, build afdd53b
```

---

```bash
# Check Docker Compose version
docker compose version
```

**Expected output:**
```
Docker Compose version v2.23.0
```

**Note:** Modern syntax is `docker compose` (plugin), not `docker-compose` (standalone)

---

### Step 7: Start Docker Service

```bash
sudo systemctl start docker
```

**What it does:**
- Starts Docker daemon (dockerd)
- Initializes container runtime
- Makes Docker available for use

**No output expected** (silent success)

---

### Step 8: Enable Docker Service

```bash
sudo systemctl enable docker
```

**Expected output:**
```
Created symlink from /etc/systemd/system/multi-user.target.wants/docker.service to /usr/lib/systemd/system/docker.service.
```

**What it does:**
- Service starts automatically on boot
- Ensures Docker available after reboot
- Creates systemd symlink

---

### Step 9: Check Docker Service Status

```bash
sudo systemctl status docker
```

**Expected output:**
```
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2023-12-26 12:00:00 UTC; 2min ago
     Docs: https://docs.docker.com
 Main PID: 12345 (dockerd)
    Tasks: 8
   Memory: 45.2M
   CGroup: /system.slice/docker.service
           └─12345 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

Dec 26 12:00:00 stapp03 dockerd[12345]: time="2023-12-26T12:00:00Z" level=info msg="Starting up"
Dec 26 12:00:00 stapp03 systemd[1]: Started Docker Application Container Engine.
```

**Verify:**
-  `Loaded: loaded` - Service file found
-  `enabled` - Will start on boot
-  `Active: active (running)` - Currently running
-  Green dot (●) - Healthy status

---

### Step 10: Test Docker Functionality (Optional)

```bash
# Run test container
sudo docker run hello-world
```

**Expected output:**
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:4f53e2564790c8e7856ec08e384732aa38dc43c52f02952483e3f003afbf23db
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

**Verify:**
- Image pulled successfully
- Container ran
- Success message displayed
- Docker fully functional

---

### Step 11: Check Running Containers

```bash
sudo docker ps
```

**Expected output (empty):**
```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

**No containers running (normal after hello-world test)**

---

### Step 12: Check Docker Images

```bash
sudo docker images
```

**Expected output:**
```
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
hello-world   latest    9c7a54a9a43c   6 months ago   13.3kB
```

**Shows downloaded images**

---

## 📊 Complete Workflow

```
1. SSH to App Server 3
   ↓
2. Install yum-utils (repository manager)
   ↓
3. Add Docker CE repository
   ↓
4. Verify repository added
   ↓
5. Install docker-ce and docker-compose-plugin
   ↓
6. Accept GPG key (if prompted)
   ↓
7. Verify installation (versions)
   ↓
8. Start Docker service
   ↓
9. Enable Docker service (auto-start)
   ↓
10. Check service status
   ↓
11. Test Docker functionality
   ↓
Docker installed and running
```

---

## Verification Checklist

- [ ] SSH access to App Server 3
- [ ] yum-utils installed
- [ ] Docker CE repository added
- [ ] Repository visible in repolist
- [ ] docker-ce package installed
- [ ] docker-compose-plugin installed
- [ ] Docker version command works
- [ ] Docker Compose version command works
- [ ] Docker service started
- [ ] Docker service enabled
- [ ] Service status shows "active (running)"
- [ ] hello-world container runs successfully

---

## 🔗 Related Commands

```bash
# Repository management
sudo yum repolist                    # List repositories
sudo yum repolist all                # All repos (enabled/disabled)
cat /etc/yum.repos.d/docker-ce.repo  # View Docker repo config
sudo yum clean all                   # Clean package cache

# Package management
sudo yum list docker-ce              # List available versions
sudo yum info docker-ce              # Package information
sudo yum update docker-ce            # Update Docker
sudo yum remove docker-ce            # Remove Docker

# Service management
sudo systemctl start docker          # Start service
sudo systemctl stop docker           # Stop service
sudo systemctl restart docker        # Restart service
sudo systemctl status docker         # Check status
sudo systemctl enable docker         # Enable on boot
sudo systemctl disable docker        # Disable on boot
sudo systemctl is-active docker      # Check if active
sudo systemctl is-enabled docker     # Check if enabled

# Docker commands
docker --version                     # Docker version
docker compose version               # Compose version
docker info                          # System information
docker version                       # Detailed version info
sudo docker ps                       # Running containers
sudo docker ps -a                    # All containers
sudo docker images                   # List images
sudo docker system df                # Disk usage
```

---

## Troubleshooting

### Issue: yum-config-manager not found

**Error:**
```
bash: yum-config-manager: command not found
```

**Solution:**
```bash
sudo yum install -y yum-utils
```

---

### Issue: docker-ce package not available

**Error:**
```
No package docker-ce available.
Error: Nothing to do
```

**Cause:** Docker repository not added

**Solution:**
```bash
# Add repository
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Verify repository
yum repolist | grep docker

# Try installation again
sudo yum install -y docker-ce docker-compose-plugin
```

---

### Issue: GPG key verification failed

**Error:**
```
GPG key retrieval failed: [Errno 14] curl#60
```

**Solution:**
```bash
# Import GPG key manually
sudo rpm --import https://download.docker.com/linux/centos/gpg

# Try installation again
sudo yum install -y docker-ce docker-compose-plugin
```

---

### Issue: Service fails to start

**Error:**
```
Job for docker.service failed because the control process exited with error code.
```

**Check logs:**
```bash
sudo journalctl -xe -u docker
```

**Common causes and solutions:**

**1. Port conflict:**
```bash
# Check what's using Docker's ports
sudo netstat -tulpn | grep -E '2375|2376'
```

**2. SELinux issues:**
```bash
# Check SELinux status
getenforce

# If enforcing, try permissive mode
sudo setenforce 0
sudo systemctl start docker
```

**3. Missing dependencies:**
```bash
# Reinstall with dependencies
sudo yum reinstall -y docker-ce containerd.io
```

---

### Issue: Permission denied accessing Docker

**Error:**
```
Got permission denied while trying to connect to the Docker daemon socket
```

**Solution:**
```bash
# Run with sudo
sudo docker ps

# Or add user to docker group (logout required)
sudo usermod -aG docker banner
# Logout and login again
```

---

## 💡 Best Practices

### 1. Always Use Official Repository

```bash
# Official Docker repository
https://download.docker.com/linux/centos/docker-ce.repo

# Don't use unofficial sources
```

---

### 2. Enable Service for Production

```bash
# Always enable for production servers
sudo systemctl enable docker

# Ensures Docker starts after reboot
# Critical for containerized applications
```

---

### 3. Regular Updates

```bash
# Check for updates
sudo yum check-update docker-ce

# Update Docker
sudo yum update docker-ce

# Restart service after update
sudo systemctl restart docker
```

---

### 4. Monitor Service Status

```bash
# Check regularly
sudo systemctl status docker

# View logs
sudo journalctl -u docker -f

# Check resource usage
docker system df
```

---

### 5. Security Considerations

```bash
# Don't run Docker as root user
# Add users to docker group instead
sudo usermod -aG docker username

# Use Docker Content Trust
export DOCKER_CONTENT_TRUST=1

# Regular security updates
sudo yum update
```

---

## 📚 Understanding Docker Architecture

### Docker Components

```
Docker Platform
├── Docker Engine (dockerd)
│   ├── REST API
│   ├── Docker daemon
│   └── Containerd
├── Docker CLI (docker)
│   ├── Command interface
│   └── Communicates with daemon
└── Docker Compose
    ├── Multi-container apps
    └── YAML configuration
```

---

### Docker vs Virtual Machines

| Aspect | Docker Containers | Virtual Machines |
|--------|-------------------|------------------|
| **Startup** | Seconds | Minutes |
| **Size** | MBs | GBs |
| **Performance** | Native | Overhead |
| **Isolation** | Process-level | Hardware-level |
| **Resource** | Shared kernel | Full OS per VM |

---

## 🎯 Docker Compose Plugin vs Standalone

### Old Way (Standalone)
```bash
# Installed separately
sudo curl -L "https://github.com/docker/compose/releases/download/..." -o /usr/local/bin/docker-compose

# Command: docker-compose (with hyphen)
docker-compose up
```

---

### New Way (Plugin)
```bash
# Installed via package manager
sudo yum install docker-compose-plugin

# Command: docker compose (space, no hyphen)
docker compose up
```

**Benefits of plugin:**
- Integrated with Docker CLI
- Consistent versioning
- Easier updates
- Official support

---

## 📖 Next Steps After Installation

### 1. Learn Basic Docker Commands

```bash
# Pull an image
sudo docker pull nginx

# Run a container
sudo docker run -d -p 80:80 nginx

# List containers
sudo docker ps

# Stop container
sudo docker stop <container-id>
```

---

### 2. Create Docker Compose File

```yaml
# docker-compose.yml
version: '3'
services:
  web:
    image: nginx
    ports:
      - "80:80"
```

```bash
# Start services
sudo docker compose up -d
```

---

### 3. Build Custom Images

```dockerfile
# Dockerfile
FROM centos:7
RUN yum install -y httpd
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
```

```bash
# Build image
sudo docker build -t myapp .
```

---

## 🎯 Key Takeaways

1. **yum-utils required** for repository management
2. **Docker repository** must be added (not in default repos)
3. **docker-ce** is the Docker engine
4. **docker-compose-plugin** provides compose functionality
5. **Start service** with systemctl start
6. **Enable service** for auto-start on boot
7. **Verify status** shows "active (running)"
8. **Test with hello-world** to confirm functionality

---

**Day 35 Complete!** 🐳✨

**Remember:** Docker enables containerization - consistent, portable, efficient application deployment!