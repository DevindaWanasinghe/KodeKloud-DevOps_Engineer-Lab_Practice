# Day 38: Pull Docker Image

## Task Overview
Pull a specific Docker image from Docker Hub and create an additional tag for it.

**Requirements:**
- Pull image: `busybox:musl`
- Re-tag as: `busybox:blog`
- Server: App Server 2
- Verify both tags exist

---

## 🐳 What is Docker Image Tagging?

**Docker Image = Read-only template for creating containers**

**Image Tag = Label/version identifier for an image**

**Key Concepts:**

| Term | Description | Example |
|------|-------------|---------|
| **Repository** | Image name | `busybox` |
| **Tag** | Version/variant | `musl`, `blog`, `latest` |
| **Full name** | repo:tag | `busybox:musl` |
| **Image ID** | Unique identifier | `sha256:abc123...` |

**Tag Structure:**
```
registry/repository:tag
docker.io/busybox:musl
   ↑        ↑       ↑
Registry  Repo    Tag
```

---

## Understanding Busybox

**Busybox = Swiss Army knife of Linux (minimal utilities)**

**Variants:**

| Tag | Base | Size | Use Case |
|-----|------|------|----------|
| `musl` | musl libc | ~1.5MB | Minimal Alpine-style |
| `glibc` | GNU libc | ~5MB | Standard Linux |
| `uclibc` | uClibc | ~1MB | Embedded systems |
| `latest` | glibc | ~5MB | Default |

**Why Busybox:**
- Ultra-lightweight
- Basic Unix utilities
- Testing/debugging containers
- Minimal base images

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 2 | stapp02 | 172.16.238.11 | steve | Am3ric@ |

**Image Details:**
- Source: `busybox:musl`
- New tag: `busybox:blog`
- Registry: Docker Hub (default)

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 2

```bash
ssh steve@stapp02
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

### Step 2: Switch to Root User

```bash
sudo su -
# Password: Am3ric@
```

**Expected prompt:**
```
[root@stapp02 ~]#
```

**Why root needed:**
- Docker daemon runs as root
- Socket permissions typically root-only
- Alternative: Add user to docker group

---

### Step 3: Verify Docker Service

```bash
systemctl status docker
```

**Expected output (running):**
```
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled)
   Active: active (running) since Thu 2023-12-26 12:00:00 UTC; 1h ago
     Docs: https://docs.docker.com
 Main PID: 12345 (dockerd)
    Tasks: 8
   Memory: 45.2M
   CGroup: /system.slice/docker.service
           └─12345 /usr/bin/dockerd
```

**Verify:**
-  `Active: active (running)`
-   Green dot (●)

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

### Step 4: Pull Busybox Image

```bash
docker pull busybox:musl
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker pull` | Download image from registry |
| `busybox` | Repository name |
| `:musl` | Specific tag/variant |

**Expected output:**
```
musl: Pulling from library/busybox
205dae5015e7: Pull complete
Digest: sha256:7b3ccabffc97de872a30dfd234fd972a66d247c8cfc69b0550f276481852627c
Status: Downloaded newer image for busybox:musl
docker.io/library/busybox:musl
```

**What happens:**
1. Contacts Docker Hub (docker.io)
2. Finds busybox repository
3. Downloads musl tag layers
4. Extracts and stores locally
5. Ready for use

---

### Understanding Pull Process

```
Docker Hub (Registry)
    ↓
Downloads image layers
    ↓
Layer 1: 205dae5015e7 (filesystem)
    ↓
Stores locally
    ↓
Image ready: busybox:musl
```

---

### Step 5: Verify Image Downloaded

```bash
docker images
```

**Expected output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
busybox      musl      7a3cc8df9fc1   2 weeks ago    1.43MB
```

**Column breakdown:**

| Column | Value | Meaning |
|--------|-------|---------|
| REPOSITORY | busybox | Image name |
| TAG | musl | Version/variant |
| IMAGE ID | 7a3cc8df9fc1 | Unique identifier |
| CREATED | 2 weeks ago | Build date |
| SIZE | 1.43MB | Image size |

---

### Alternative Verification

```bash
# Show only busybox images
docker images busybox

# Show with full image ID
docker images --no-trunc busybox

# Show digest
docker images --digests busybox
```

---

### Step 6: Create New Tag

```bash
docker tag busybox:musl busybox:blog
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker tag` | Create new tag |
| `busybox:musl` | Source image |
| `busybox:blog` | New tag name |

**Expected output:**
- **Silent success** (no output)
- Command completes without error

---

### Understanding Tagging

**What happens:**
```
Before:
busybox:musl → Image ID: 7a3cc8df9fc1

After tagging:
busybox:musl → Image ID: 7a3cc8df9fc1
busybox:blog → Image ID: 7a3cc8df9fc1
              (same image, different label)
```

**Key points:**
-  Same image ID
-  No data duplication
-  Just a new reference/pointer
-  Both tags usable

---

### Step 7: Verify Both Tags Exist

```bash
docker images busybox
```

**Expected output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
busybox      blog      7a3cc8df9fc1   2 weeks ago    1.43MB
busybox      musl      7a3cc8df9fc1   2 weeks ago    1.43MB
```

**Verify:**
-  Two entries shown
-  `busybox:musl` present
-  `busybox:blog` present
-  **Same IMAGE ID** (7a3cc8df9fc1)
-  Same SIZE (1.43MB)

---

### Additional Verification

```bash
# Count busybox images
docker images busybox | wc -l
# Expected: 3 (header + 2 images)
```

```bash
# Show all details
docker image inspect busybox:musl
docker image inspect busybox:blog
# Both should show identical details
```

```bash
# Compare image IDs
echo "musl: $(docker images busybox:musl -q)"
echo "blog: $(docker images busybox:blog -q)"
# Should show same ID
```

---

### Step 8: Test Images (Optional)

```bash
# Run with musl tag
docker run --rm busybox:musl echo "Testing musl tag"
```

**Expected:**
```
Testing musl tag
```

---

```bash
# Run with blog tag
docker run --rm busybox:blog echo "Testing blog tag"
```

**Expected:**
```
Testing blog tag
```

**Both work identically!**

---

### Step 9: Exit from Server

```bash
# Exit from root
exit

# Exit from App Server 2
exit
```

**Back to jump host**

---

## 📊 Complete Workflow

```
1. SSH to App Server 2
   ↓
2. Switch to root user
   ↓
3. Check Docker service status
   ↓
4. Start Docker (if needed)
   ↓
5. Pull busybox:musl image
   ↓
6. Verify image downloaded
   ↓
7. Create new tag (busybox:blog)
   ↓
8. Verify both tags exist
   ↓
9. Confirm same IMAGE ID
   ↓
10. Optional: Test both tags
   ↓
Image pulled and tagged successfully
```

---

##  Verification Checklist

- [ ] SSH access to App Server 2
- [ ] Switched to root user
- [ ] Docker service running
- [ ] busybox:musl image pulled
- [ ] Image visible in docker images
- [ ] busybox:blog tag created
- [ ] Both tags shown in docker images
- [ ] Same IMAGE ID for both tags
- [ ] Same SIZE for both tags
- [ ] Optional: Both tags work in docker run

---

## 🔗 Related Commands

```bash
# Pull images
docker pull image:tag                # Pull specific tag
docker pull image                    # Pull latest tag
docker pull registry/image:tag       # Pull from specific registry
docker pull --all-tags image         # Pull all tags

# List images
docker images                        # All images
docker images image                  # Specific image
docker images -q                     # Only IDs
docker images --no-trunc            # Full IDs
docker images --digests             # Show digests
docker images --format "{{.Repository}}:{{.Tag}}"  # Custom format

# Tagging
docker tag source:tag target:tag    # Create new tag
docker tag imageID target:tag       # Tag by ID

# Image inspection
docker image inspect image:tag      # Detailed info
docker image history image:tag      # Layer history
docker image ls                     # List (same as images)

# Remove images
docker rmi image:tag                # Remove tag
docker rmi imageID                  # Remove by ID
docker image rm image:tag           # Alternative syntax
docker image prune                  # Remove unused images
```

---

## 🛠️ Troubleshooting

### Issue: Cannot pull image

**Error:**
```
Error response from daemon: Get "https://registry-1.docker.io/v2/": dial tcp: lookup registry-1.docker.io: no such host
```

**Causes:**
- No internet connection
- DNS issues
- Firewall blocking

**Solutions:**
```bash
# Test connectivity
ping registry-1.docker.io

# Check DNS
nslookup registry-1.docker.io

# Check Docker service
systemctl status docker

# Restart Docker
systemctl restart docker
```

---

### Issue: Tag already exists

**Behavior:**
- Docker tag overwrites existing tags
- No warning or error

**Check before tagging:**
```bash
docker images busybox:blog
```

**If exists, it will be overwritten**

---

### Issue: Permission denied

**Error:**
```
Got permission denied while trying to connect to the Docker daemon socket
```

**Solutions:**
```bash
# Use sudo
sudo docker pull busybox:musl

# Or switch to root
sudo su -

# Or add user to docker group
sudo usermod -aG docker steve
# Logout and login for changes to take effect
```

---

### Issue: Wrong tag name

**Error:**
```
Error: No such image: busybox:wrong
```

**Solution:**
```bash
# List available tags online
# Visit: https://hub.docker.com/_/busybox/tags

# Or check local images
docker images busybox

# Use correct tag
docker pull busybox:musl
```

---

### Issue: Disk space full

**Error:**
```
Error response from daemon: write /var/lib/docker/...: no space left on device
```

**Solution:**
```bash
# Check disk space
df -h /var/lib/docker

# Remove unused images
docker image prune

# Remove all unused data
docker system prune -a
```

---

## 💡 Best Practices

### 1. Always Use Specific Tags

```bash
# ✅ Good - specific version
docker pull busybox:musl

# ⚠️ Avoid - latest tag
docker pull busybox:latest
# Can change unexpectedly
```

---

### 2. Verify Image After Pull

```bash
# Pull image
docker pull busybox:musl

# Verify immediately
docker images busybox:musl

# Check size is reasonable
# Expected: ~1-2MB for busybox:musl
```

---

### 3. Use Meaningful Tag Names

```bash
# ✅ Good - descriptive
docker tag busybox:musl busybox:blog
docker tag myapp:latest myapp:production-v1.2.3

# ❌ Bad - unclear
docker tag busybox:musl busybox:test
docker tag myapp:latest myapp:new
```

---

### 4. Document Your Tags

```bash
# Create tags with purpose
docker tag busybox:musl busybox:blog-2024-01-15
docker tag busybox:musl busybox:blog-stable

# Include date or version
docker tag myapp:latest myapp:v1.2.3-20240115
```

---

### 5. Clean Up Old Tags

```bash
# List all tags
docker images

# Remove unused tags
docker rmi busybox:old-tag

# Prune unused images
docker image prune
```

---

## 📚 Understanding Docker Tags

### Multiple Tags, Same Image

```
Image ID: 7a3cc8df9fc1
    ↑
    ├── busybox:musl
    ├── busybox:blog
    ├── busybox:stable
    └── busybox:production

All point to same image data!
No disk space duplication
```

---

### Tag vs Digest

**Tag (mutable):**
```bash
docker pull busybox:musl
# Can change over time
```

**Digest (immutable):**
```bash
docker pull busybox@sha256:7b3ccabffc97de872a30dfd234fd972a66d247c8cfc69b0550f276481852627c
# Always same image
```

---

### Tag Best Practices

| Practice | Example | Use Case |
|----------|---------|----------|
| **Semantic Versioning** | `v1.2.3` | Production |
| **Date-based** | `2024-01-15` | Snapshots |
| **Environment** | `dev`, `staging`, `prod` | Environments |
| **Feature** | `feature-login` | Development |
| **Stable** | `stable`, `latest` | Current version |

---

## 🎯 Docker Pull Options

### Pull All Tags

```bash
docker pull --all-tags busybox
```

**Downloads:**
- busybox:latest
- busybox:musl
- busybox:glibc
- busybox:uclibc
- ... (all available tags)

---

### Pull with Platform

```bash
docker pull --platform linux/amd64 busybox:musl
docker pull --platform linux/arm64 busybox:musl
```

**Useful for:**
- Multi-architecture images
- Specific platform requirements
- Cross-platform development

---

### Pull with Digest

```bash
docker pull busybox@sha256:7b3ccabffc97de872a30dfd234fd972a66d247c8cfc69b0550f276481852627c
```

**Benefits:**
- Immutable reference
- Exact image version
- Security and reproducibility

---

## 📖 Real-World Scenarios

### Scenario 1: Environment Tags

```bash
# Development
docker pull myapp:latest
docker tag myapp:latest myapp:development

# Staging
docker tag myapp:latest myapp:staging

# Production (after testing)
docker tag myapp:latest myapp:production
```

---

### Scenario 2: Version Management

```bash
# Pull specific version
docker pull nginx:1.25.3

# Create version tags
docker tag nginx:1.25.3 nginx:stable
docker tag nginx:1.25.3 nginx:production-2024-01

# Keep multiple versions
docker pull nginx:1.25.2
docker tag nginx:1.25.2 nginx:previous-stable
```

---

### Scenario 3: Multi-Registry

```bash
# Pull from Docker Hub
docker pull busybox:musl

# Tag for private registry
docker tag busybox:musl myregistry.com:5000/busybox:musl

# Push to private registry
docker push myregistry.com:5000/busybox:musl
```

---

### Scenario 4: CI/CD Pipeline

```bash
# Build image
docker build -t myapp:${GIT_COMMIT} .

# Tag with branch name
docker tag myapp:${GIT_COMMIT} myapp:${GIT_BRANCH}

# Tag latest if main branch
if [ "$GIT_BRANCH" = "main" ]; then
    docker tag myapp:${GIT_COMMIT} myapp:latest
fi

# Push all tags
docker push --all-tags myapp
```

---

## 🎯 Key Takeaways

1. **docker pull** downloads images from registry
2. **Tags are labels** for image versions
3. **Multiple tags** can point to same image
4. **No disk duplication** when tagging
5. **Same IMAGE ID** confirms same image
6. **Specific tags** better than :latest
7. **docker tag** creates references, not copies
8. **Verify after operations** (docker images)

---

**Day 38 Complete!** 🐳✨

**Remember:** Tags are just labels - multiple tags can point to the same image without using extra disk space!