# Day 41: Write a Docker File

## Task Overview
Create a Dockerfile that builds a custom Ubuntu-based image with Apache2 web server configured to listen on port 3000.

**Requirements:**
- Base image: Ubuntu 24.04
- Software: Apache2
- Port: 3000
- Location: `/opt/docker/Dockerfile`
- Server: App Server 3

---

## 🐳 What is a Dockerfile?

**Dockerfile = Text file with instructions to build a Docker image**

**Purpose:**
- Automate image creation
- Reproducible builds
- Version controlled
- Documented process
- Share with team

**Dockerfile vs docker commit:**

| Aspect | Dockerfile | docker commit |
|--------|------------|---------------|
| **Reproducibility** | Fully reproducible | ❌ Manual, not reproducible |
| **Documentation** | Self-documenting | ❌ No documentation |
| **Version Control** | Git-friendly | ❌ Binary image |
| **Best Practice** | Production-ready | ⚠️ Testing only |
| **Optimization** | Layered, efficient | ⚠️ May be bloated |

---

## 📝 Dockerfile Instructions

### Core Instructions

| Instruction | Purpose | Example |
|-------------|---------|---------|
| `FROM` | Base image | `FROM ubuntu:24.04` |
| `RUN` | Execute commands | `RUN apt-get update` |
| `CMD` | Default command | `CMD ["nginx"]` |
| `EXPOSE` | Document ports | `EXPOSE 80` |
| `COPY` | Copy files | `COPY . /app` |
| `ADD` | Copy + extract | `ADD file.tar.gz /` |
| `WORKDIR` | Set directory | `WORKDIR /app` |
| `ENV` | Set variables | `ENV PATH=/usr/bin` |
| `USER` | Set user | `USER nobody` |
| `ENTRYPOINT` | Fixed command | `ENTRYPOINT ["python"]` |

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 3 | stapp03.stratos.xfusioncorp.com | 172.16.238.12 | banner | BigGr33n |

**File Details:**
- Location: `/opt/docker/Dockerfile`
- Base: Ubuntu 24.04
- Service: Apache2
- Port: 3000

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 3

```bash
ssh banner@stapp03.stratos.xfusioncorp.com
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

### Step 2: Switch to Root User

```bash
sudo su -
# Password: BigGr33n
```

**Expected prompt:**
```
[root@stapp03 ~]#
```

**Why root:**
- Create directories in /opt
- Build Docker images
- Proper permissions

---

### Step 3: Create Required Directory

```bash
mkdir -p /opt/docker
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `mkdir` | Create directory |
| `-p` | Create parent directories |
| `/opt/docker` | Target directory |

**Verify:**
```bash
ls -ld /opt/docker
```

**Expected:**
```
drwxr-xr-x 2 root root 4096 Dec 26 12:00 /opt/docker
```

---

### Step 4: Navigate to Directory

```bash
cd /opt/docker
```

**Verify:**
```bash
pwd
```

**Expected:**
```
/opt/docker
```

---

### Step 5: Create Dockerfile

```bash
vi Dockerfile
```

**Alternative editors:**
```bash
vim Dockerfile    # Enhanced vi
nano Dockerfile   # Easier for beginners
```

**vi Quick Reference:**
- `i` - Insert mode (start typing)
- `Esc` - Command mode
- `:w` - Save
- `:q` - Quit
- `:wq` - Save and quit
- `:q!` - Quit without saving

---

### Step 6: Write Dockerfile Content

**Press `i` to enter insert mode, then type:**

```dockerfile
FROM ubuntu:24.04

# Update package list and install Apache2
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Configure Apache to listen on port 3000
RUN sed -i 's/Listen 80/Listen 3000/' /etc/apache2/ports.conf && \
    sed -i 's/<VirtualHost \*:80>/<VirtualHost *:3000>/' /etc/apache2/sites-available/000-default.conf

# Expose port 3000
EXPOSE 3000

# Start Apache in foreground
CMD ["apachectl", "-D", "FOREGROUND"]
```

---

### Dockerfile Line-by-Line Explanation

#### Line 1: Base Image

```dockerfile
FROM ubuntu:24.04
```

**Purpose:**
- Sets base image
- Every Dockerfile starts with FROM
- Specifies Ubuntu version 24.04

**Syntax:**
```
FROM image:tag
FROM ubuntu:24.04
     │      │
     │      └─ Specific version
     └─ Image name
```

---

#### Line 2-6: Install Apache2

```dockerfile
# Update package list and install Apache2
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

**Command breakdown:**

| Command | Purpose |
|---------|---------|
| `apt-get update` | Refresh package lists |
| `apt-get install -y apache2` | Install Apache |
| `apt-get clean` | Remove cached packages |
| `rm -rf /var/lib/apt/lists/*` | Remove package lists |

**Why `&&`:**
- Chains commands together
- Single RUN instruction = Single layer
- More efficient

**Why `\`:**
- Line continuation
- Improves readability
- Must be at end of line

---

#### Understanding RUN Layers

**Bad practice (multiple layers):**
```dockerfile
RUN apt-get update
RUN apt-get install -y apache2
RUN apt-get clean
```

**Good practice (single layer):**
```dockerfile
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean
```

**Result:**
```
Bad:  3 layers (larger image)
Good: 1 layer (smaller image)
```

---

#### Line 7-9: Configure Apache Port

```dockerfile
# Configure Apache to listen on port 3000
RUN sed -i 's/Listen 80/Listen 3000/' /etc/apache2/ports.conf && \
    sed -i 's/<VirtualHost \*:80>/<VirtualHost *:3000>/' /etc/apache2/sites-available/000-default.conf
```

**What it does:**
1. Changes listening port in ports.conf
2. Changes VirtualHost port in default site
3. Both changes in single layer

**Same commands as Day 40, but in Dockerfile!**

---

#### Line 10-11: Expose Port

```dockerfile
# Expose port 3000
EXPOSE 3000
```

**Purpose:**
- Documents which port container uses
- Metadata for users
- Used by `-P` flag in docker run

**Note:** EXPOSE doesn't publish port!
```bash
# Still need -p flag to publish
docker run -p 3000:3000 image
```

---

#### Line 12-14: Start Apache

```dockerfile
# Start Apache in foreground
CMD ["apachectl", "-D", "FOREGROUND"]
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `CMD` | Default command when container starts |
| `apachectl` | Apache control utility |
| `-D` | Define variable |
| `FOREGROUND` | Run in foreground (not daemon) |

**Why foreground:**
- Docker needs process in foreground
- If process exits, container stops
- Background processes = container exits immediately

---

### Understanding CMD vs ENTRYPOINT

#### CMD (Can be overridden)

```dockerfile
CMD ["apachectl", "-D", "FOREGROUND"]
```

**Usage:**
```bash
# Uses CMD
docker run image

# Overrides CMD
docker run image /bin/bash
```

---

#### ENTRYPOINT (Fixed command)

```dockerfile
ENTRYPOINT ["apachectl"]
CMD ["-D", "FOREGROUND"]
```

**Usage:**
```bash
# Runs: apachectl -D FOREGROUND
docker run image

# Runs: apachectl -k restart
docker run image -k restart
```

---

### Step 7: Save and Exit

**In vi/vim:**
1. Press `Esc`
2. Type `:wq`
3. Press `Enter`

**Breakdown:**
- `:` - Command mode
- `w` - Write (save)
- `q` - Quit

**Alternative:**
- `:x` - Save and exit (if changed)
- `:wq!` - Force save and exit
- `ZZ` - Save and exit (Shift+Z twice)

---

### Step 8: Verify Dockerfile

```bash
cat Dockerfile
```

**Expected output:**
```dockerfile
FROM ubuntu:24.04

# Update package list and install Apache2
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Configure Apache to listen on port 3000
RUN sed -i 's/Listen 80/Listen 3000/' /etc/apache2/ports.conf && \
    sed -i 's/<VirtualHost \*:80>/<VirtualHost *:3000>/' /etc/apache2/sites-available/000-default.conf

# Expose port 3000
EXPOSE 3000

# Start Apache in foreground
CMD ["apachectl", "-D", "FOREGROUND"]
```

**Verify:**
- All lines present
- No typos
- Proper indentation
- Comments included

---

### Step 9: Check File Permissions

```bash
ls -lh /opt/docker/Dockerfile
```

**Expected:**
```
-rw-r--r-- 1 root root 512 Dec 26 12:00 /opt/docker/Dockerfile
```

**Verify:**
- File exists
- Readable by all
- Owned by root

---

### Step 10: Build Docker Image

```bash
docker build -t custom-apache:v1 /opt/docker/
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker build` | Build image from Dockerfile |
| `-t` | Tag (name) for image |
| `custom-apache:v1` | Image name and tag |
| `/opt/docker/` | Build context (Dockerfile location) |

**Expected output:**
```
Sending build context to Docker daemon  2.048kB
Step 1/5 : FROM ubuntu:24.04
24.04: Pulling from library/ubuntu
...
Successfully built abc123def456
Successfully tagged custom-apache:v1
```

---

### Understanding Build Process

```
Step 1/5 : FROM ubuntu:24.04
 ---> Pulling base image
Step 2/5 : RUN apt-get update...
 ---> Running in temporary container
 ---> Creating new layer
Step 3/5 : RUN sed -i...
 ---> Running in temporary container
 ---> Creating new layer
Step 4/5 : EXPOSE 3000
 ---> Metadata added
Step 5/5 : CMD ["apachectl"...]
 ---> Metadata added
Successfully built abc123def456
```

---

### Build Output Breakdown

```
Sending build context to Docker daemon  2.048kB
│
└─ All files in build context sent to daemon

Step 1/5 : FROM ubuntu:24.04
│
└─ Pull/use base image

---> abc123def456
│
└─ Image ID after this step

Successfully built abc123def456
│
└─ Final image ID

Successfully tagged custom-apache:v1
│
└─ Tag applied to image
```

---

### Step 11: Verify Image Built

```bash
docker images
```

**Expected output:**
```
REPOSITORY       TAG       IMAGE ID       CREATED          SIZE
custom-apache    v1        abc123def456   30 seconds ago   250MB
ubuntu           24.04     xyz789abc123   2 weeks ago      77.8MB
```

**Verify:**
- custom-apache:v1 present
- Recent CREATED timestamp
- Reasonable SIZE (~250MB)

---

### Step 12: Test the Image (Optional)

#### Run Container

```bash
docker run -d -p 3000:3000 --name test-apache custom-apache:v1
```

**Command breakdown:**

| Flag | Purpose |
|------|---------|
| `-d` | Detached (background) |
| `-p 3000:3000` | Port mapping (host:container) |
| `--name test-apache` | Container name |
| `custom-apache:v1` | Image to use |

---

#### Verify Container Running

```bash
docker ps
```

**Expected:**
```
CONTAINER ID   IMAGE              COMMAND                  PORTS                    NAMES
abc123def456   custom-apache:v1   "apachectl -D FOREGR…"   0.0.0.0:3000->3000/tcp   test-apache
```

---

#### Test Apache Response

```bash
curl http://localhost:3000
```

**Expected:**
```html
<!DOCTYPE html>
<html>
<head>
<title>Apache2 Ubuntu Default Page</title>
...
<h1>It works!</h1>
...
</html>
```

**Or:**
```bash
# Just check headers
curl -I http://localhost:3000

# Expected:
# HTTP/1.1 200 OK
# Server: Apache/2.4.52 (Ubuntu)
```

---

#### Check Container Logs

```bash
docker logs test-apache
```

**Expected:**
```
AH00558: apache2: Could not reliably determine...
[core:notice] [pid 1] AH00094: Command line: 'apachectl -D FOREGROUND'
```

---

#### Cleanup Test Container

```bash
# Stop container
docker stop test-apache

# Remove container
docker rm test-apache

# Verify removed
docker ps -a | grep test-apache
# Should return nothing
```

---

## 📊 Complete Workflow

```
1. SSH to App Server 3
   ↓
2. Switch to root user
   ↓
3. Create /opt/docker directory
   ↓
4. Navigate to directory
   ↓
5. Create Dockerfile (vi/nano)
   ↓
6. Write Dockerfile content
   ↓
7. Save and exit
   ↓
8. Verify Dockerfile contents
   ↓
9. Check file permissions
   ↓
10. Build Docker image
   ↓
11. Verify image created
   ↓
12. Test image (optional)
   ↓
Dockerfile created and tested
```

---

## Verification Checklist

- [ ] SSH access to App Server 3
- [ ] Switched to root user
- [ ] Directory /opt/docker created
- [ ] Navigated to /opt/docker
- [ ] Dockerfile created
- [ ] FROM ubuntu:24.04 present
- [ ] RUN apt-get commands present
- [ ] RUN sed commands present
- [ ] EXPOSE 3000 present
- [ ] CMD apachectl present
- [ ] File saved successfully
- [ ] Dockerfile verified with cat
- [ ] Build successful (optional)
- [ ] Image in docker images (optional)
- [ ] Test successful (optional)

---

## 🔗 Related Commands

```bash
# Build commands
docker build -t name:tag .               # Build from current dir
docker build -t name:tag path            # Build from path
docker build --no-cache -t name:tag .    # Build without cache
docker build -f Dockerfile.dev -t name . # Use specific Dockerfile

# Image management
docker images                            # List images
docker rmi image:tag                     # Remove image
docker image inspect image:tag           # Image details
docker history image:tag                 # Image layers

# Run commands
docker run -d -p 8080:80 image           # Run with port mapping
docker run -it image /bin/bash           # Interactive shell
docker run --name mycontainer image      # Named container
docker run -v /host:/container image     # Volume mount

# Container management
docker ps                                # Running containers
docker ps -a                             # All containers
docker logs container                    # View logs
docker exec -it container bash           # Access container
```

---

## 🛠️ Troubleshooting

### Issue: Dockerfile syntax error

**Error:**
```
Dockerfile parse error line 5: unknown instruction: RU
```

**Cause:** Typo in instruction

**Solution:**
```bash
# Check for typos
cat Dockerfile

# Common typos:
RU → RUN
FRO → FROM
EXPOSE → EXPOS
```

---

### Issue: Build fails at RUN step

**Error:**
```
E: Unable to locate package apache2
```

**Cause:** apt-get update not run

**Solution:**
```dockerfile
# Ensure update before install
RUN apt-get update && \
    apt-get install -y apache2
```

---

### Issue: Container exits immediately

**Error:**
Container starts then exits

**Cause:** Process not in foreground

**Solution:**
```dockerfile
# ✅ Correct - foreground
CMD ["apachectl", "-D", "FOREGROUND"]

# ❌ Wrong - background
CMD ["service", "apache2", "start"]
```

---

### Issue: Port not accessible

**Error:**
```
curl: (7) Failed to connect to localhost port 3000
```

**Solution:**
```bash
# Check port mapping
docker ps
# Verify: 0.0.0.0:3000->3000/tcp

# If wrong, remove and rerun
docker rm -f container
docker run -p 3000:3000 image
```

---

### Issue: Build context too large

**Error:**
```
Sending build context to Docker daemon  1.5GB
```

**Solution:**
```bash
# Create .dockerignore
cat > /opt/docker/.dockerignore <<EOF
*.log
tmp/
.git/
EOF

# Rebuild
docker build -t image .
```

---

## 💡 Best Practices

### 1. Use Specific Base Image Tags

```dockerfile
# ✅ Good - specific version
FROM ubuntu:24.04

# ⚠️ Avoid - latest tag
FROM ubuntu:latest
```

---

### 2. Minimize Layers

```dockerfile
# ✅ Good - single layer
RUN apt-get update && \
    apt-get install -y package1 package2 && \
    apt-get clean

# ❌ Bad - multiple layers
RUN apt-get update
RUN apt-get install -y package1
RUN apt-get install -y package2
```

---

### 3. Clean Up in Same Layer

```dockerfile
# ✅ Good - clean in same RUN
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# ❌ Bad - clean in separate layer
RUN apt-get update && apt-get install -y apache2
RUN apt-get clean
```

---

### 4. Order Instructions by Change Frequency

```dockerfile
# FROM - rarely changes
FROM ubuntu:24.04

# RUN - changes occasionally
RUN apt-get update && apt-get install -y apache2

# COPY - changes frequently
COPY app.py /app/

# CMD - rarely changes
CMD ["python", "/app/app.py"]
```

---

### 5. Use .dockerignore

```bash
# Create .dockerignore
cat > .dockerignore <<EOF
.git
*.log
tmp/
*.md
EOF
```

**Benefits:**
- Smaller build context
- Faster builds
- No sensitive data in image

---

## 📚 Dockerfile Best Practices Reference

### Multi-line Commands

```dockerfile
# Good readability
RUN apt-get update && \
    apt-get install -y \
        package1 \
        package2 \
        package3 && \
    apt-get clean

# Also good
RUN set -ex && \
    apt-get update && \
    apt-get install -y apache2
```

---

### ARG vs ENV

```dockerfile
# ARG - build time only
ARG VERSION=1.0
RUN echo "Building version $VERSION"

# ENV - runtime variable
ENV APP_HOME=/app
WORKDIR $APP_HOME
```

---

### USER Instruction

```dockerfile
# Run as non-root user
RUN useradd -m appuser
USER appuser

# Better security
CMD ["./app"]
```

---

### HEALTHCHECK

```dockerfile
# Add health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/ || exit 1
```

---

## 🎯 Complete Dockerfile Example

```dockerfile
# Multi-stage build example
FROM ubuntu:24.04 AS builder

# Install dependencies
RUN apt-get update && \
    apt-get install -y \
        apache2 \
        curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Configure Apache
RUN sed -i 's/Listen 80/Listen 3000/' /etc/apache2/ports.conf && \
    sed -i 's/<VirtualHost \*:80>/<VirtualHost *:3000>/' /etc/apache2/sites-available/000-default.conf

# Add custom content
COPY index.html /var/www/html/

# Set working directory
WORKDIR /var/www/html

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/ || exit 1

# Start Apache
CMD ["apachectl", "-D", "FOREGROUND"]
```

---

## 🎯 Key Takeaways

1. **Dockerfile** automates image creation
2. **FROM** defines base image
3. **RUN** executes build commands
4. **CMD** sets default container command
5. **EXPOSE** documents ports (metadata)
6. **Minimize layers** for efficiency
7. **Clean up in same layer** to reduce size
8. **Foreground process** keeps container running
9. **Specific tags** better than :latest
10. **Test locally** before committing

---

**Day 41 Complete!** 🐳✨

**Remember:** Dockerfiles are the best practice for building images - they're reproducible, documented, and perfect for CI/CD pipelines!