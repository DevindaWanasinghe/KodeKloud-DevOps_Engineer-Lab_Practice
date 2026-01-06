# Day 68: Set Up Jenkins Server 🔧

## Task Overview
Install and configure Jenkins CI/CD server on a dedicated Jenkins machine.

**Requirements:**
- Install Jenkins using yum
- Admin username: `theadmin`
- Admin password: `Adm!n321`
- Full name: `John`
- Email: `john@jenkins.stratos.xfusioncorp.com`
- Access via Jenkins UI button

---

## What Are We Doing and Why?

### What is Jenkins? 

**Jenkins = Automation server for CI/CD**

```
Think of Jenkins like a factory manager 

Developers write code → Push to Git
    ↓
Jenkins sees the change
    ↓
Automatically:
1. Tests the code 
2. Builds the application 
3. Deploys to servers 

No manual work needed!
```

---

### What is CI/CD? 

**CI/CD = Continuous Integration / Continuous Delivery**

```
Without CI/CD:
Developer finishes code
    ↓
Manual testing (slow) 
    ↓
Manual deployment (error-prone) 
    ↓
Takes days/weeks 

With CI/CD (Jenkins):
Developer finishes code
    ↓
Auto-test (fast) 
    ↓
Auto-deploy (reliable) 
    ↓
Takes minutes! 
```

---

### Why Use yum? 

**yum = Package manager for Linux**

```
Like an app store for Linux:

Without yum:
❌ Download files manually
❌ Check dependencies
❌ Configure everything
❌ Very complex!

With yum:
✅ One command installs everything
✅ Handles dependencies automatically
✅ Updates easily
✅ Much simpler!
```

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | Dynamic | thor | mjolnir123 |
| Jenkins | jenkins.stratos.xfusioncorp.com | Dynamic | root | S3curePass |

---

## 📝 Implementation Steps

### Step 1: SSH from Jump Host to Jenkins Server 

**From jump_host:**
```bash
ssh root@jenkins
# Password: S3curePass
```

**Expected prompt:**
```
[root@jenkins ~]#
```

**Why root:**
```
Root user = Administrator
Has permission to install software
Required for system-level changes
```

---

### Step 2: Install Prerequisites 

#### Install wget

```bash
yum install wget -y
```

**What is wget:**
```
wget = Download tool for Linux
Like a download manager
Gets files from internet
Required to download Jenkins repo
```

**Expected output:**
```
Complete!
```

---

#### Install Java

```bash
yum install java-17-openjdk -y
```

**Why Java required:**
```
Jenkins is written in Java ☕
Like:
- Python needs Python interpreter
- Node.js needs Node runtime
- Jenkins needs Java runtime

Without Java: Jenkins won't start! ❌
```

**Expected output:**
```
Complete!
```

---

**Verify Java installed:**
```bash
java -version
```

**Expected:**
```
openjdk version "17.0.x"
```

---

### Step 3: Add Jenkins Repository 

#### Download Jenkins Repository File

```bash
wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
```

**Command breakdown:**
- `wget` - Download tool
- `-O /etc/yum.repos.d/jenkins.repo` - Save to this location
- `https://pkg.jenkins.io...` - Download from here

**What it does:**
```
Tells yum where to find Jenkins packages
Like adding a new app store to phone
```

---

#### Import Jenkins GPG Key

```bash
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
```

**What is GPG key:**
```
GPG = Security verification
Like a wax seal on letter 
Proves package is authentic
Prevents fake/malicious software
```

---

### Step 4: Install Jenkins 

```bash
yum install jenkins -y
```

**What happens:**
```
1. yum finds jenkins package
2. Downloads Jenkins files
3. Installs to /usr/share/jenkins
4. Creates jenkins user
5. Sets up service files
6. Ready to start!
```

**Expected output:**
```
Complete!
```

---

### Step 5: Start Jenkins Service 

```bash
systemctl start jenkins
```

**What this does:**
```
Starts Jenkins server
Runs in background
Listens on port 8080
```

---

**If timeout error occurs:**

**Create override directory:**
```bash
mkdir -p /etc/systemd/system/jenkins.service.d/
```

**Create override file:**
```bash
vi /etc/systemd/system/jenkins.service.d/override.conf
```

**Add this content:**
```ini
[Service]
TimeoutStartSec=300
```

**Save and reload:**
```bash
systemctl daemon-reload
systemctl start jenkins
```

---

### Step 6: Enable Jenkins (Auto-start) 

```bash
systemctl enable jenkins
```

**What enable does:**
```
Starts Jenkins automatically when server boots
Like apps that auto-start on phone
Ensures Jenkins always available
```

**Expected output:**
```
Created symlink...
```

---

### Step 7: Verify Jenkins Running 

```bash
systemctl status jenkins
```

**Expected output:**
```
● jenkins.service - Jenkins Continuous Integration Server
   Loaded: loaded
   Active: active (running) 
```

**Check for:**
-  Active: `active (running)` (green)
-  No error messages

**Press `q` to exit**

---

### Understanding systemctl Commands

```bash
systemctl start jenkins     # Start service
systemctl stop jenkins      # Stop service
systemctl restart jenkins   # Restart service
systemctl status jenkins    # Check status
systemctl enable jenkins    # Auto-start on boot
systemctl disable jenkins   # Don't auto-start
```

---

### Step 8: Check Jenkins Port 🔌

```bash
netstat -tulpn | grep 8080
```

**Or:**
```bash
ss -tulpn | grep 8080
```

**Expected:**
```
tcp  0  0  :::8080  :::*  LISTEN  12345/java
```

**Shows:** Jenkins listening on port 8080 

---

### Step 9: Get Initial Admin Password 

```bash
cat /var/lib/jenkins/secrets/initialAdminPassword
```

**Expected output:**
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

**Copy this password!** (You'll need it in UI)

**What is this:**
```
Initial unlock password
Generated during installation
Security measure
One-time use only
```

---

## 🌐 Web UI Configuration

### Step 10: Access Jenkins UI 

**Click "Jenkins" button in lab interface**

**Or access:** `http://jenkins-server-ip:8080`

**Expected:** Jenkins unlock screen

---

### Step 11: Unlock Jenkins 

**Paste initial admin password**

```
From: /var/lib/jenkins/secrets/initialAdminPassword
```

**Click:** `Continue`

---

### Step 12: Install Plugins 🔌

**Select:** `Install suggested plugins`

**Why suggested plugins:**
```
Core functionality:
- Git integration
- Pipeline support
- Build tools
- Email notifications
- Security features

Like installing essential apps on phone
```

**Wait for installation** (2-3 minutes) 

**All boxes should turn green** 

---

### Step 13: Create Admin User 

**Fill form exactly as required:**

| Field | Value | Why |
|-------|-------|-----|
| Username | `theadmin` | Required exact name |
| Password | `Adm!n321` |  Case sensitive! |
| Full name | `John` | Display name |
| E-mail | `john@jenkins.stratos.xfusioncorp.com` | Admin email |

** CRITICAL:**
```
Username: theadmin (lowercase, no spaces)
Password: Adm!n321 (capital A, exclamation mark!)

Copy-paste if possible to avoid typos!
```

**Click:** `Save and Continue`

---

### Step 14: Instance Configuration 

**Jenkins URL shown:**
```
https://8080-port-xxx.labs.kodekloud.com/
```

**Just click:** `Save and Finish`

**Then click:** `Start using Jenkins`

---

### Step 15: Verify Admin User 

**In Jenkins Dashboard:**

**Check top-right corner:**
- Should show: `John` (full name)
- Click profile → Should show: `theadmin` (username)

**Verify in users list:**
1. Click `Manage Jenkins` (left sidebar)
2. Click `Users`
3. Should see: `theadmin` in list 

---

## Complete Workflow

```
1. SSH to jump_host
   ↓
2. SSH to jenkins server (root/S3curePass)
   ↓
3. Install wget
   ↓
4. Install Java (JDK 17)
   ↓
5. Download Jenkins repo file
   ↓
6. Import Jenkins GPG key
   ↓
7. Install Jenkins via yum
   ↓
8. Start Jenkins service
   ↓
9. Enable Jenkins auto-start
   ↓
10. Verify service running
   ↓
11. Get initial password
   ↓
12. Access Jenkins UI
   ↓
13. Unlock with initial password
   ↓
14. Install suggested plugins
   ↓
15. Create admin user (theadmin)
   ↓
16. Configure instance
   ↓
17. Access dashboard
   ↓
Jenkins server ready!
```

---

## Verification Checklist

```bash
# On Jenkins server
systemctl status jenkins        # Should show: active (running)
netstat -tulpn | grep 8080     # Should show: LISTEN on 8080
java -version                   # Should show: Java 17

# In Jenkins UI
# Top-right shows: John
# Manage Jenkins → Users shows: theadmin
# Dashboard accessible
```

---

## 🔗 Related Commands

```bash
# Service management
systemctl start jenkins         # Start Jenkins
systemctl stop jenkins          # Stop Jenkins
systemctl restart jenkins       # Restart Jenkins
systemctl status jenkins        # Check status
systemctl enable jenkins        # Enable auto-start
systemctl disable jenkins       # Disable auto-start

# Logs
journalctl -u jenkins -f        # Follow Jenkins logs
journalctl -u jenkins --since "10 minutes ago"  # Recent logs
tail -f /var/log/jenkins/jenkins.log  # Jenkins application log

# Process
ps aux | grep jenkins           # Check Jenkins process
netstat -tulpn | grep 8080     # Check port usage

# Files
ls -la /var/lib/jenkins/        # Jenkins home directory
cat /var/lib/jenkins/secrets/initialAdminPassword  # Initial password
```

---

## 🛠️ Troubleshooting

### Issue: wget command not found

**Error:**
```
sudo: wget: command not found
```

**Fix:**
```bash
yum install wget -y
```

---

### Issue: Jenkins service fails to start

**Error:**
```
Job for jenkins.service failed
```

**Check logs:**
```bash
journalctl -u jenkins -n 50
```

**Common causes:**

#### Java not installed
```bash
# Check Java
java -version

# Install if missing
yum install java-17-openjdk -y
```

#### Port 8080 in use
```bash
# Check what's using port
netstat -tulpn | grep 8080

# Kill process or change Jenkins port
```

#### Timeout issue
```bash
# Create override
mkdir -p /etc/systemd/system/jenkins.service.d/
vi /etc/systemd/system/jenkins.service.d/override.conf

# Add:
[Service]
TimeoutStartSec=300

# Reload and restart
systemctl daemon-reload
systemctl start jenkins
```

---

### Issue: Can't open file for writing

**Error:**
```
E212: Can't open file for writing
```

**Cause:** Directory doesn't exist

**Fix:**
```bash
# Create directory first
mkdir -p /etc/systemd/system/jenkins.service.d/

# Then create file
vi /etc/systemd/system/jenkins.service.d/override.conf
```

---

### Issue: Invalid credentials in UI

**Symptom:** Can't login with theadmin

**Check:**
- ✅ Username: `theadmin` (lowercase)
- ✅ Password: `Adm!n321` (capital A, !)
- ✅ Case sensitive!

**Reset if needed:**
```bash
# Edit config
vi /var/lib/jenkins/config.xml

# Find: <useSecurity>true</useSecurity>
# Change to: <useSecurity>false</useSecurity>

# Restart Jenkins
systemctl restart jenkins
```

---

### Issue: Jenkins UI blank/white page

**Wait 30-60 seconds and refresh** ⏳

**Or clear browser cache and try again**

---

## 💡 Best Practices

### 1. Always Use Strong Passwords

```
✅ Good: Adm!n321 (letters, numbers, symbols)
❌ Bad: admin123 (easily guessed)
```

---

### 2. Enable Jenkins on Boot

```bash
# ✅ Good - auto-starts
systemctl enable jenkins

# ❌ Bad - manual start needed
# (not running enable command)
```

---

### 3. Keep Jenkins Updated

```bash
# Check for updates
yum update jenkins

# Or in UI: Manage Jenkins → System Information
```

---

### 4. Backup Jenkins Home

```bash
# Backup directory
tar -czf jenkins-backup.tar.gz /var/lib/jenkins/
```

---

## 🎯 Key Takeaways

1. **Jenkins** = CI/CD automation server 🤖
2. **yum** = Package manager (easy installation) 📦
3. **Java** required (Jenkins runs on Java) ☕
4. **Port 8080** = Jenkins default port 🔌
5. **systemctl** manages services 🔧
6. **Initial password** one-time unlock 🔑
7. **Plugins** extend functionality 🔌
8. **Admin user** = theadmin with Adm!n321 👤
9. **Case sensitive** passwords! ⚠️
10. **Verify running** with systemctl status ✅

---

**Day 68 Complete!** 🎉✨

**Remember:** Jenkins is your automation factory manager - install it once, and it will handle building, testing, and deploying your code automatically!