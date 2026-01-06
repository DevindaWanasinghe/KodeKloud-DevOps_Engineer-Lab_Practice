# Day 45: Resolve Dockerfile Issues

## Task Overview
Fix a broken Dockerfile that's failing to build without changing the base image or valid configurations.

**Requirements:**
- Location: `/opt/docker/Dockerfile`
- Server: App Server 3
- Goal: Fix errors to successfully build image
- Constraints: Don't change base image or valid configs

**⚠️ Important:** Clicking FINISH destroys all containers and builds from your Dockerfile!

---

## 🐳 What is the Problem?

**The Issue:**
- A Dockerfile exists but won't build
- Build process fails with errors
- Need to identify and fix the issues

**Common Dockerfile Errors:**
1. Typos in instruction names
2. Incorrect syntax
3. Wrong file paths
4. Missing spaces
5. Case sensitivity issues

---

## Common Dockerfile Mistakes

### 1. Misspelled Instructions

| Wrong                    | Correct |
|--------------------------|---------|
| `ADD` (when COPY needed) | `COPY`  |
| `CMDS`                   | `CMD`   |
| `COPIES`                 | `COPY`  |
| `FROMS`                  | `FROM`  |
| `RUNS`                   | `RUN`   |

---

### 2. Case Sensitivity

| Wrong | Correct |
|---------|-----------|
| `run` | `RUN` |
| `copy` | `COPY` |
| `from` | `FROM` |
| `cmd` | `CMD` |

**Docker instructions MUST be UPPERCASE!**

---

### 3. Path Issues

| Wrong | Correct |
|---------|-----------|
| `COPY /file.txt /app/` | `COPY file.txt /app/` |
| `COPY /local/path /app/` | `COPY local/path /app/` |

**Source paths in COPY/ADD must be relative!**

---

### 4. Syntax Errors

| Wrong | Correct |
|---------|-----------|
| `RUNyum install` | `RUN yum install` |
| `COPY file.txt/app/` | `COPY file.txt /app/` |
| `FROM ubuntu :latest` | `FROM ubuntu:latest` |

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 3 | stapp03.stratos.xfusioncorp.com | 172.16.238.12 | banner | BigGr33n |

**File Location:**
- Directory: `/opt/docker`
- File: `Dockerfile`

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 3

```bash
ssh banner@stapp03.stratos.xfusioncorp.com
# Password: BigGr33n
```

**Expected prompt:**
```
[banner@stapp03 ~]$
```

---

### Step 2: Navigate to Directory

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

### Step 3: List Directory Contents

```bash
ls -la
```

**Purpose:**
- See what files exist
- Check if referenced files are present
- Identify directory structure

**Example output:**
```
total 20
drwxrwxrwx 4 root root 4096 Dec  5 02:46 .
drwxr-xr-x 1 root root 4096 Dec  5 02:24 ..
-rw-r--r-- 1 root root  503 Dec  5 02:46 Dockerfile
drwxr-xr-x 2 root root 4096 Dec  5 01:42 certs
drwxr-xr-x 2 root root 4096 Dec  5 01:42 html
```

**Note important details:**
- Files in main directory
- Subdirectories (certs/, html/)
- File permissions

---

### Step 4: Examine the Dockerfile

```bash
cat Dockerfile
```

**Read carefully for:**
- Instruction spelling
- Uppercase/lowercase
- File paths
- Syntax (spaces, quotes)
- Line structure

**Example (with errors):**
```dockerfile
FROM httpd:2.4.43
RUN sed -i "s/Listen 80/Listen 8080/g" /usr/local/apache2/conf/httpd.conf
RUNS yum install -y httpd
COPY /server.crt /usr/local/apache2/conf/server.crt
COPY ./index.html /usr/local/apache2/htdocs/
```

---

### Step 5: Check Referenced Files

**If Dockerfile references files, verify they exist:**

```bash
# Check for specific files
ls -la server.crt
ls -la index.html

# Check subdirectories
ls -la certs/
ls -la html/
```

**Common structure:**
```
/opt/docker/
├── Dockerfile
├── certs/
│   ├── server.crt
│   └── server.key
└── html/
    └── index.html
```

---

### Step 6: Backup Original Dockerfile

```bash
sudo cp Dockerfile Dockerfile.backup
```

**Why:**
- Safety net if you make mistakes
- Can restore original
- Compare changes later

**Verify backup:**
```bash
ls -la Dockerfile*
```

---

### Step 7: Identify Common Issues

#### Issue Type 1: Absolute Paths in COPY

```dockerfile
# ❌ Wrong - Leading slash on source
COPY /server.crt /usr/local/apache2/conf/server.crt

# ✅ Correct - Relative path
COPY server.crt /usr/local/apache2/conf/server.crt
```

**Why wrong:** Docker COPY expects relative paths from build context

---

#### Issue Type 2: Wrong Subdirectory Path

```dockerfile
# ❌ Wrong - File is in subdirectory
COPY server.crt /usr/local/apache2/conf/

# ✅ Correct - Include subdirectory
COPY certs/server.crt /usr/local/apache2/conf/
```

**Check with:** `ls -la certs/`

---

#### Issue Type 3: Typo in Instructions

```dockerfile
# ❌ Wrong - Typo
RUNS yum install httpd

# ✅ Correct
RUN yum install httpd
```

---

#### Issue Type 4: Missing Space

```dockerfile
# ❌ Wrong - No space
RUNyum install httpd

# ✅ Correct
RUN yum install httpd
```

---

#### Issue Type 5: Wrong Case

```dockerfile
# ❌ Wrong - Lowercase
copy file.txt /app/

# ✅ Correct - Uppercase
COPY file.txt /app/
```

---

### Step 8: Edit the Dockerfile

```bash
sudo vi Dockerfile
```

**vi Quick Reference:**
- `i` - Enter insert mode
- `Esc` - Exit insert mode
- `:w` - Save
- `:q` - Quit
- `:wq` - Save and quit
- `:q!` - Quit without saving
- `dd` - Delete line
- `u` - Undo

**Alternative editor:**
```bash
sudo nano Dockerfile
```

**nano Quick Reference:**
- Edit normally
- `Ctrl+O` - Save
- `Ctrl+X` - Exit
- `Ctrl+K` - Cut line
- `Ctrl+U` - Paste

---

### Real Example Fix

**Original (broken):**
```dockerfile
FROM httpd:2.4.43
RUN sed -i "s/Listen 80/Listen 8080/g" /usr/local/apache2/conf/httpd.conf
RUN sed -i '/LoadModule\ ssl_module modules\/mod_ssl.so/s/^#//g' conf/httpd.conf
RUN sed -i '/LoadModule\ socache_shmcb_module modules\/mod_socache_shmcb.so/s/^#//g' conf/httpd.conf
RUN sed -i '/Include\ conf\/extra\/httpd-ssl.conf/s/^#//g' conf/httpd.conf
COPY /server.crt /usr/local/apache2/conf/server.crt
COPY /server.key /usr/local/apache2/conf/server.key
COPY ./index.html /usr/local/apache2/htdocs/
```

**Issues found:**
1. Line 6: `/server.crt` has leading slash ❌
2. Line 7: `/server.key` has leading slash ❌
3. Files are in `certs/` subdirectory ❌
4. `index.html` is in `html/` subdirectory ❌

---

**Fixed version:**
```dockerfile
FROM httpd:2.4.43
RUN sed -i "s/Listen 80/Listen 8080/g" /usr/local/apache2/conf/httpd.conf
RUN sed -i '/LoadModule\ ssl_module modules\/mod_ssl.so/s/^#//g' conf/httpd.conf
RUN sed -i '/LoadModule\ socache_shmcb_module modules\/mod_socache_shmcb.so/s/^#//g' conf/httpd.conf
RUN sed -i '/Include\ conf\/extra\/httpd-ssl.conf/s/^#//g' conf/httpd.conf
COPY certs/server.crt /usr/local/apache2/conf/server.crt
COPY certs/server.key /usr/local/apache2/conf/server.key
COPY html/index.html /usr/local/apache2/htdocs/
```

**Changes made:**
- Line 6: `certs/server.crt` (removed `/`, added `certs/`)
- Line 7: `certs/server.key` (removed `/`, added `certs/`)
- Line 8: `html/index.html` (changed to `html/`)

---

### Step 9: Verify Dockerfile Syntax

```bash
cat Dockerfile
```

**Check for:**
- All instructions uppercase
- Proper spacing
- Correct file paths
- No typos
- Matching quotes

---

### Step 10: Test Docker Build

```bash
sudo docker build -t test-image /opt/docker/
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `docker build` | Build image from Dockerfile |
| `-t test-image` | Tag image as "test-image" |
| `/opt/docker/` | Build context directory |

---

### Understanding Build Output

```bash
[+] Building 198.6s (13/13) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 503B
 => [internal] load .dockerignore
 => [internal] load metadata for docker.io/library/httpd:2.4.43
 => [1/8] FROM docker.io/library/httpd:2.4.43
 => [internal] load build context
 => => transferring context: 2.84kB
 => [2/8] RUN sed -i "s/Listen 80/Listen 8080/g" ...
 => [3/8] RUN sed -i '/LoadModule\ ssl_module ...
 => [4/8] RUN sed -i '/LoadModule\ socache_shmcb_module ...
 => [5/8] RUN sed -i '/Include\ conf\/extra\/httpd-ssl.conf ...
 => [6/8] COPY certs/server.crt /usr/local/apache2/conf/server.crt
 => [7/8] COPY certs/server.key /usr/local/apache2/conf/server.key
 => [8/8] COPY html/index.html /usr/local/apache2/htdocs/
 => exporting to image
 => => writing image sha256:6e380e2bf002...
 => => naming to docker.io/library/test-image
```

**Success indicators:**
- ✅ `(13/13) FINISHED` - All steps completed
- ✅ No error messages
- ✅ `writing image` - Image created
- ✅ `naming to` - Image tagged

---

### Common Build Errors

#### Error 1: File Not Found

```
COPY failed: stat /var/lib/docker/tmp/.../server.crt: no such file or directory
```

**Cause:** File doesn't exist or wrong path

**Solution:**
```bash
# Check file location
ls -la /opt/docker/
ls -la /opt/docker/certs/

# Update Dockerfile path
COPY certs/server.crt /usr/local/apache2/conf/
```

---

#### Error 2: Unknown Instruction

```
unknown instruction: RUNS
```

**Cause:** Typo in instruction name

**Solution:**
```dockerfile
# Change RUNS to RUN
RUN yum install httpd
```

---

#### Error 3: Invalid Path

```
COPY failed: forbidden path outside the build context
```

**Cause:** Using absolute path or path outside context

**Solution:**
```dockerfile
# Remove leading slash
COPY server.crt /usr/local/apache2/conf/
```

---

### Step 11: Verify Image Created

```bash
sudo docker images
```

**Expected output:**
```
REPOSITORY    TAG       IMAGE ID       CREATED         SIZE
test-image    latest    6e380e2bf002   2 minutes ago   144MB
httpd         2.4.43    abc123def456   2 weeks ago     138MB
```

**Verify:**
- `test-image` present
- Recent `CREATED` timestamp
- Reasonable `SIZE`

---

### Step 12: Optional - Test Run Container

```bash
sudo docker run -d --name test-container -p 8080:8080 test-image
```

**Check running:**
```bash
sudo docker ps
```

**Expected:**
```
CONTAINER ID   IMAGE        COMMAND              CREATED         STATUS         PORTS                    NAMES
abc123def456   test-image   "httpd-foreground"   5 seconds ago   Up 4 seconds   0.0.0.0:8080->8080/tcp   test-container
```

---

### Step 13: Optional - Test Functionality

```bash
# Test httpd responding
curl http://localhost:8080

# Check logs
sudo docker logs test-container

# Inspect container
sudo docker inspect test-container
```

---

### Step 14: Clean Up Test Resources

```bash
# Stop container
sudo docker stop test-container

# Remove container
sudo docker rm test-container

# Optional: Remove test image
sudo docker rmi test-image
```

---

## 📊 Complete Workflow

```
1. SSH to App Server 3
   ↓
2. Navigate to /opt/docker
   ↓
3. List directory contents (ls -la)
   ↓
4. Examine Dockerfile (cat)
   ↓
5. Check referenced files exist
   ↓
6. Backup Dockerfile
   ↓
7. Identify errors
   ↓
8. Edit Dockerfile (vi/nano)
   ↓
9. Fix errors (paths, typos, syntax)
   ↓
10. Verify syntax (cat)
   ↓
11. Test build (docker build)
   ↓
12. Verify image created (docker images)
   ↓
13. Optional: Test run container
   ↓
✅ Dockerfile builds successfully
```

---

## ✅ Verification Checklist

- [ ] SSH access to App Server 3
- [ ] Located /opt/docker directory
- [ ] Listed all files in directory
- [ ] Examined Dockerfile content
- [ ] Verified referenced files exist
- [ ] Created backup of Dockerfile
- [ ] Identified all errors
- [ ] Fixed file path issues
- [ ] Fixed instruction typos
- [ ] Fixed syntax errors
- [ ] Saved changes to Dockerfile
- [ ] Tested docker build
- [ ] Build completed successfully (13/13 FINISHED)
- [ ] Image created and tagged
- [ ] No error messages in build

---

## 🔗 Related Commands

```bash
# File inspection
cat Dockerfile                           # View file
cat -n Dockerfile                        # With line numbers
head -n 10 Dockerfile                    # First 10 lines
tail -n 10 Dockerfile                    # Last 10 lines

# Directory inspection
ls -la                                   # List all files
ls -la certs/                           # List subdirectory
find . -name "*.crt"                    # Find certificate files
tree                                     # Show directory tree

# Dockerfile editing
vi Dockerfile                            # Vi editor
nano Dockerfile                          # Nano editor
sed -i 's/old/new/g' Dockerfile         # Replace text

# Docker build
docker build -t name .                   # Build with tag
docker build -t name -f Dockerfile.dev . # Specific Dockerfile
docker build --no-cache -t name .       # Build without cache

# Docker inspection
docker images                            # List images
docker history image                     # Image layers
docker inspect image                     # Image details

# Testing
docker run -d --name test image          # Run container
docker ps                                # Running containers
docker logs container                    # Container logs
docker exec -it container bash           # Access container
```

---

## 🛠️ Troubleshooting Decision Tree

```
Build Failed?
    ↓
Check Error Message
    ↓
┌───────────────┴───────────────┐
│                               │
"unknown instruction"      "COPY failed"
│                               │
Check spelling            Check file exists
Check uppercase           Check path correct
Fix typo                  Fix path
│                               │
└───────────────┬───────────────┘
                ↓
        Rebuild and test
```

---

## 💡 Best Practices

### 1. Always Backup First

```bash
# ✅ Good - create backup
sudo cp Dockerfile Dockerfile.backup

# ❌ Bad - edit without backup
sudo vi Dockerfile
```

---

### 2. Check File Structure First

```bash
# ✅ Good - verify structure
ls -la
ls -la certs/
ls -la html/

# ❌ Bad - assume structure
# Start editing without checking
```

---

### 3. Test Build Before Finishing

```bash
# ✅ Good - test first
sudo docker build -t test-image .

# ❌ Bad - click FINISH without testing
```

---

### 4. Use Relative Paths

```dockerfile
# ✅ Good - relative paths
COPY certs/server.crt /usr/local/apache2/conf/
COPY html/index.html /usr/local/apache2/htdocs/

# ❌ Bad - absolute paths
COPY /opt/docker/certs/server.crt /usr/local/apache2/conf/
```

---

### 5. Match Directory Structure

```
Directory:              Dockerfile:
/opt/docker/           COPY certs/server.crt ...
├── certs/             COPY html/index.html ...
│   └── server.crt
└── html/
    └── index.html
```

---

## 🎯 Error Patterns and Solutions

### Pattern 1: Path Issues

**Symptoms:**
- `stat ... no such file or directory`
- `COPY failed`

**Solution:**
1. List files: `ls -la`
2. Check subdirectories
3. Update paths in Dockerfile
4. Use relative paths (no leading `/`)

---

### Pattern 2: Typo Issues

**Symptoms:**
- `unknown instruction: RUNS`
- `unknown instruction: COPIES`

**Solution:**
1. Check instruction spelling
2. Verify uppercase
3. Common typos: RUNS→RUN, COPIES→COPY

---

### Pattern 3: Syntax Issues

**Symptoms:**
- `invalid reference format`
- `unexpected token`

**Solution:**
1. Check spaces after instructions
2. Verify quotes match
3. Check line endings

---

## 🎯 Key Takeaways

1. **Always examine** the Dockerfile first
2. **List directory** to see file structure
3. **Backup before** editing
4. **COPY paths** must be relative
5. **Instructions** must be UPPERCASE
6. **Check spelling** carefully
7. **Verify file locations** match paths
8. **Test build** before submitting
9. **Read error messages** carefully
10. **Don't change** base image or valid configs

---

## ⚠️ Important Reminder

**About the FINISH Button:**

When you click FINISH:
1. ✅ All existing containers are destroyed
2. ✅ New image built from your Dockerfile
3. ⚠️ No going back - make sure it builds first!

**Safe approach:**
```bash
# 1. Test your fix
sudo docker build -t test-image /opt/docker/

# 2. Verify success
sudo docker images | grep test-image

# 3. Only then click FINISH
```

---

**Day 45 Complete!** 🔧✨

**Remember:** Always test the Docker build before clicking FINISH - once you submit, containers are destroyed and a new image is built from your fixed Dockerfile!