# Day 39: Create a Docker Image From Container

## Task Overview
Create a Docker image from a running container, essentially capturing the current state of the container as a new image.

**Requirements:**
- Container: `ubuntu_latest`
- New image: `cluster:nautilus`
- Server: Application Server 1
- Method: docker commit

---

## 🐳 What is Docker Commit?

**docker commit = Save container's current state as a new image**

**Purpose:**
- Capture changes made in container
- Create custom images
- Save configuration/data
- Snapshot running containers
- Quick image creation (testing)

**Workflow:**
```
Base Image (ubuntu)
    ↓
Run Container (ubuntu_latest)
    ↓
Make Changes (install software, config)
    ↓
Commit Container
    ↓
New Image (cluster:nautilus)
```

---

## Commit vs Dockerfile

### Docker Commit

**Pros:**
- ✅ Quick and easy
- ✅ Captures exact state
- ✅ Good for testing
- ✅ No Dockerfile needed

**Cons:**
- ⚠️ Not reproducible
- ⚠️ No documentation
- ⚠️ Larger images
- ⚠️ Hard to maintain

**Use when:**
- Quick testing
- One-off images
- Capturing specific state

---

### Dockerfile

**Pros:**
- Reproducible
- Documented process
- Version controlled
- Optimized layers

**Cons:**
- Requires writing Dockerfile
- More setup time

**Use when:**
- Production images
- Team collaboration
- Automated builds
- Long-term maintenance

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 1 | stapp01.stratos.xfusioncorp.com | 172.16.238.10 | tony | Ir0nM@n |

**Container & Image Details:**
- Source container: `ubuntu_latest`
- Target image: `cluster:nautilus`
- Repository: `cluster`
- Tag: `nautilus`

---

## 📝 Implementation Steps

### Step 1: SSH to Application Server 1

```bash
ssh tony@stapp01.stratos.xfusioncorp.com
# Password: Ir0nM@n
```

**Or using IP:**
```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n
```

**Expected prompt:**
```
[tony@stapp01 ~]$
```

---

### Step 2: Check Docker Service

```bash
sudo systemctl status docker
```

**Should show:**
```
● docker.service - Docker Application Container Engine
   Active: active (running)
```

**If not running:**
```bash
sudo systemctl start docker
```

---

### Step 3: Verify Container Running

```bash
sudo docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE     COMMAND       CREATED       STATUS       PORTS     NAMES
abc123def456   ubuntu    "/bin/bash"   2 hours ago   Up 2 hours             ubuntu_latest
```

**Verify:**
- Container name: `ubuntu_latest`
- STATUS: `Up` (running)
- CONTAINER ID visible

---

### Alternative: Check All Containers

```bash
sudo docker ps -a
```

**Shows running and stopped containers**

**Note:** `docker commit` works on stopped containers too!

---

### Step 4: Check Container Details (Optional)

```bash
# View container information
sudo docker inspect ubuntu_latest
```

```bash
# Check what's running in container
sudo docker top ubuntu_latest
```

```bash
# View container changes
sudo docker diff ubuntu_latest
```

**docker diff shows:**
- `A` - Added files
- `C` - Changed files
- `D` - Deleted files

---

### Step 5: Commit Container to Image

```bash
sudo docker commit ubuntu_latest cluster:nautilus
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Root privileges |
| `docker commit` | Create image from container |
| `ubuntu_latest` | Source container name |
| `cluster:nautilus` | New image (repo:tag) |

**Expected output:**
```
sha256:1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1u2v3w4x5y6z7a8b9c0d1e2f
```

**This is the new image ID (long format)**

---

### Understanding docker commit Syntax

#### Full Syntax
```bash
docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]]
```

#### Basic Commit
```bash
docker commit ubuntu_latest cluster:nautilus
```

#### With Message
```bash
docker commit -m "Added custom configuration" ubuntu_latest cluster:nautilus
```

#### With Author
```bash
docker commit -a "Tony Stark" ubuntu_latest cluster:nautilus
```

#### With Both
```bash
docker commit -m "Custom setup" -a "tony@stapp01" ubuntu_latest cluster:nautilus
```

---

### Step 6: Verify Image Created

```bash
sudo docker images
```

**Expected output:**
```
REPOSITORY   TAG        IMAGE ID       CREATED          SIZE
cluster      nautilus   xyz789abc123   5 seconds ago    77.8MB
ubuntu       latest     27941809078c   2 weeks ago      77.8MB
```

**Verify:**
- REPOSITORY: `cluster`
- TAG: `nautilus`
- IMAGE ID: Unique ID
- CREATED: Recent timestamp
- SIZE: Similar to base ubuntu

---

### Alternative Verification

```bash
# Show only cluster images
sudo docker images cluster

# Show with full ID
sudo docker images --no-trunc cluster

# Show with digest
sudo docker images --digests cluster
```

---

### Step 7: Inspect New Image

```bash
sudo docker inspect cluster:nautilus
```

**Shows detailed information:**
```json
[
    {
        "Id": "sha256:xyz789abc123...",
        "RepoTags": [
            "cluster:nautilus"
        ],
        "Parent": "sha256:27941809078c...",
        "Comment": "",
        "Created": "2023-12-26T12:00:00.000000000Z",
        "Container": "abc123def456",
        "ContainerConfig": { ... },
        "DockerVersion": "24.0.7",
        "Author": "",
        "Config": { ... },
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 77800000,
        "VirtualSize": 77800000,
        "RootFS": { ... }
    }
]
```

**Key fields:**
- `Id` - Image ID
- `RepoTags` - Image name and tag
- `Parent` - Base image ID
- `Container` - Source container ID
- `Size` - Image size

---

### Step 8: Compare with Original

```bash
# Check original ubuntu image
sudo docker images ubuntu

# Compare sizes
sudo docker images | grep -E "cluster|ubuntu"
```

**Expected:**
```
cluster      nautilus   xyz789abc    5 mins ago    77.8MB
ubuntu       latest     27941809     2 weeks ago   77.8MB
```

**Note:** Size might differ if changes were made in container

---

### Step 9: Test New Image

```bash
# Run container from new image
sudo docker run -it --rm cluster:nautilus /bin/bash
```

**Inside container:**
```bash
# Check it's working
ls -la
cat /etc/os-release
exit
```

**Verify:**
- Container starts successfully
- Changes from original container present
- Image functional

---

### Step 10: View Image History

```bash
sudo docker history cluster:nautilus
```

**Expected output:**
```
IMAGE          CREATED         CREATED BY                                      SIZE
xyz789abc123   10 minutes ago  /bin/bash                                       0B
27941809078c   2 weeks ago     /bin/sh -c #(nop)  CMD ["/bin/bash"]           0B
<missing>      2 weeks ago     /bin/sh -c #(nop) ADD file:abc123... in /      77.8MB
```

**Shows:**
- Layer creation history
- Commands that created layers
- Layer sizes

---

## 📊 Complete Workflow

```
1. SSH to App Server 1
   ↓
2. Check Docker service status
   ↓
3. Verify container running (docker ps)
   ↓
4. Optional: Inspect container changes
   ↓
5. Commit container to image
   ↓
6. Verify image created (docker images)
   ↓
7. Inspect new image details
   ↓
8. Compare with original image
   ↓
9. Test new image (run container)
   ↓
10. View image history
   ↓
Image created from container
```

---

## Verification Checklist

- [ ] SSH access to App Server 1
- [ ] Docker service running
- [ ] ubuntu_latest container exists
- [ ] Container running (or stopped)
- [ ] docker commit executed successfully
- [ ] Image ID returned
- [ ] cluster:nautilus in docker images
- [ ] Image has correct repository name
- [ ] Image has correct tag name
- [ ] Image size reasonable
- [ ] Optional: Test image runs
- [ ] Optional: Verified image history

---

## 🔗 Related Commands

```bash
# Commit commands
docker commit container image:tag              # Basic commit
docker commit -m "message" container image     # With message
docker commit -a "author" container image      # With author
docker commit --pause=false container image    # Don't pause container
docker commit --change='CMD ["cmd"]' container image  # Change config

# Container inspection
docker ps                                      # Running containers
docker ps -a                                   # All containers
docker inspect container                       # Detailed info
docker diff container                          # Changed files
docker top container                           # Running processes
docker logs container                          # Container logs

# Image management
docker images                                  # List images
docker images repo                             # Filter by repo
docker inspect image:tag                       # Image details
docker history image:tag                       # Image layers
docker tag source:tag target:tag              # Add tag

# Testing images
docker run -it --rm image:tag /bin/bash       # Interactive test
docker run -d image:tag                        # Run detached
```

---

## 🛠️ Troubleshooting

### Issue: Container not found

**Error:**
```
Error: No such container: ubuntu_latest
```

**Solution:**
```bash
# List all containers
sudo docker ps -a

# Check exact container name
sudo docker ps --format "{{.Names}}"

# Use correct name
sudo docker commit <actual_name> cluster:nautilus
```

---

### Issue: Permission denied

**Error:**
```
Got permission denied while trying to connect to the Docker daemon socket
```

**Solution:**
```bash
# Use sudo
sudo docker commit ubuntu_latest cluster:nautilus

# Or add user to docker group
sudo usermod -aG docker tony
# Logout and login
```

---

### Issue: Container is paused/stopped

**Behavior:**
- docker commit works on stopped containers
- By default, pauses running containers

**Options:**
```bash
# Allow container to continue (don't pause)
sudo docker commit --pause=false ubuntu_latest cluster:nautilus

# Commit stopped container (works normally)
sudo docker commit stopped_container cluster:nautilus
```

---

### Issue: Image name conflict

**Error:**
```
Error response from daemon: conflict: unable to remove repository reference
```

**Solution:**
```bash
# Check existing images
sudo docker images cluster

# Remove old image if needed
sudo docker rmi cluster:nautilus

# Or use different tag
sudo docker commit ubuntu_latest cluster:nautilus-v2
```

---

### Issue: Large image size

**Problem:**
- Committed image larger than expected
- Includes unnecessary files

**Solution:**
```bash
# Clean container before commit
sudo docker exec ubuntu_latest apt-get clean
sudo docker exec ubuntu_latest rm -rf /tmp/*

# Then commit
sudo docker commit ubuntu_latest cluster:nautilus

# Or use Dockerfile for production
# Optimize layers properly
```

---

## 💡 Best Practices

### 1. Add Meaningful Commit Messages

```bash
# ✅ Good - descriptive message
sudo docker commit -m "Installed nginx and custom config" ubuntu_latest cluster:nautilus

# ❌ Bad - no context
sudo docker commit ubuntu_latest cluster:nautilus
```

---

### 2. Include Author Information

```bash
sudo docker commit \
  -a "Tony Stark <tony@stapp01.com>" \
  -m "Production configuration" \
  ubuntu_latest cluster:nautilus
```

---

### 3. Use Specific Tags

```bash
# ✅ Good - version/date tags
sudo docker commit ubuntu_latest cluster:nautilus-v1.0
sudo docker commit ubuntu_latest cluster:nautilus-2024-01-15

# ⚠️ Avoid - generic tags
sudo docker commit ubuntu_latest cluster:nautilus
sudo docker commit ubuntu_latest cluster:latest
```

---

### 4. Clean Before Committing

```bash
# Clean temporary files
sudo docker exec ubuntu_latest apt-get clean
sudo docker exec ubuntu_latest rm -rf /var/lib/apt/lists/*
sudo docker exec ubuntu_latest rm -rf /tmp/*

# Then commit
sudo docker commit ubuntu_latest cluster:nautilus
```

---

### 5. Document Changes

```bash
# Create changelog
echo "Changes in cluster:nautilus:
- Installed nginx
- Added custom configuration
- Updated security settings
Date: $(date)
" > cluster-nautilus-changelog.txt

# Commit with message
sudo docker commit -m "See changelog" ubuntu_latest cluster:nautilus
```

---

## 📚 Commit Options Reference

### --pause Flag

```bash
# Default: pause container during commit
docker commit ubuntu_latest cluster:nautilus

# Don't pause (faster, but potential inconsistency)
docker commit --pause=false ubuntu_latest cluster:nautilus
```

**When to use --pause=false:**
- Container running critical service
- Need minimal downtime
- Acceptable to have slightly inconsistent state

---

### --change Flag

```bash
# Change CMD
docker commit --change='CMD ["nginx", "-g", "daemon off;"]' ubuntu_latest cluster:nautilus

# Change EXPOSE
docker commit --change='EXPOSE 8080' ubuntu_latest cluster:nautilus

# Change ENV
docker commit --change='ENV DEBUG=true' ubuntu_latest cluster:nautilus

# Multiple changes
docker commit \
  --change='CMD ["nginx"]' \
  --change='EXPOSE 80' \
  ubuntu_latest cluster:nautilus
```

---

## 🎯 Real-World Scenarios

### Scenario 1: Quick Backup

```bash
# Create backup before making risky changes
docker commit production_app backup:before-upgrade

# Make changes
docker exec production_app apt-get upgrade -y

# If problems, restore from backup
docker stop production_app
docker run --name production_app backup:before-upgrade
```

---

### Scenario 2: Testing Configuration

```bash
# Test configuration in running container
docker exec test_container vim /etc/nginx/nginx.conf
docker exec test_container nginx -t

# If works, commit
docker commit -m "Updated nginx config" test_container myapp:nginx-updated

# Deploy new image
docker run -d --name production myapp:nginx-updated
```

---

### Scenario 3: Capturing Installed Software

```bash
# Developer installs tools in container
docker exec dev_container apt-get install -y vim git curl

# Commit for team use
docker commit -m "Added dev tools" dev_container team-ubuntu:dev-tools

# Team members use new image
docker run -it team-ubuntu:dev-tools
```

---

### Scenario 4: Creating Golden Image

```bash
# Prepare base container
docker run -d --name golden ubuntu
docker exec golden apt-get update
docker exec golden apt-get install -y common-packages
docker exec golden apt-get clean

# Create golden image
docker commit -m "Golden Ubuntu image with common packages" golden company/ubuntu:golden

# Use as base for other projects
docker run -it company/ubuntu:golden
```

---

## 🎯 When to Use Commit vs Dockerfile

### Use docker commit for:

✅ **Quick experiments**
```bash
# Try something quickly
docker commit test_container experiment:v1
```

✅ **Emergency backup**
```bash
# Save state before risky operation
docker commit production backup:emergency
```

✅ **Capturing complex manual setup**
```bash
# After manual configuration
docker commit configured_system final:configured
```

---

### Use Dockerfile for:

✅ **Production images**
```dockerfile
FROM ubuntu:latest
RUN apt-get update && apt-get install -y nginx
COPY config /etc/nginx/
CMD ["nginx", "-g", "daemon off;"]
```

✅ **Team collaboration**
- Version controlled
- Peer reviewed
- Documented

✅ **Automated builds**
- CI/CD pipelines
- Reproducible builds
- Consistent results

---

## 📖 Understanding Image Layers

### Committed Image Structure

```
cluster:nautilus (New Image)
    ↓
[Commit Layer] - Changes made in container
    ↓
[Ubuntu Layers] - Base image layers
    ↓
[Root Filesystem]
```

### View Layers

```bash
# Show image layers
docker history cluster:nautilus

# Compare with base
docker history ubuntu:latest
```

**Committed image = Base layers + Changes layer**

---

## 🎯 Key Takeaways

1. **docker commit** creates image from container state
2. **Quick method** but not best for production
3. **Works with running or stopped** containers
4. **Captures all changes** made in container
5. **Add messages and author** for documentation
6. **Use Dockerfile** for reproducible builds
7. **Good for testing** and quick backups
8. **Size matters** - clean before committing

---

**Day 39 Complete!** 🐳✨

**Remember:** docker commit is quick for testing, but Dockerfiles are better for production - they're reproducible, documented, and maintainable!