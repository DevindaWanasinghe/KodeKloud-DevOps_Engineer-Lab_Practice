# Day 37: Copy File to Docker Container

## Task Overview
Copy an encrypted file from the Docker host to a running container without modifying the file content.

**Requirements:**
- Source: `/tmp/nautilus.txt.gpg` (App Server 1)
- Destination: `ubuntu_latest:/usr/src/`
- Container: `ubuntu_latest`
- Constraint: File must not be modified

---

## What is Docker CP?

**docker cp = Copy files/folders between container and host**

**Purpose:**
- Transfer configuration files
- Extract logs or data
- Deploy application files
- Backup container data
- Share files with containers

**Directions:**
```
Host → Container    (docker cp host_file container:/path)
Container → Host    (docker cp container:/path host_file)
```

**Key Features:**
- Works with running or stopped containers
- Preserves file permissions
- Maintains file integrity
- No volume mount needed
- One-time file transfer

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 1 | stapp01 | 172.16.238.10 | tony | Ir0nM@n |

**File Details:**
- Source file: `/tmp/nautilus.txt.gpg`
- File type: GPG encrypted
- Container: `ubuntu_latest`
- Destination: `/usr/src/`

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 1

```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n
```

**Or using hostname:**
```bash
ssh tony@stapp01
# Password: Ir0nM@n
```

**Expected prompt:**
```
[tony@stapp01 ~]$
```

---

### Step 2: Verify Source File Exists

```bash
ls -l /tmp/nautilus.txt.gpg
```

**Expected output:**
```
-rw-r--r-- 1 root root 1234 Dec 26 12:00 /tmp/nautilus.txt.gpg
```

**Verify:**
- File exists
- Note file size
- Note permissions
- Note ownership

---

### Check File Type

```bash
file /tmp/nautilus.txt.gpg
```

**Expected output:**
```
/tmp/nautilus.txt.gpg: GPG symmetrically encrypted data (AES256 cipher)
```

**Confirms:** File is GPG encrypted

---

### Get File Checksum (For Verification)

```bash
md5sum /tmp/nautilus.txt.gpg
```

**Expected output:**
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6  /tmp/nautilus.txt.gpg
```

**Save this for later verification!**

---

### Step 3: Check Docker Service Status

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

### Step 4: List Running Containers

```bash
sudo docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE           COMMAND       CREATED       STATUS       PORTS     NAMES
abc123def456   ubuntu:latest   "/bin/bash"   2 hours ago   Up 2 hours             ubuntu_latest
```

**Verify:**
- `ubuntu_latest` container present
-  STATUS shows "Up"
-  Container is running

---

### Alternative: Show All Containers

```bash
sudo docker ps -a
```

**Shows both running and stopped containers**

**Note:** `docker cp` works with stopped containers too!

---

### Step 5: Copy File to Container

```bash
sudo docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/usr/src/
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Root privileges |
| `docker cp` | Copy command |
| `/tmp/nautilus.txt.gpg` | Source (host) |
| `ubuntu_latest` | Container name |
| `:/usr/src/` | Destination path in container |

**Expected output:**
- **Silent success** (no output usually)
- If error, message will display

---

### Understanding docker cp Syntax

#### Full Syntax
```bash
docker cp [OPTIONS] SRC_PATH DEST_PATH
```

#### Host to Container
```bash
docker cp /host/path container:/container/path
```

#### Container to Host
```bash
docker cp container:/container/path /host/path
```

#### Copy Directory
```bash
docker cp /host/directory/ container:/container/path/
```

**Note:** Trailing slash matters for directories!

---

### Step 6: Verify File Copied to Container

```bash
sudo docker exec ubuntu_latest ls -l /usr/src/nautilus.txt.gpg
```

**Expected output:**
```
-rw-r--r-- 1 501 games 1234 Dec 26 12:00 /usr/src/nautilus.txt.gpg
```

**Verify:**
- File exists in container
- File size matches source
- Permissions preserved

---

### Step 7: Verify File Integrity

#### Check File in Container

```bash
sudo docker exec ubuntu_latest md5sum /usr/src/nautilus.txt.gpg
```

**Expected output:**
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6  /usr/src/nautilus.txt.gpg
```

**Compare with original checksum from Step 2**

 **Checksums match = File not modified!**

---

#### Alternative: Check File Type

```bash
sudo docker exec ubuntu_latest file /usr/src/nautilus.txt.gpg
```

**Expected output:**
```
/usr/src/nautilus.txt.gpg: GPG symmetrically encrypted data (AES256 cipher)
```

**Confirms:** Encryption preserved

---

### Step 8: Additional Verification (Optional)

#### List Directory Contents

```bash
sudo docker exec ubuntu_latest ls -la /usr/src/
```

**Expected output:**
```
total 12
drwxr-xr-x 2 root root 4096 Dec 26 12:00 .
drwxr-xr-x 1 root root 4096 Dec 26 11:00 ..
-rw-r--r-- 1 501  games 1234 Dec 26 12:00 nautilus.txt.gpg
```

---

#### View File Contents (Won't Show Plaintext)

```bash
sudo docker exec ubuntu_latest cat /usr/src/nautilus.txt.gpg
```

**Shows encrypted binary data:**
```
�▒�▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒...
```

**This confirms file is still encrypted**

---

#### Interactive Shell Verification

```bash
# Enter container
sudo docker exec -it ubuntu_latest /bin/bash

# Inside container
cd /usr/src
ls -la
file nautilus.txt.gpg
md5sum nautilus.txt.gpg
exit
```

---

## 📊 Complete Workflow

```
1. SSH to App Server 1
   ↓
2. Verify source file exists
   ↓
3. Get file checksum (md5sum)
   ↓
4. Check Docker service running
   ↓
5. List running containers
   ↓
6. Verify ubuntu_latest running
   ↓
7. Copy file (docker cp)
   ↓
8. Verify file in container (ls -l)
   ↓
9. Check file integrity (md5sum)
   ↓
10. Confirm checksums match
   ↓
File copied without modification
```

---

## Verification Checklist

- [ ] SSH access to App Server 1
- [ ] Source file exists at /tmp/nautilus.txt.gpg
- [ ] File checksum recorded
- [ ] Docker service running
- [ ] ubuntu_latest container running
- [ ] docker cp command executed
- [ ] File exists in container at /usr/src/
- [ ] File size matches source
- [ ] Permissions preserved
- [ ] Checksum matches (file not modified)
- [ ] File type shows GPG encrypted

---

## 🔗 Related Commands

```bash
# Docker cp operations
sudo docker cp host_file container:/path       # Host to container
sudo docker cp container:/path host_file       # Container to host
sudo docker cp host_dir/ container:/path/      # Copy directory
sudo docker cp container:/path/. host_dir/     # Copy contents

# Execute commands in container
sudo docker exec container command             # Run command
sudo docker exec -it container /bin/bash       # Interactive shell
sudo docker exec container ls /path            # List files
sudo docker exec container cat /path/file      # View file

# File verification
ls -l file                                     # File details
file file                                      # File type
md5sum file                                    # MD5 checksum
sha256sum file                                 # SHA256 checksum
stat file                                      # Full file stats

# Container management
sudo docker ps                                 # Running containers
sudo docker ps -a                              # All containers
sudo docker inspect container                  # Container details
sudo docker logs container                     # Container logs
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

# Use correct name in cp command
sudo docker cp /tmp/nautilus.txt.gpg <actual_name>:/usr/src/
```

---

### Issue: Source file not found

**Error:**
```
Error: No such file or directory
```

**Solution:**
```bash
# Check file exists
ls -l /tmp/nautilus.txt.gpg

# Check path is correct
find /tmp -name "nautilus.txt.gpg"

# Check permissions
ls -la /tmp/ | grep nautilus
```

---

### Issue: Permission denied

**Error:**
```
Error: permission denied
```

**Solution:**
```bash
# Use sudo
sudo docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/usr/src/

# Check source file permissions
ls -l /tmp/nautilus.txt.gpg

# Check if you can read the file
cat /tmp/nautilus.txt.gpg > /dev/null
```

---

### Issue: Destination directory doesn't exist

**Error:**
```
Error: no such directory
```

**Solution:**
```bash
# Check if directory exists in container
sudo docker exec ubuntu_latest ls -la /usr/

# Create directory if needed
sudo docker exec ubuntu_latest mkdir -p /usr/src

# Copy again
sudo docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/usr/src/
```

---

### Issue: File already exists

**Behavior:**
- docker cp overwrites by default
- No warning given

**Check before copying:**
```bash
sudo docker exec ubuntu_latest ls -la /usr/src/nautilus.txt.gpg
```

**Backup existing file:**
```bash
sudo docker exec ubuntu_latest cp /usr/src/nautilus.txt.gpg /usr/src/nautilus.txt.gpg.bak
```

---

## 💡 Best Practices

### 1. Verify Before Copying

```bash
# Check source file
ls -l /tmp/nautilus.txt.gpg

# Check container running
sudo docker ps | grep ubuntu_latest

# Check destination path exists
sudo docker exec ubuntu_latest ls -la /usr/src
```

---

### 2. Use Checksums for Integrity

```bash
# Before copy
md5sum /tmp/nautilus.txt.gpg > /tmp/original.md5

# After copy
sudo docker exec ubuntu_latest md5sum /usr/src/nautilus.txt.gpg > /tmp/copied.md5

# Compare
diff /tmp/original.md5 /tmp/copied.md5
```

---

### 3. Preserve Ownership When Important

```bash
# docker cp doesn't preserve UID/GID exactly
# If needed, set ownership after copy

# Check original
ls -l /tmp/nautilus.txt.gpg
# -rw-r--r-- 1 root root 1234 ...

# Set in container
sudo docker exec ubuntu_latest chown root:root /usr/src/nautilus.txt.gpg
```

---

### 4. Use Absolute Paths

```bash
# ✅ Good - absolute paths
sudo docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/usr/src/

# ⚠️ Avoid - relative paths (can be ambiguous)
sudo docker cp nautilus.txt.gpg ubuntu_latest:./
```

---

### 5. Copy Multiple Files

```bash
# Copy entire directory
sudo docker cp /tmp/files/ ubuntu_latest:/usr/src/

# Copy specific files
for file in file1 file2 file3; do
    sudo docker cp /tmp/$file ubuntu_latest:/usr/src/
done
```

---

## 📚 Docker CP Advanced Usage

### Copy with Rename

```bash
# Copy and rename
sudo docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/usr/src/renamed.gpg
```

---

### Copy from Stopped Container

```bash
# Works even if container stopped
sudo docker ps -a  # Find stopped container
sudo docker cp stopped_container:/path/file /tmp/
```

---

### Copy Entire Directory

```bash
# Copy directory and contents
sudo docker cp /tmp/mydir/ ubuntu_latest:/usr/src/

# Result: /usr/src/mydir/ created
```

---

### Copy Directory Contents Only

```bash
# Note the /. at the end
sudo docker cp /tmp/mydir/. ubuntu_latest:/usr/src/

# Result: Files copied directly to /usr/src/
```

---

### Copy with Archive Mode

```bash
# Preserve all attributes
sudo docker cp -a /tmp/nautilus.txt.gpg ubuntu_latest:/usr/src/
```

**-a flag:**
- Preserves permissions
- Preserves timestamps
- Preserves ownership (where possible)

---

## 🎯 Docker CP vs Other Methods

### Docker CP

**Pros:**
- ✅ Simple, one command
- ✅ No volume needed
- ✅ Works with stopped containers
- ✅ Good for one-time transfers

**Cons:**
- ⚠️ Not real-time
- ⚠️ Manual operation
- ⚠️ No automatic sync

---

### Volume Mount

**Pros:**
- ✅ Real-time access
- ✅ Bi-directional
- ✅ Automatic sync

**Cons:**
- ⚠️ Requires container restart
- ⚠️ More complex setup

**Example:**
```bash
docker run -v /host/path:/container/path ubuntu
```

---

### Docker Exec + Cat

**Pros:**
- ✅ Works for small files

**Cons:**
- ⚠️ Not suitable for binary files
- ⚠️ Can corrupt data

**Example:**
```bash
# Not recommended for binary/encrypted files
cat /tmp/file | sudo docker exec -i container sh -c 'cat > /usr/src/file'
```

---

## 📖 Understanding File Preservation

### What Gets Preserved

| Attribute | Preserved? | Notes |
|-----------|-----------|-------|
| **Content** | ✅ Yes | Exact binary copy |
| **Size** | ✅ Yes | Byte-for-byte |
| **Permissions** | ✅ Mostly | Read/write/execute bits |
| **Timestamps** | ⚠️ Modified | Access/modify times change |
| **Ownership** | ⚠️ Mapped | UID/GID may differ |

---

### Checksum Verification

**Why important for encrypted files:**
- Ensures integrity
- Confirms no corruption
- Validates transfer
- Security requirement

**Methods:**
```bash
# MD5 (fast, good enough for integrity)
md5sum file

# SHA256 (more secure)
sha256sum file

# SHA512 (most secure)
sha512sum file
```

---

## 🎯 Real-World Scenarios

### Scenario 1: Deploy Configuration

```bash
# Copy config file
sudo docker cp /tmp/app.conf app_container:/etc/app/

# Restart app
sudo docker restart app_container
```

---

### Scenario 2: Extract Logs

```bash
# Copy logs from container
sudo docker cp app_container:/var/log/app.log /tmp/

# Analyze logs
less /tmp/app.log
```

---

### Scenario 3: Backup Database

```bash
# Export from container
sudo docker exec db_container mysqldump -u root -p db > /tmp/backup.sql

# Copy to host
sudo docker cp db_container:/tmp/backup.sql /backups/
```

---

### Scenario 4: Update Application

```bash
# Copy new version
sudo docker cp /tmp/app-v2.jar app_container:/opt/app/app.jar

# Restart container
sudo docker restart app_container
```

---

## 🎯 Key Takeaways

1. **docker cp** transfers files between host and container
2. **Works both directions** (host↔container)
3. **No volume mount needed** for one-time transfers
4. **Preserves file content** exactly (binary-safe)
5. **Checksum verification** ensures integrity
6. **Works with stopped containers** too
7. **Use absolute paths** for clarity
8. **sudo required** if files owned by root

---

**Day 37 Complete!** 📦✨

**Remember:** docker cp is perfect for one-time file transfers, but use volumes for persistent or real-time file sharing!