# Day 73: Jenkins Scheduled Jobs ⏰

## Task Overview
Create a scheduled Jenkins job to automatically copy Apache logs from App Server 2 to Storage Server every 5 minutes.

**Requirements:**
- Job name: `copy-logs`
- Schedule: Every 5 minutes (*/5 * * * *)
- Source: App Server 2 Apache logs (/var/log/httpd/)
- Destination: Storage Server (/usr/src/devops/)
- Copy both: access_log and error_log

---

## What Are We Doing and Why?

### The Problem 

```
App Server 2 has Apache running
Apache generates logs:
- access_log (who visited)
- error_log (what went wrong)

Issues:
❌ Logs only on one server
❌ If server crashes, logs lost
❌ Hard to analyze across servers
❌ Manual copying tedious
```

---

### The Solution: Scheduled Jenkins Job 

```
Jenkins job runs automatically:
Every 5 minutes:
1. Connect to App Server 2 
2. Copy Apache logs 
3. Store on Storage Server 
4. Repeat forever 

Benefits:
✅ Automated backup
✅ Centralized logs
✅ Always available
✅ No manual work
```

---

### Real-World Analogy 

```
Without Automation:
Like manually photocopying documents
every 5 minutes 
All day, every day 
Exhausting!

With Jenkins Scheduled Job:
Like a copy machine with timer ⏲
Automatically copies every 5 minutes 
You just check results 
Relaxing!
```

---

## Why Centralized Logging?

```
Scenario: Apache crashes at 3 AM 

Without Centralized Logs:
- Logs on crashed server 
- Can't see what went wrong 
- Difficult troubleshooting 

With Centralized Logs:
- Logs safely on Storage Server 
- Review what happened 
- Fix the issue quickly 
```

---

## Architecture

```
App Server 2 (172.16.238.11)
    ├── Apache running
    └── Generates logs:
        ├── /var/log/httpd/access_log
        └── /var/log/httpd/error_log

        ↓ Every 5 minutes

Jenkins (172.16.238.19)
    ├── Scheduled job: copy-logs
    ├── Cron: */5 * * * *
    └── SSH command executes

        ↓ Copies to

Storage Server (172.16.238.15)
    └── /usr/src/devops/
        ├── access_log 
        └── error_log 
```

---

## Server Information

| Server | IP Address | Hostname | Username | Password | Purpose |
|--------|-----------|----------|----------|----------|---------|
| Jenkins | 172.16.238.19 | jenkins | admin | Adm!n321 | CI/CD Server |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ | Source (Apache) |
| Storage Server | 172.16.238.15 | ststor01 | natasha | Bl@kW | Destination (Logs) |

---

## 📝 Implementation Steps

### Step 1: Login to Jenkins 

**Access Jenkins UI**

**Enter credentials:**
- Username: `admin`
- Password: `Adm!n321`

**Click:** `Sign in`

---

### Step 2: Verify/Install Publish Over SSH Plugin 

**Check if already installed:**

**Click:** `Manage Jenkins`

**Click:** `System`

**Scroll down:** Look for "Publish over SSH" section

**If found:** Skip to Step 3 

**If not found:** Install plugin:

---

#### Install Plugin

**Click:** `Manage Jenkins` → `Plugins` → `Available plugins`

**Search:** `Publish Over SSH`

**Check box** next to it 

**Click:** `Install without restart`

**Check:** `Restart Jenkins when installation is complete`

**Wait for restart** (1-2 minutes) 

**Login again:** admin / Adm!n321

---

### Step 3: Configure SSH Server Connection 

**Navigate to System Configuration:**

**Click:** `Manage Jenkins`

**Click:** `System` (or `Configure System`)

**Scroll down to:** `Publish over SSH` section

---

#### Add Storage Server

**Click:** `Add` button (next to SSH Servers)

**Configure:**

---

##### Name

```
Name: StorageServer
```

---

##### Hostname

```
Hostname: 172.16.238.15
```

**Or:** `ststor01.stratos.xfusioncorp.com`

---

##### Username

```
Username: natasha
```

---

##### Remote Directory

```
Remote Directory: /
```

**Root directory for operations**

---

##### Password Authentication

**Click:** `Advanced...` button

**Check box:** `Use password authentication, or use a different key`

**Password:** `Bl@kW`

---

#### Test Connection ⚡

**⚠️ CRITICAL STEP!**

**Click:** `Test Configuration` button

**Expected:**
```
Success ✅
```

**If failed:**
- Check IP address
- Check username/password
- Check server accessible

---

#### Save Configuration

**Scroll to bottom**

**Click:** `Save`

---

### Step 4: Create Jenkins Job 🏗️

**From Dashboard:**

**Click:** `New Item` (left sidebar)

**Enter name:** `copy-logs`

**⚠️ Must be exact!**

**Select:** `Freestyle project`

**Click:** `OK`

---

### Step 5: Configure Build Triggers ⏰

**In job configuration page:**

**Find:** `Build Triggers` section

**Check box:** `Build periodically` ✅

---

#### Enter Cron Schedule

**In Schedule box, enter:**

```
*/5 * * * *
```

**⚠️ Must be exact format!**

---

### Understanding Cron Syntax 🕐

```
*/5 * * * *
│   │ │ │ │
│   │ │ │ └── Day of week (0-7, Sun=0 or 7)
│   │ │ └──── Month (1-12)
│   │ └────── Day of month (1-31)
│   └──────── Hour (0-23)
└──────────── Minute (0-59)

*/5 = Every 5 minutes
* = Every (any value)
```

---

#### Cron Examples

```
*/5 * * * *   = Every 5 minutes ✅ (our task)
*/10 * * * *  = Every 10 minutes
0 * * * *     = Every hour (at minute 0)
0 0 * * *     = Every day at midnight
0 9 * * *     = Every day at 9 AM
0 9 * * 1     = Every Monday at 9 AM
```

---

### Step 6: Configure Build Steps 🔨

**Scroll down to:** `Build Steps` section

**Click:** `Add build step` dropdown

**Select:** `Send files or execute commands over SSH`

---

#### Configure SSH Build Step

**SSH Server:**
```
Select: StorageServer
```

**Transfer Set configuration:**

---

##### Source Files

```
Source files: (LEAVE EMPTY!)
```

**Why empty:**
```
Logs are on App Server 2
Not in Jenkins workspace
We'll use command instead ✅
```

---

##### Remove Prefix

```
Remove prefix: (LEAVE EMPTY!)
```

---

##### Remote Directory

```
Remote directory: (LEAVE EMPTY!)
```

---

##### Exec Command (Critical!)

**In the large text box, enter:**

```bash
sshpass -p 'Am3ric@' scp -o StrictHostKeyChecking=no steve@172.16.238.11:/var/log/httpd/*log /usr/src/devops/
```

**⚠️ Copy exactly!**

---

### Understanding the Command 🔍

```bash
sshpass -p 'Am3ric@' scp -o StrictHostKeyChecking=no steve@172.16.238.11:/var/log/httpd/*log /usr/src/devops/
```

**Let's break it down:**

---

#### Part 1: sshpass -p 'Am3ric@'

```
sshpass = Tool for non-interactive SSH
-p = Password parameter
'Am3ric@' = Steve's password on App Server 2

Provides password automatically
No manual typing needed! ✅
```

---

#### Part 2: scp

```
scp = Secure Copy Protocol
Like cp (copy) but over SSH
Copies files between servers securely
```

---

#### Part 3: -o StrictHostKeyChecking=no

```
-o = Options flag
StrictHostKeyChecking=no = Don't ask about host key

Prevents: "Are you sure you want to connect (yes/no)?"
Auto-accepts connection ✅
```

---

#### Part 4: steve@172.16.238.11

```
steve = Username on App Server 2
172.16.238.11 = App Server 2 IP address

Connects to source server
```

---

#### Part 5: /var/log/httpd/*log

```
/var/log/httpd/ = Apache log directory
*log = Wildcard for all files ending with "log"

Matches:
- access_log ✅
- error_log ✅

Copies both files! 🎯
```

---

#### Part 6: /usr/src/devops/

```
Destination directory on Storage Server
Where logs will be saved
Task requirement! ✅
```

---

### Complete Command Flow

```
1. From Storage Server (natasha's context):
   ↓
2. Use sshpass to provide password
   ↓
3. Run scp (secure copy)
   ↓
4. Skip host key verification
   ↓
5. Connect to steve@stapp02
   ↓
6. Copy /var/log/httpd/*log
   ↓
7. To local /usr/src/devops/
   ↓
✅ Both log files copied!
```

---

### Step 7: Save Job Configuration 💾

**Scroll to bottom**

**Click:** `Save`

**Expected:** Returns to job page

---

### Step 8: Test Job Immediately 🧪

**On job page:**

**Click:** `Build Now` (left sidebar)

**Build starts immediately** (don't wait 5 minutes)

**Wait for build to complete** ⏳

---

### Step 9: Check Console Output 📊

**In Build History:**

**Click:** Build number (#1)

**Click:** `Console Output`

---

**Expected output:**
```
Started by user admin
Running as SYSTEM
Building in workspace /var/lib/jenkins/workspace/copy-logs
SSH: Connecting from host [jenkins.stratos.xfusioncorp.com]
SSH: Connecting with configuration [StorageServer] ...
SSH: EXEC: completed after 800 ms
SSH: Disconnecting configuration [StorageServer] ...
SSH: Transferred 0 file(s)
Build step 'Send files or execute commands over SSH' changed build result to SUCCESS
Finished: SUCCESS
```

---

**Understanding "0 file(s)":**
```
Jenkins says: 0 files transferred

Why?
Jenkins didn't transfer files directly
Storage Server executed command
Storage Server pulled files from App Server 2

This is NORMAL! ✅
Files still copied successfully!
```

---

## ✅ Verification

### Verify on Storage Server 🔍

**SSH to Storage Server:**

```bash
ssh natasha@172.16.238.15
# Password: Bl@kW
```

---

**Navigate to destination:**

```bash
cd /usr/src/devops
```

---

**List files:**

```bash
ls -l
```

---

**Expected output:**
```
total 4
-rw-r--r-- 1 natasha natasha   0 Dec 19 15:58 access_log
-rw-r--r-- 1 natasha natasha 723 Dec 19 15:58 error_log
```

---

**Verify:**
- ✅ access_log present
- ✅ error_log present
- ✅ Recent timestamp
- ✅ Owned by natasha

---

### Check File Contents

```bash
# View access log
cat access_log

# View error log
cat error_log

# Check file sizes
du -h *log
```

---

### Wait and Check Again

**Wait 5 minutes** ⏰

**Run ls -l again**

**Timestamps should update!** ✅

**Proves job running automatically**

---

## 📊 Complete Workflow

```
1. Login to Jenkins
   ↓
2. Verify Publish Over SSH plugin
   ↓
3. Configure System
   ↓
4. Add SSH Server (StorageServer)
   ↓
5. Test connection ✅
   ↓
6. Save configuration
   ↓
7. Create New Item
   ↓
8. Name: copy-logs
   ↓
9. Select Freestyle project
   ↓
10. Enable Build periodically
   ↓
11. Set schedule: */5 * * * *
   ↓
12. Add SSH build step
   ↓
13. Configure sshpass scp command
   ↓
14. Save job
   ↓
15. Build Now (test)
   ↓
16. Check console output
   ↓
17. SSH to Storage Server
   ↓
18. Verify files exist
   ↓
19. Wait 5 minutes
   ↓
20. Verify files updated
   ↓
✅ Scheduled job working!
```

---

## 🔗 Related Commands

```bash
# On Storage Server - check logs
cd /usr/src/devops
ls -l                    # List files
ls -lt                   # Sort by time
tail access_log          # View last 10 lines
wc -l error_log         # Count lines

# Monitor file changes
watch -n 60 'ls -l /usr/src/devops'  # Refresh every minute

# Check disk usage
du -sh /usr/src/devops/

# On App Server 2 - check source
ssh steve@172.16.238.11
# Password: Am3ric@
ls -l /var/log/httpd/
```

---

## 🛠️ Troubleshooting

### Issue: Job not running automatically

**Check schedule:**
```
Manage Jenkins → job → Configure
Verify: */5 * * * *
Save if changed
```

---

### Issue: 0 files transferred but files missing

**Check command:**
```bash
# Verify exact command
sshpass -p 'Am3ric@' scp -o StrictHostKeyChecking=no steve@172.16.238.11:/var/log/httpd/*log /usr/src/devops/
```

**Test manually on Storage Server:**
```bash
ssh natasha@172.16.238.15
sshpass -p 'Am3ric@' scp -o StrictHostKeyChecking=no steve@172.16.238.11:/var/log/httpd/*log /usr/src/devops/
ls -l /usr/src/devops/
```

---

### Issue: sshpass command not found

**Install sshpass on Storage Server:**
```bash
ssh natasha@172.16.238.15
sudo yum install sshpass -y
```

---

### Issue: Permission denied

**Check destination permissions:**
```bash
ssh natasha@172.16.238.15
ls -ld /usr/src/devops/

# If needed, fix permissions
sudo chmod 755 /usr/src/devops/
sudo chown natasha:natasha /usr/src/devops/
```

---

### Issue: Source files not found

**Verify Apache logs exist:**
```bash
ssh steve@172.16.238.11
# Password: Am3ric@
ls -l /var/log/httpd/
```

**If missing, Apache may not be running**

---

## 💡 Best Practices

### 1. Test Manually First

```
✅ Good workflow:
1. SSH to Storage Server
2. Run scp command manually
3. Verify files copied
4. Then add to Jenkins

❌ Bad workflow:
1. Add to Jenkins
2. Hope it works
3. Debug failures
```

---

### 2. Use Exact Cron Syntax

```
✅ Correct:
*/5 * * * *

❌ Wrong:
H/5 * * * * (H = hash, varies timing)
0-59/5 * * * * (complex, unnecessary)
```

---

### 3. Verify Destination Exists

```
Before job runs:
mkdir -p /usr/src/devops
chown natasha:natasha /usr/src/devops

Prevents permission errors! ✅
```

---

### 4. Monitor First Few Runs

```
After creating job:
1. Build Now (test immediately)
2. Wait 5 minutes
3. Check if runs automatically
4. Verify files updating
```

---

## 🎯 Key Takeaways

1. **Scheduled jobs** run automatically ⏰
2. **Cron syntax** controls timing 🕐
3. ***/5 * * * *** = every 5 minutes ⏱️
4. **sshpass** enables non-interactive SSH 🔐
5. **scp** copies files securely 📋
6. **Wildcards** (*log) match multiple files 🎯
7. **0 files transferred** doesn't mean failure ✅
8. **Always verify** on destination server 🔍
9. **Centralized logs** easier troubleshooting 📊
10. **Automation** saves manual work! 🚀

---

**Day 73 Complete!** 🎉✨

**Remember:** Scheduled Jenkins jobs automate repetitive tasks - set it up once with cron syntax, and let it run forever without manual intervention!