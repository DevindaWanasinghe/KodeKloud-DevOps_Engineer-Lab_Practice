# Day 10: Linux Bash Backup Script

## ask Overview
Create an automated backup script on App Server 3 that:
- Zips `/var/www/html/beta` directory
- Saves locally to `/backup/`
- Copies to Nautilus Backup Server without password prompt
- Runs as regular user (no sudo in script)

**Script Location:** `/scripts/beta_backup.sh` on App Server 3

---

## 🎯 Requirements

### What the Script Must Do:
1. Create zip archive named `xfusioncorp_beta.zip` of `/var/www/html/beta`
2. Save archive in `/backup/` on App Server 3
3. Copy archive to Backup Server (`stbkp01`) at `/backup/`
4. No password prompts during execution
5. Run as regular user (`banner`) without sudo

**Important:** Install `zip` package manually before running script

---

##  Server Information

| Server | IP Address | Username | Password |
|--------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | thor | mjolnir123 |
| App Server 3 | 172.16.238.12 | banner | BigGr33n |
| Backup Server | 172.16.238.16 | clint | H@wk3y3 |

---

## 📝 Step-by-Step Implementation

### Phase 1: Pre-flight Setup on App Server 3

#### Step 1: Login to App Server 3

```bash
# From jump host
ssh banner@172.16.238.12
# Password: BigGr33n
```

---

#### Step 2: Create Required Directories

```bash
mkdir -p /backup /scripts
```

**Command breakdown:**
- `mkdir -p` - Create directories (skip if exist, no error)
- Creates `/backup` - Local backup storage
- Creates `/scripts` - Script storage location

**If permission denied:**
```bash
# Run as root/admin (outside the script)
sudo chown banner:banner /scripts
sudo chmod 755 /scripts
```

---

#### Step 3: Install zip Package

**Switch to root:**
```bash
sudo su -
```

**Install zip:**
```bash
yum install -y zip
```

**Verify installation:**
```bash
zip --version
```

**Expected output:**
```
Zip 3.0 (July 5th 2008)
```

**Exit root:**
```bash
exit
```

---

### Phase 2: Setup Passwordless SSH

This allows the script to copy files without password prompts.

#### Step 1: Generate SSH Key Pair

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
```

**Command breakdown:**
- `ssh-keygen` - SSH key generator
- `-t ed25519` - Modern encryption algorithm (faster, more secure)
- `-f ~/.ssh/id_ed25519` - File path for the key
- `-N ""` - No passphrase (empty password for automation)

**What it creates:**
```
~/.ssh/id_ed25519     → Private key (keep secret!)
~/.ssh/id_ed25519.pub → Public key (can share)
```

**Security note:**
- Private key stays on App Server 3
- Public key copied to Backup Server
- Enables automation but keep private key secure

---

#### Step 2: Copy Public Key to Backup Server

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub clint@172.16.238.16
```

**Command breakdown:**
- `ssh-copy-id` - Copies public key to remote server
- `-i ~/.ssh/id_ed25519.pub` - Specify which public key
- `clint@172.16.238.16` - Remote user and server

**When prompted:**
- Enter clint's password: `H@wk3y3` (one-time only)

**What it does:**
- Adds public key to `/home/clint/.ssh/authorized_keys` on backup server
- Future connections won't require password

---

#### Step 3: Test Passwordless Connection

```bash
scp /etc/hosts clint@172.16.238.16:/tmp/
```

**Expected result:**
- ✅ File copies without password prompt
- ✅ SSH key setup is correct

---

### Phase 3: Create the Backup Script

#### Step 1: Navigate to Scripts Directory

```bash
cd /scripts
```

---

#### Step 2: Create the Script File

```bash
vi beta_backup.sh
```

**Or use nano:**
```bash
nano beta_backup.sh
```

---

#### Step 3: Add Script Content

```bash
#!/bin/bash
# /scripts/beta_backup.sh
# Purpose: create xfusioncorp_beta.zip from /var/www/html/beta and copy to backup server

set -euo pipefail

SRC_DIR="/var/www/html/beta"
LOCAL_BACKUP_DIR="/backup"
ARCHIVE_NAME="xfusioncorp_beta.zip"
REMOTE_USER="clint"
REMOTE_HOST="172.16.238.16"
REMOTE_DIR="/backup"


# Check source directory exists
if [ ! -d "$SRC_DIR" ]; then
  echo "ERROR: source directory $SRC_DIR not found" >&2
  exit 2
fi


# Create local backup directory
mkdir -p "$LOCAL_BACKUP_DIR"


# Create zip archive
zip -r -q "${LOCAL_BACKUP_DIR}/${ARCHIVE_NAME}" "$SRC_DIR"


# Verify archive was created
if [ ! -f "${LOCAL_BACKUP_DIR}/${ARCHIVE_NAME}" ]; then
  echo "ERROR: archive creation failed" >&2
  exit 3
fi


# Copy to backup server
scp "${LOCAL_BACKUP_DIR}/${ARCHIVE_NAME}" "${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_DIR}/"


echo "Backup saved to ${LOCAL_BACKUP_DIR}/${ARCHIVE_NAME} and copied to ${REMOTE_HOST}:${REMOTE_DIR}/"
exit 0
```

**Save and exit:**
- **vi:** Press `Esc`, type `:wq`, press `Enter`
- **nano:** Press `Ctrl+O`, `Enter`, then `Ctrl+X`

---

### Script Explanation

| Line/Section | Purpose |
|--------------|---------|
| `#!/bin/bash` | Tells system to run with bash |
| `set -euo pipefail` | Exit on error, fail on undefined variables |
| `SRC_DIR=...` | Define source directory to backup |
| `LOCAL_BACKUP_DIR=...` | Local temporary backup location |
| `ARCHIVE_NAME=...` | Name of zip file |
| `REMOTE_USER/HOST/DIR` | Backup server connection details |
| `if [ ! -d "$SRC_DIR" ]` | Check source exists before proceeding |
| `mkdir -p "$LOCAL_BACKUP_DIR"` | Create backup directory if needed |
| `zip -r -q ...` | Create zip archive recursively, quietly |
| `if [ ! -f ... ]` | Verify zip was created successfully |
| `scp ...` | Copy to backup server (no password) |

---

#### Step 4: Make Script Executable

```bash
chmod +x /scripts/beta_backup.sh
```

**If permission denied:**
```bash
# Have admin run this once:
sudo chown -R banner:banner /scripts
# Then retry chmod +x
```

---

### Phase 4: Test the Script

#### Run the Script

```bash
/scripts/beta_backup.sh
```

**Expected output:**
```
Backup saved to /backup/xfusioncorp_beta.zip and copied to 172.16.238.16:/backup/
```

---

#### Verify Local Backup

```bash
ls -lh /backup/xfusioncorp_beta.zip
```

**Expected output:**
```
-rw-r--r-- 1 banner banner 2.3M Dec 26 10:30 /backup/xfusioncorp_beta.zip
```

---

#### Verify Remote Backup

```bash
ssh clint@172.16.238.16 "ls -lh /backup/xfusioncorp_beta.zip"
```

**Expected output:**
```
-rw-r--r-- 1 clint clint 2.3M Dec 26 10:30 /backup/xfusioncorp_beta.zip
```

---

## 🔄 Optional: Automate with Cron

Schedule daily backups at 2:00 AM.

### Step 1: Open Crontab Editor

```bash
crontab -e
```

---

### Step 2: Add Cron Job

```bash
0 2 * * * /scripts/beta_backup.sh >> /var/log/beta_backup.log 2>&1
```

**Cron syntax explained:**

```
0   2   *   *   *   /scripts/beta_backup.sh >> /var/log/beta_backup.log 2>&1
│   │   │   │   │   │
│   │   │   │   │   └─ Redirect output and errors to log
│   │   │   │   └─ Day of week (0-7, 0/7=Sunday)
│   │   │   └─ Month (1-12)
│   │   └─ Day of month (1-31)
│   └─ Hour (0-23)
└─ Minute (0-59)
```

**This schedule:**
- `0` - At minute 0
- `2` - At 2 AM
- `* * *` - Every day, every month, every day of week

---

### Step 3: Save and Verify

**Save:**
- **vi:** `Esc`, `:wq`, `Enter`
- **nano:** `Ctrl+O`, `Enter`, `Ctrl+X`

**Verify cron job:**
```bash
crontab -l
```

**Expected output:**
```
0 2 * * * /scripts/beta_backup.sh >> /var/log/beta_backup.log 2>&1
```

---

### Step 4: Check Logs Later

```bash
cat /var/log/beta_backup.log
```

---

## 📊 Complete Workflow Summary

```
1. Login to App Server 3 (banner)
   ↓
2. Create directories (/backup, /scripts)
   ↓
3. Install zip package (as root)
   ↓
4. Generate SSH key pair
   ↓
5. Copy public key to backup server
   ↓
6. Test passwordless connection
   ↓
7. Create backup script
   ↓
8. Make script executable
   ↓
9. Test script execution
   ↓
10. Verify backups (local & remote)
   ↓
11. (Optional) Schedule with cron
   ↓
✅ Automated backup system ready
```

---

## 🎯 Key Takeaways

1. **No sudo in script** - All setup done outside script
2. **Passwordless SSH** - ssh-keygen + ssh-copy-id enables automation
3. **Error handling** - Script checks before proceeding
4. **Zip package** - Must be installed manually before script runs
5. **Variables** - Make script easy to modify
6. **Testing** - Always test before scheduling
7. **Logging** - Cron job redirects output to log file

---

## ✅ Verification Checklist

- [ ] zip package installed
- [ ] /backup directory exists
- [ ] /scripts directory exists with correct permissions
- [ ] SSH key pair generated
- [ ] Public key copied to backup server
- [ ] Passwordless SSH tested
- [ ] Script created at /scripts/beta_backup.sh
- [ ] Script is executable (chmod +x)
- [ ] Script runs without errors
- [ ] Local backup file exists
- [ ] Remote backup file exists
- [ ] (Optional) Cron job configured

---

## 🔗 Related Commands

```bash
# Directory operations
mkdir -p /path/to/directory
ls -la /directory

# Permissions
chmod +x script.sh
chmod 755 script.sh
chown user:group file

# SSH key management
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
ssh-copy-id user@host
ssh-add ~/.ssh/id_ed25519

# File operations
zip -r archive.zip /source/directory
unzip archive.zip
scp file.txt user@host:/path/

# Cron management
crontab -e    # Edit cron jobs
crontab -l    # List cron jobs
crontab -r    # Remove all cron jobs

# Testing
bash -n script.sh    # Check syntax
bash -x script.sh    # Debug mode
```

---

##  Troubleshooting

### Issue: Permission denied when creating script

**Solution:**
```bash
sudo chown banner:banner /scripts
sudo chmod 755 /scripts
```

---

### Issue: SSH still asks for password

**Check 1: Key permissions**
```bash
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

**Check 2: Verify key on remote server**
```bash
ssh clint@172.16.238.16 "cat ~/.ssh/authorized_keys"
```

---

### Issue: zip command not found

**Solution:**
```bash
sudo yum install -y zip
```

---

### Issue: Source directory not found

**Check:**
```bash
ls -la /var/www/html/beta
```

**Create if needed:**
```bash
sudo mkdir -p /var/www/html/beta
```

---

### Issue: Script fails with "command not found"

**Check:**
```bash
which zip
which scp
```

**Ensure PATH is set:**
```bash
echo $PATH
```

---

## 💡 Best Practices

### 1. Script Safety
```bash
# Always use at top of scripts
set -euo pipefail
```

### 2. Use Variables
```bash
# Makes maintenance easier
BACKUP_DIR="/backup"
ARCHIVE_NAME="backup-$(date +%Y%m%d).zip"
```

### 3. Add Timestamps
```bash
# Unique backups
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
ARCHIVE_NAME="beta_backup_${TIMESTAMP}.zip"
```

### 4. Email Notifications
```bash
# At end of script
echo "Backup completed" | mail -s "Backup Status" admin@example.com
```

### 5. Retention Policy
```bash
# Delete backups older than 7 days
find /backup -name "*.zip" -mtime +7 -delete
```

### 6. Error Logging
```bash
# Log all errors
exec 2>>/var/log/beta_backup_errors.log
```

---

## 📚 Common Cron Schedule Examples

| Schedule | Cron Expression | Meaning |
|----------|-----------------|---------|
| Every 5 minutes | `*/5 * * * *` | Testing/monitoring |
| Every hour | `0 * * * *` | Hourly tasks |
| Daily at midnight | `0 0 * * *` | Daily backups |
| Daily at 2 AM | `0 2 * * *` | Night backups |
| Weekly (Sunday 2 AM) | `0 2 * * 0` | Weekly maintenance |
| Monthly (1st, 2 AM) | `0 2 1 * *` | Monthly reports |
| Weekdays 9 AM | `0 9 * * 1-5` | Business hours |

---

**Day 10 Complete!** 💾✨