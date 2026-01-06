# Day 71: Configure Jenkins Job for Package Installation 

## Task Overview
Create an automated Jenkins job to install packages on remote servers using SSH.

**Requirements:**
- Job name: `install-packages`
- String parameter: `PACKAGE`
- Target: Storage server (ststor01)
- Install plugin: Publish Over SSH
- Configure SSH connection
- Execute yum install command

---

## What Are We Doing and Why?

### The Problem Without Automation 

```
Traditional approach:
1. SSH to server manually 
2. Run yum install command 
3. Enter sudo password 
4. Wait for installation 
5. Repeat for each server 

For 10 servers = 10 times manual work! 
```

---

### The Solution: Jenkins Automation 

```
Jenkins approach:
1. Click "Build with Parameters" 
2. Enter package name 
3. Click "Build"
4. Jenkins does everything automatically! 

For 10 servers = Click once! 
```

---

### Real-World Analogy 

```
Without Jenkins:
Like personally delivering packages
to 100 houses
Takes days! 

With Jenkins:
Like using Amazon delivery service 
One click → All delivered! 

Jenkins = Your automation delivery service!
```

---

## What We're Building

```
User → Jenkins Job → Storage Server
         ↓
    1. User enters package name
    2. Jenkins connects via SSH
    3. Jenkins runs install command
    4. Package installed automatically!

Example:
User enters: "git"
Jenkins installs git on storage server 
```

---

##  Server Information

| Server | IP Address | Hostname | Username | Password | Purpose |
|--------|-----------|----------|----------|----------|---------|
| Jenkins | 172.16.238.19 | jenkins | admin | Adm!n321 | Jenkins Server |
| Storage | 172.16.238.15 | ststor01 | natasha | Bl@kW | Target Server |

---

## 📝 Implementation Steps

### Step 1: Login to Jenkins 

**Access Jenkins UI**

**Enter credentials:**
- Username: `admin`
- Password: `Adm!n321`

**Click:** `Sign in`

---

### Step 2: Install Publish Over SSH Plugin 🔌

**Why this plugin:**
```
Publish Over SSH = Bridge to remote servers

Allows Jenkins to:
✅ Connect to servers via SSH
✅ Execute commands remotely
✅ Transfer files
✅ Automate server tasks

Like remote control for servers! 📡
```

---

#### Navigate to Plugin Manager

**Click:** `Manage Jenkins`

**Click:** `Plugins`

**Click:** `Available plugins` tab

---

#### Search and Install Plugin

**In search box, type:** `Publish Over SSH`

**Find plugin:** `Publish Over SSH Plugin`

**Check the box** ✅

**Click:** `Install without restart`

---

#### Restart Jenkins

**Check box at bottom:** `Restart Jenkins when installation is complete and no jobs are running`

**Wait for restart** ⏳ (1-2 minutes)

**Login page reappears**

**Login again:** admin / Adm!n321

---

### Step 3: Configure SSH Server Connection 🌐

**Now tell Jenkins about the storage server**

---

#### Navigate to System Configuration

**Click:** `Manage Jenkins`

**Click:** `System` (or `Configure System`)

**Scroll down to:** `Publish over SSH` section

---

#### Add SSH Server

**Click:** `Add` button (next to SSH Servers)

**Fill in server details:**

---

##### Name

```
Name: StorageServer
```

**Purpose:**
```
Friendly name for this server
Used to select server in jobs
Can be anything, but descriptive!
```

---

##### Hostname

```
Hostname: 172.16.238.15
```

**This is the storage server IP** ✅

---

##### Username

```
Username: natasha
```

**SSH user on storage server**

---

##### Remote Directory

```
Remote Directory: /tmp
```

**Optional, but good practice**

**Working directory for transfers**

---

##### Use Password Authentication

**Click:** `Advanced...` button (bottom of server config)

**Check box:** `Use password authentication, or use a different key`

**Enter password:** `Bl@kW`

**Why password auth:**
```
Simpler for beginners ✅
No SSH key management needed
Quick setup

Production often uses SSH keys
More secure for real environments
```

---

#### Test Connection

**⚠️ CRITICAL STEP!**

**Click:** `Test Configuration` button

**Expected:**
```
Success ✅
```

**If you see Success:**
- Connection works! ✅
- Jenkins can reach storage server
- Credentials correct

**If you see error:**
```
Common issues:
- Wrong IP address
- Wrong username
- Wrong password
- Server unreachable
- Firewall blocking
```

---

#### Save Configuration

**Scroll to bottom**

**Click:** `Save`

---

### Understanding SSH Connection

```
Jenkins Server (172.16.238.19)
    ↓ SSH Connection
    ↓ Username: natasha
    ↓ Password: Bl@kW
Storage Server (172.16.238.15)
    ↓ Execute commands
    ↓ Install packages
    ✅ Task complete!
```

---

### Step 4: Create Jenkins Job 🏗️

**Now create the actual job**

---

#### Create New Item

**From Dashboard:**

**Click:** `New Item` (left sidebar)

**Enter name:** `install-packages`

**Must be exact!** ⚠️

**Select:** `Freestyle project`

**Click:** `OK`

---

### Understanding Job Types

```
Freestyle Project:
- Visual configuration ✅
- Point and click
- Easy for beginners
- What we're using! ✅

Pipeline:
- Code-based
- More powerful
- Advanced users
```

---

### Step 5: Configure Job Parameters 📝

**Parameters = User inputs**

---

#### Enable Parameters

**In job configuration page:**

**Find:** `General` section (top)

**Check box:** `This project is parameterized` ✅

**What this does:**
```
Allows user to provide input when running job
Like a form with fields to fill in
Our field: Package name
```

---

#### Add String Parameter

**Click:** `Add Parameter` dropdown

**Select:** `String Parameter`

**Configure parameter:**

---

##### Name

```
Name: PACKAGE
```

**⚠️ Must be UPPERCASE:** `PACKAGE`

**Why uppercase:**
```
Convention for environment variables
Makes it clear it's a parameter
Used in commands as: $PACKAGE
```

---

##### Default Value (Optional)

```
Default value: (leave empty)
```

**Or provide example:**
```
Default value: git
```

**Shows user what to enter**

---

##### Description (Optional)

```
Description: Package name to install (e.g., wget, git, curl)
```

**Helps users understand what to enter**

---

### Step 6: Configure Build Steps 🔨

**Build steps = What job actually does**

---

#### Add Build Step

**Scroll down to:** `Build Steps` section

**Click:** `Add build step` dropdown

**Select:** `Send files or execute commands over SSH`

**Why this option:**
```
Uses Publish Over SSH plugin
Connects to remote server
Executes commands there
Perfect for our task! ✅
```

---

#### Configure SSH Build Step

##### Select SSH Server

```
SSH Server: StorageServer
```

**Dropdown shows servers configured earlier**

---

##### Exec Command

**In the large text box, enter:**

```bash
echo 'Bl@kW' | sudo -S yum install -y $PACKAGE
```

**⚠️ CRITICAL:** Copy exactly as shown!

---

### Understanding the Command 🔍

```bash
echo 'Bl@kW' | sudo -S yum install -y $PACKAGE
```

**Let's break it down:**

---

#### Part 1: echo 'Bl@kW'

```
Outputs the password
Prepares it to be used
```

---

#### Part 2: | (Pipe)

```
Sends output to next command
Password goes to sudo
```

---

#### Part 3: sudo -S

```
sudo = Run as root (administrator)
-S = Read password from stdin (pipe)

Like: "Here's the password, now run as admin"
```

---

#### Part 4: yum install -y

```
yum = Package manager (like apt on Ubuntu)
install = Install command
-y = Answer "yes" to all prompts (automatic)
```

---

#### Part 5: $PACKAGE

```
$PACKAGE = Variable we defined earlier
Replaced with user input when job runs

Example:
User enters "git"
Command becomes: yum install -y git
```

---

### Complete Command Flow

```
1. echo 'Bl@kW' → Outputs password
2. | → Pipes to sudo
3. sudo -S → Uses password, runs as root
4. yum install -y → Installs package
5. $PACKAGE → Package name from user

Result: Package installed! ✅
```

---

### Step 7: Save Job Configuration 💾

**Scroll to bottom**

**Click:** `Save`

**Expected:** Returns to job page

---

## 🚀 Running the Job

### Step 8: Build with Parameters ▶️

**On job page:**

**Click:** `Build with Parameters` (left sidebar)

**Why "with Parameters":**
```
Normal "Build Now" = No inputs
"Build with Parameters" = Can enter PACKAGE name

We need to provide package name! 📝
```

---

### Step 9: Enter Package Name 📝

**You'll see form with:**

**PACKAGE field:** (text input)

**Examples to try:**
```
git     - Version control
wget    - Download tool
curl    - Transfer tool
htop    - Process viewer
tree    - Directory viewer
```

**Enter package name:** `git`

**Click:** `Build`

---

### Step 10: Monitor Build Progress 👀

**Build appears in Build History** (left sidebar)

**Shows:**
```
#1 (Build number)
[Running] or [Success/Failure] icon
```

**Click:** Build number (#1)

**Click:** `Console Output`

---

### Understanding Console Output 📊

**You'll see:**
```
Started by user admin
Building on Jenkins
SSH: Connecting to StorageServer
SSH: Executing command
Loaded plugins: ...
Installing git...
Complete! ✅
```

**Look for:**
- ✅ "Complete!" - Success!
- ✅ "Installed: git-..." - Package installed
- ❌ "Error" - Something wrong

---

## ✅ Verification

### Test 1: Successful Installation 🧪

**Expected in console:**
```
Installed:
  git.x86_64 0:1.8.3...

Complete!
Finished: SUCCESS
```

**Green checkmark** next to build number ✅

---

### Test 2: Run Again with Different Package 🔄

**Click:** `Back to Project`

**Click:** `Build with Parameters`

**Enter:** `wget`

**Click:** `Build`

**Should succeed again!** ✅

---

### Test 3: Verify on Storage Server (Optional) 🔍

**SSH to storage server:**
```bash
ssh natasha@ststor01
# Password: Bl@kW

# Check if git installed
git --version

# Should show: git version X.X.X ✅
```

---

## 📊 Complete Workflow

```
1. Login to Jenkins
   ↓
2. Install Publish Over SSH plugin
   ↓
3. Restart Jenkins
   ↓
4. Configure System
   ↓
5. Add SSH Server (StorageServer)
   ↓
6. Test SSH connection ✅
   ↓
7. Save configuration
   ↓
8. Create New Item
   ↓
9. Name: install-packages
   ↓
10. Select Freestyle project
   ↓
11. Enable parameterized build
   ↓
12. Add String Parameter: PACKAGE
   ↓
13. Add build step: SSH command
   ↓
14. Configure SSH command
   ↓
15. Save job
   ↓
16. Build with Parameters
   ↓
17. Enter package name
   ↓
18. Click Build
   ↓
19. Monitor console output
   ↓
✅ Package installed!
```

---

## 🔗 Related Commands

```bash
# On storage server (verify)
yum list installed | grep git    # Check installed
which git                         # Find binary location
git --version                     # Verify working

# Common packages to try
git       # Version control
wget      # Downloader
curl      # Transfer tool
vim       # Text editor
htop      # Process monitor
tree      # Directory viewer
```

---

## 🛠️ Troubleshooting

### Issue: Can't find Publish Over SSH plugin

**Search spelling:** `Publish Over SSH`

**Alternative:** `SSH Plugin`

**If not found:**
```
Check Available plugins tab
Try searching: "SSH"
Look for "Publish Over SSH"
```

---

### Issue: Test Configuration fails

**Error: Connection refused**
```
Cause: Wrong IP or server down
Fix: Verify IP 172.16.238.15
```

**Error: Authentication failed**
```
Cause: Wrong username/password
Fix: Verify natasha / Bl@kW
```

**Error: Timeout**
```
Cause: Firewall or network issue
Fix: Check server reachable
```

---

### Issue: Build fails with "sudo: no tty present"

**Cause:** sudo needs TTY (terminal)

**Fix:** Add to command:
```bash
echo 'Bl@kW' | sudo -S yum install -y $PACKAGE
```

**Already in our command!** ✅

---

### Issue: Build fails with "Permission denied"

**Cause:** User can't sudo

**Check on storage server:**
```bash
ssh natasha@ststor01

# Test sudo
echo 'Bl@kW' | sudo -S whoami
# Should output: root ✅
```

---

### Issue: Package already installed

**Not an error!** ✅

**yum will say:**
```
Package git already installed
Nothing to do
Complete!
```

**This is success!**

---

## 💡 Best Practices

### 1. Test SSH Connection First

```
✅ Good - test before creating job:
1. Configure SSH
2. Test Configuration
3. See Success
4. Then create job

❌ Bad - skip testing:
Create job → Fails → Debug
```

---

### 2. Use Descriptive Job Names

```
✅ Good - clear purpose:
install-packages
deploy-application
backup-database

❌ Bad - vague:
job1
test
build
```

---

### 3. Add Parameter Descriptions

```
✅ Good - helps users:
Description: "Package name to install (e.g., git, wget)"

❌ Bad - no description:
(empty)
Users confused what to enter
```

---

### 4. Check Console Output

```
✅ Good - verify success:
Check console after build
Look for "Complete!"
Verify no errors

❌ Bad - assume success:
Click build → Walk away
Might have failed silently
```

---

## 🎯 Key Takeaways

1. **Automation** saves time ⏰
2. **Publish Over SSH** connects to servers 🌐
3. **Parameters** make jobs flexible 📝
4. **Test Configuration** before using ✅
5. **Console Output** shows what happened 📊
6. **$PACKAGE** replaced with user input 🔄
7. **sudo -S** reads password from pipe 🔐
8. **yum install -y** auto-confirms 🚀
9. **Reusable job** for any package 📦
10. **One click** beats manual SSH! 🎉

---

**Day 71 Complete!** 🎉✨

**Remember:** Jenkins automates repetitive tasks - instead of SSH-ing to servers manually, create a job once and run it with a single click whenever needed!