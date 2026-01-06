# Day 47: Docker Python App

## Task Overview
Dockerize a Python application and deploy it as a container with proper port mapping.

**Requirements:**
- Create Dockerfile in `/python_app/`
- Use Python base image
- Install dependencies from `requirements.txt`
- Expose port 8086
- Run `server.py` script
- Build image: `nautilus/python-app`
- Create container: `pythonapp_nautilus`
- Port mapping: Host 8097 → Container 8086
- Server: App Server 3

---

## 🐍 Understanding Python App Dockerization

### What We're Building

```
Python Application
    ↓
Dockerfile (build instructions)
    ↓
Docker Image (nautilus/python-app)
    ↓
Container (pythonapp_nautilus)
    ↓
Accessible on port 8097
```

---

## Application Structure

```
/python_app/
├── Dockerfile           # To be created
└── src/
    ├── requirements.txt # Already exists
    └── server.py        # Already exists
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 3 | stapp03 | 172.16.238.12 | banner | BigGr33n |

**Application Details:**
- Source directory: `/python_app/src/`
- Dockerfile location: `/python_app/Dockerfile`
- Image name: `nautilus/python-app`
- Container name: `pythonapp_nautilus`
- Container port: `8086`
- Host port: `8097`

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

### Step 2: Switch to Root

```bash
sudo su -
# Password: BigGr33n
```

**Expected prompt:**
```
[root@stapp03 ~]#
```

---

### Step 3: Verify Docker Running

```bash
systemctl status docker
```

**If not running:**
```bash
systemctl start docker
systemctl enable docker
```

---

### Step 4: Navigate to Application Directory

```bash
cd /python_app
```

**Verify:**
```bash
pwd
```

**Expected:**
```
/python_app
```

---

### Step 5: Examine Existing Files

```bash
ls -la
```

**Expected structure:**
```
drwxr-xr-x 3 root root 4096 Dec 26 12:00 .
drwxr-xr-x 1 root root 4096 Dec 26 11:00 ..
drwxr-xr-x 2 root root 4096 Dec 26 12:00 src
```

---

```bash
ls -la src/
```

**Expected:**
```
-rw-r--r-- 1 root root  123 Dec 26 12:00 requirements.txt
-rw-r--r-- 1 root root  456 Dec 26 12:00 server.py
```

---

### Step 6: Check Application Files

```bash
# View requirements.txt
cat src/requirements.txt
```

**Example content:**
```
Flask==2.3.0
Werkzeug==2.3.0
```

---

```bash
# View server.py
cat src/server.py
```

**Example content:**
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Welcome to Python App!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8086)
```

**Note port:** Application runs on `8086`

---

### Step 7: Create Dockerfile

```bash
vi Dockerfile
```

**Press `i` to enter insert mode, then type:**

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY src/requirements.txt .
COPY src/server.py .

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8086

CMD ["python", "server.py"]
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

## Understanding the Dockerfile

### Line-by-Line Breakdown

#### Line 1: Base Image

```dockerfile
FROM python:3.9-slim
```

**Purpose:** Sets Python base image

**Options:**

| Image | Size | Use |
|-------|------|-----|
| `python:3.9-slim` | ~120MB | Recommended (minimal) |
| `python:3.9` | ~900MB | Full version (larger) |
| `python:3.9-alpine` | ~50MB | Smallest (may have issues) |
| `python:3.11-slim` | ~130MB | Latest Python 3.11 |

**Why slim:** Balance of size and functionality

---

#### Line 2: Working Directory

```dockerfile
WORKDIR /app
```

**Purpose:**
- Sets current directory in container
- Creates `/app` if doesn't exist
- All subsequent commands run from here

**Without WORKDIR:**
```dockerfile
RUN cd /app          # Changes directory temporarily
COPY file /app/      # Need to specify full path each time
```

**With WORKDIR:**
```dockerfile
WORKDIR /app         # Set once
COPY file .          # Copies to /app
RUN command          # Runs in /app
```

---

#### Line 3-4: Copy Files

```dockerfile
COPY src/requirements.txt .
COPY src/server.py .
```

**Syntax:**
```
COPY source destination
COPY src/requirements.txt .
     │                    │
     │                    └─ Destination (. = /app)
     └─ Source (relative to build context)
```

**Why two COPY commands:**
```dockerfile
# Better practice: Copy requirements first
COPY src/requirements.txt .
RUN pip install -r requirements.txt
COPY src/server.py .

# Docker caches layers
# If server.py changes, doesn't reinstall dependencies
```

---

#### Alternative: Copy Everything

```dockerfile
# Copy entire src directory
COPY src/ .

# Or
COPY src/* .
```

**Both work, but separate COPY is better for caching**

---

#### Line 5: Install Dependencies

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `pip install` | Install Python packages |
| `--no-cache-dir` | Don't cache downloaded packages |
| `-r requirements.txt` | Install from requirements file |

**Why --no-cache-dir:**
- Reduces image size
- No need for cache in container
- Saves ~100MB

---

#### Line 6: Expose Port

```dockerfile
EXPOSE 8086
```

**Purpose:**
- Documents which port app uses
- Metadata for users
- Used by `-P` flag

**Important:** EXPOSE doesn't publish port!
```bash
# Still need -p flag
docker run -p 8097:8086 image
```

---

#### Line 7: Start Application

```dockerfile
CMD ["python", "server.py"]
```

**Format:** JSON array (exec form)

**Breakdown:**
```
CMD ["python", "server.py"]
     │        │
     │        └─ Script to run
     └─ Python interpreter
```

**Alternative formats:**
```dockerfile
# Shell form
CMD python server.py

# Exec form (recommended)
CMD ["python", "server.py"]

# With arguments
CMD ["python", "server.py", "--debug"]
```

---

### Step 8: Verify Dockerfile

```bash
cat Dockerfile
```

**Check for:**
- No typos
- Proper indentation
- Correct paths (src/requirements.txt)
- Port 8086 exposed
- CMD runs server.py

---

### Step 9: Build Docker Image

```bash
docker build -t nautilus/python-app .
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker build` | Build image from Dockerfile |
| `-t nautilus/python-app` | Tag with name |
| `.` | Build context (current directory) |

**Expected output:**
```
[+] Building 45.2s (10/10) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 203B
 => [internal] load .dockerignore
 => [internal] load metadata for docker.io/library/python:3.9-slim
 => [1/4] FROM docker.io/library/python:3.9-slim
 => [internal] load build context
 => => transferring context: 1.23kB
 => [2/4] WORKDIR /app
 => [3/4] COPY src/requirements.txt .
 => [4/4] COPY src/server.py .
 => [5/4] RUN pip install --no-cache-dir -r requirements.txt
 => exporting to image
 => => writing image sha256:abc123def456...
 => => naming to docker.io/library/nautilus/python-app
```

---

### Understanding Build Process

```
Step 1: Pull base image (python:3.9-slim)
    ↓
Step 2: Set WORKDIR to /app
    ↓
Step 3: Copy requirements.txt
    ↓
Step 4: Copy server.py
    ↓
Step 5: Install dependencies (pip install)
    ↓
Step 6: Add EXPOSE metadata
    ↓
Step 7: Set CMD
    ↓
Create final image
    ↓
Tag as nautilus/python-app
```

---

### Step 10: Verify Image Built

```bash
docker images
```

**Expected output:**
```
REPOSITORY            TAG       IMAGE ID       CREATED          SIZE
nautilus/python-app   latest    abc123def456   30 seconds ago   145MB
python                3.9-slim  def456ghi789   2 weeks ago      125MB
```

**Verify:**
- Repository: `nautilus/python-app`
- Tag: `latest`
- Recent CREATED timestamp
- Reasonable SIZE (~140-150MB)

---

### Step 11: Run Container

```bash
docker run -d --name pythonapp_nautilus -p 8097:8086 nautilus/python-app
```

**Command breakdown:**

| Flag | Value | Purpose |
|------|-------|---------|
| `-d` | - | Detached mode (background) |
| `--name` | `pythonapp_nautilus` | Container name |
| `-p` | `8097:8086` | Port mapping (host:container) |
| Image | `nautilus/python-app` | Image to use |

**Expected output:**
```
abc123def456789012345678901234567890123456789012345678901234
```

**This is the container ID**

---

### Understanding Port Mapping

```
Request → http://localhost:8097
              ↓
Host OS (App Server 3)
Port 8097
              ↓
Docker forwards to
              ↓
Container pythonapp_nautilus
Port 8086
              ↓
Python Flask app
Listening on 0.0.0.0:8086
              ↓
Response
```

---

### Step 12: Verify Container Running

```bash
docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE                 COMMAND               PORTS                    NAMES
abc123def456   nautilus/python-app   "python server.py"    0.0.0.0:8097->8086/tcp   pythonapp_nautilus
```

**Verify:**
- Container name: `pythonapp_nautilus`
- Image: `nautilus/python-app`
- Ports: `8097->8086`
- Status: `Up`

---

### Step 13: Check Container Logs

```bash
docker logs pythonapp_nautilus
```

**Expected output:**
```
 * Serving Flask app 'server'
 * Running on http://0.0.0.0:8086
 * Debug mode: off
WARNING: This is a development server.
```

**Verify:**
- No error messages
- Running on port 8086
- Server started successfully

---

### Step 14: Test Application

```bash
curl http://localhost:8097/
```

**Expected output:**
```
Welcome to Python App!
```

**Or whatever message server.py returns**

---

### Alternative Test Methods

```bash
# Test with headers
curl -I http://localhost:8097/

# Expected:
# HTTP/1.1 200 OK
# Server: Werkzeug/2.3.0 Python/3.9.x

# Test with IP
curl http://172.16.238.12:8097/

# Test with hostname
curl http://stapp03:8097/
```

---

### Step 15: Verify Port Listening

```bash
netstat -tulpn | grep 8097
```

**Expected:**
```
tcp6  0  0  :::8097  :::*  LISTEN  12345/docker-proxy
```

**Or using ss:**
```bash
ss -tulpn | grep 8097
```

---

## 📊 Complete Workflow

```
1. SSH to App Server 3
   ↓
2. Switch to root
   ↓
3. Verify Docker running
   ↓
4. Navigate to /python_app
   ↓
5. Check existing files (src/)
   ↓
6. View requirements.txt
   ↓
7. View server.py
   ↓
8. Create Dockerfile
   ↓
9. Add FROM, WORKDIR, COPY
   ↓
10. Add RUN, EXPOSE, CMD
   ↓
11. Save Dockerfile
   ↓
12. Build image (docker build)
   ↓
13. Verify image (docker images)
   ↓
14. Run container (docker run)
   ↓
15. Verify container (docker ps)
   ↓
16. Check logs
   ↓
17. Test with curl
   ↓
✅ Python app accessible on port 8097
```

---

## ✅ Verification Checklist

- [ ] SSH access to App Server 3
- [ ] Docker service running
- [ ] Located /python_app directory
- [ ] Verified src/requirements.txt exists
- [ ] Verified src/server.py exists
- [ ] Created Dockerfile in /python_app
- [ ] FROM python:3.9-slim
- [ ] WORKDIR /app
- [ ] COPY requirements.txt and server.py
- [ ] RUN pip install
- [ ] EXPOSE 8086
- [ ] CMD python server.py
- [ ] Built image nautilus/python-app
- [ ] Image visible in docker images
- [ ] Created container pythonapp_nautilus
- [ ] Port mapping 8097:8086
- [ ] Container running (docker ps)
- [ ] No errors in logs
- [ ] curl localhost:8097 works

---

## 🔗 Related Commands

```bash
# Build operations
docker build -t name .                   # Build with tag
docker build -t name:v1 .               # Build with version
docker build --no-cache -t name .       # Build without cache
docker build -f Dockerfile.dev -t name . # Specific Dockerfile

# Run operations
docker run -d -p host:container image    # Detached with port
docker run -d --name name image          # With name
docker run -it image bash                # Interactive shell
docker run -e VAR=value image            # With environment variable

# Container management
docker ps                                # Running containers
docker ps -a                             # All containers
docker logs container                    # View logs
docker logs -f container                 # Follow logs
docker exec -it container bash           # Access container
docker stop container                    # Stop container
docker start container                   # Start stopped
docker restart container                 # Restart container
docker rm container                      # Remove container

# Image management
docker images                            # List images
docker rmi image                         # Remove image
docker image inspect image               # Image details
docker history image                     # Image layers
```

---

## 🛠️ Troubleshooting

### Issue: Build fails - requirements.txt not found

**Error:**
```
COPY failed: stat /var/lib/docker/.../src/requirements.txt: no such file or directory
```

**Solution:**
```bash
# Verify file exists
ls -la src/requirements.txt

# Check path in Dockerfile
COPY src/requirements.txt .
```

---

### Issue: Build fails - pip install error

**Error:**
```
ERROR: Could not find a version that satisfies the requirement Flask==2.3.0
```

**Solution:**
```bash
# Update requirements.txt with valid versions
vi src/requirements.txt

# Or use flexible versions
Flask>=2.0.0
```

---

### Issue: Container exits immediately

**Check logs:**
```bash
docker logs pythonapp_nautilus
```

**Common causes:**

1. **Python script has errors**
```bash
# Check server.py syntax
python3 src/server.py
```

2. **Missing dependencies**
```bash
# Rebuild image
docker build -t nautilus/python-app .
```

---

### Issue: Port already in use

**Error:**
```
Error starting container: Bind for 0.0.0.0:8097 failed: port is already allocated
```

**Solution:**
```bash
# Check what's using port
netstat -tulpn | grep 8097

# Stop conflicting container
docker stop other-container

# Or use different port
docker run -p 8098:8086 nautilus/python-app
```

---

### Issue: Application not responding

**Check:**

1. **Container running?**
```bash
docker ps | grep pythonapp
```

2. **Port mapped correctly?**
```bash
docker ps
# Should show: 0.0.0.0:8097->8086/tcp
```

3. **Application listening?**
```bash
docker logs pythonapp_nautilus | grep "Running on"
```

4. **Firewall blocking?**
```bash
systemctl status firewalld
```

---

## 💡 Best Practices

### 1. Use Specific Python Version

```dockerfile
# ✅ Good
FROM python:3.9-slim

# ⚠️ Avoid
FROM python:latest
```

---

### 2. Leverage Build Cache

```dockerfile
# ✅ Good - dependencies installed first
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY server.py .

# ❌ Bad - everything copied first
COPY . .
RUN pip install -r requirements.txt
```

**Why:** If server.py changes, dependencies don't reinstall

---

### 3. Use --no-cache-dir

```dockerfile
# ✅ Good
RUN pip install --no-cache-dir -r requirements.txt

# ❌ Bad
RUN pip install -r requirements.txt
```

**Saves ~100MB**

---

### 4. Use JSON Array for CMD

```dockerfile
# ✅ Good - exec form
CMD ["python", "server.py"]

# ⚠️ Works but not ideal - shell form
CMD python server.py
```

---

### 5. Set WORKDIR

```dockerfile
# ✅ Good
WORKDIR /app
COPY requirements.txt .

# ❌ Bad
COPY requirements.txt /app/
RUN cd /app && pip install -r requirements.txt
```

---

## 🎯 Dockerfile Optimization

### Basic Dockerfile

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY src/requirements.txt .
COPY src/server.py .
RUN pip install --no-cache-dir -r requirements.txt
EXPOSE 8086
CMD ["python", "server.py"]
```

**Size:** ~145MB

---

### Optimized Dockerfile

```dockerfile
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Install dependencies first (better caching)
COPY src/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY src/server.py .

# Create non-root user
RUN useradd -m appuser && chown -R appuser /app
USER appuser

# Expose port
EXPOSE 8086

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8086/')"

# Start application
CMD ["python", "server.py"]
```

**Benefits:**
- Better caching
- Security (non-root)
- Health monitoring

---

## 🎯 Key Takeaways

1. **Dockerfile location:** `/python_app/Dockerfile`
2. **Copy from src/:** Files are in subdirectory
3. **Use slim images:** Balance size and functionality
4. **Install deps first:** Better layer caching
5. **--no-cache-dir:** Reduces image size
6. **EXPOSE documents:** Doesn't publish port
7. **CMD JSON format:** Exec form preferred
8. **Port mapping:** Host 8097 → Container 8086
9. **Container name:** Must be exact
10. **Test with curl:** Before finishing task

---

**Day 47 Complete!** 🐍✨

**Remember:** Structure your Dockerfile for optimal caching - install dependencies before copying application code!