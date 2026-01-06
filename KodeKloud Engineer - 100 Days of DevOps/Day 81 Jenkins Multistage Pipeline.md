# Day 81: Jenkins Multistage Pipeline 🏗️

## Task Overview
Create a Jenkins pipeline with Deploy and Test stages to automatically deploy a website from Gitea to app servers.

**Requirements:**
- Update index.html in Gitea (sarah/web repo)
- Create pipeline job: `deploy-job`
- Stage 1 (Deploy): Copy files to /var/www/html on Storage Server
- Stage 2 (Test): Verify website accessible via LBR
- Website must show: "Welcome to xFusionCorp Industries"
- Access via: http://stlb01:8091

---

## What Are We Doing and Why?

### What is a Pipeline? 

**Pipeline = Automated assembly line**

```
Think of car manufacturing 

Without Pipeline:
Step 1: Build engine (manual) 
Step 2: Add wheels (manual) 
Step 3: Paint car (manual) 
Step 4: Quality test (manual) 
= Slow, error-prone 

With Pipeline:
Automated conveyor belt:
Engine → Wheels → Paint → Test → Done
All automatic! No human needed! 
= Fast, reliable 
```

---

### Why Multistage? 🎯

```
Single Stage:
[Do Everything] ← If fails, no idea where

Multistage:
[Deploy] → [Test] → [Package] → [Release]
   ↓         ↓         ↓           ↓
  Pass     Pass      Pass        Pass

If [Test] fails → Know exactly which stage
Easy to fix! 🔧
```

---

### Real-World Analogy 

```
Restaurant Kitchen 👨

Without Pipeline:
One person does everything:
- Takes order 
- Cooks food 
- Serves customer 
- Cleans dishes 
Chaos! Slow! 

With Pipeline:
Station 1: Take orders 
Station 2: Cook food 
Station 3: Serve 
Station 4: Clean
Efficient! Fast! 
```

---

## Architecture

```
Gitea (Source Code)
    └── sarah/web repository
        └── index.html
            ↓ Pipeline triggers
Jenkins Pipeline
    ├── Stage 1: Deploy
    │   ├── git clone from Gitea
    │   └── scp to Storage Server
    └── Stage 2: Test
        └── curl test via Load Balancer
            ↓
Storage Server (172.16.238.15)
    └── /var/www/html/ (shared mount)
        ↓ (shared to all app servers)
App Servers (1, 2, 3)
    └── Apache on port 8080
        ↓
Load Balancer (stlb01:8091)
    └── User access point
```

---

##  Server Information

| Server | IP Address | Hostname | Username | Password | Port | Purpose |
|--------|-----------|----------|----------|----------|------|---------|
| Gitea | - | - | sarah | Sarah_pass123 | - | Source code |
| Jenkins | 172.16.238.19 | jenkins | admin | Adm!n321 | 8080 | CI/CD Server |
| Storage | 172.16.238.15 | ststor01 | natasha | Bl@kW | - | File storage |
| Load Balancer | 172.16.238.14 | stlb01 | loki | Mischi3f | 8091 | Traffic distribution |
| App Server 1 | 172.16.238.10 | stapp01 | tony | Ir0nM@n | 8080 | Web server |
| App Server 2 | 172.16.238.11 | stapp02 | steve | Am3ric@ | 8080 | Web server |
| App Server 3 | 172.16.238.12 | stapp03 | banner | BigGr33n | 8080 | Web server |

---

## 📝 Implementation Steps

### Phase 1: Update Code in Gitea 

#### Step 1: SSH to Storage Server 

**From jump_host:**

```bash
ssh natasha@ststor01
# Password: Bl@kW
```

**Expected prompt:**
```
[natasha@ststor01 ~]$
```

---

#### Step 2: Navigate to Repository 

```bash
cd /var/www/html/web
```

**Verify location:**
```bash
pwd
# Output: /var/www/html/web
```

---

#### Step 3: Check Current Content 

```bash
cat index.html
```

**See what's currently there**

---

#### Step 4: Update index.html 

```bash
echo "Welcome to xFusionCorp Industries" > index.html
```

**Verify change:**
```bash
cat index.html
# Output: Welcome to xFusionCorp Industries
```

---

#### Step 5: Configure Git Identity 

**If first time using git:**

```bash
git config --global user.email "sarah@xfusioncorp.com"
git config --global user.name "sarah"
```

---

#### Step 6: Commit Changes 

```bash
git add index.html
git commit -m "Updated welcome message"
```

**Expected:**
```
[master xxx] Updated welcome message
 1 file changed, 1 insertion(+), 1 deletion(-)
```

---

#### Step 7: Push to Gitea 

```bash
git push origin master
```

**Credentials when prompted:**
- Username: `sarah`
- Password: `Sarah_pass123`

**Expected:**
```
To http://git.stratos.xfusioncorp.com/sarah/web.git
   xxx..xxx  master -> master
```

---

#### Step 8: Exit Storage Server 

```bash
exit
```

**Back to jump_host**

---

### Phase 2: Prepare Jenkins 

#### Step 9: Install sshpass on Jenkins Server 

**Why needed:**
```
sshpass = Non-interactive SSH password tool
Jenkins needs it to automatically copy files
Without it: "Password:" prompt blocks pipeline
```

**SSH to Jenkins server:**

```bash
ssh jenkins@jenkins
# Password: j@rv!s
```

**Install sshpass:**

```bash
sudo yum install -y sshpass
```

**Verify installed:**

```bash
sshpass -V
# Should show version
```

**Exit Jenkins server:**

```bash
exit
```

---

### Phase 3: Create Jenkins Pipeline 

#### Step 10: Login to Jenkins 

**Access Jenkins UI**

**Credentials:**
- Username: `admin`
- Password: `Adm!n321`

**Click:** `Sign in`

---

#### Step 11: Create New Pipeline Job 

**Click:** `New Item` (left sidebar)

**Configure:**
- Name: `deploy-job`
- Type: **Pipeline** (NOT Multibranch Pipeline!)
- Click: `OK`

**⚠️ Important:**
```
Select: Pipeline ✅
NOT: Multibranch Pipeline ❌

Task specifically says:
"must not be a Multibranch pipeline job"
```

---

#### Step 12: Configure Pipeline Script 📝

**Scroll down to:** `Pipeline` section

**Definition:** Keep as `Pipeline script`

**In script box, paste:**

```groovy
pipeline {
    agent any

    stages {
        stage('Deploy') {
            steps {
                // Get code from Gitea
                git branch: 'master', url: 'http://git.stratos.xfusioncorp.com/sarah/web.git'
                
                // Copy to Storage Server using sshpass
                sh "sshpass -p 'Bl@kW' scp -o StrictHostKeyChecking=no index.html natasha@ststor01:/var/www/html/"
            }
        }
        stage('Test') {
            steps {
                // Test website via Load Balancer
                sh 'curl -f http://stlb01:8091'
            }
        }
    }
}
```

---

## 🔍 Understanding the Pipeline

### Pipeline Structure

```groovy
pipeline {
    agent any
    stages {
        stage('Deploy') { }
        stage('Test') { }
    }
}
```

**Components:**
- `pipeline` - Top-level wrapper
- `agent any` - Run on any available Jenkins agent
- `stages` - Container for all stages
- `stage('Name')` - Individual stage

---

### Stage 1: Deploy 🚚

```groovy
stage('Deploy') {
    steps {
        git branch: 'master', url: 'http://git.stratos.xfusioncorp.com/sarah/web.git'
        
        sh "sshpass -p 'Bl@kW' scp -o StrictHostKeyChecking=no index.html natasha@ststor01:/var/www/html/"
    }
}
```

---

#### Git Command

```groovy
git branch: 'master', url: 'http://git.stratos.xfusioncorp.com/sarah/web.git'
```

**What it does:**
```
1. Connects to Gitea
2. Clones sarah/web repository
3. Checks out master branch
4. Downloads files to Jenkins workspace

Result: Files available on Jenkins server ✅
```

---

#### SCP Command

```groovy
sh "sshpass -p 'Bl@kW' scp -o StrictHostKeyChecking=no index.html natasha@ststor01:/var/www/html/"
```

**Breaking it down:**

```
sshpass -p 'Bl@kW'
    ↓
Provides password automatically
No interactive prompt needed

scp
    ↓
Secure Copy Protocol
Copies files over SSH

-o StrictHostKeyChecking=no
    ↓
Skip "Are you sure?" prompt
Auto-accept host key

index.html
    ↓
File to copy (in workspace)

natasha@ststor01:/var/www/html/
    ↓
Destination: Storage Server
User: natasha
Path: /var/www/html/
```

---

### Stage 2: Test ✅

```groovy
stage('Test') {
    steps {
        sh 'curl -f http://stlb01:8091'
    }
}
```

---

#### Curl Command

```groovy
sh 'curl -f http://stlb01:8091'
```

**What it does:**

```
curl = Transfer tool
-f = Fail fast
http://stlb01:8091 = Load Balancer URL

If website responds: SUCCESS ✅
If website error (404, 500): FAILURE ❌

Automatic quality check!
```

---

### Why This Sequence?

```
Stage 1 (Deploy):
- Gets latest code ✅
- Copies to storage ✅
- Makes available to all servers ✅

If Deploy fails → Don't test
(Nothing to test!)

Stage 2 (Test):
- Only runs if Deploy succeeds
- Verifies website accessible ✅
- Confirms deployment worked ✅

If Test fails → Know deployment succeeded
                but app has issues
```

---

### Step 13: Save Pipeline 💾

**Scroll to bottom**

**Click:** `Save`

**Expected:** Returns to job page

---

### Step 14: Build Pipeline 🎬

**Click:** `Build Now` (left sidebar)

**Build starts immediately**

**Watch:** Build History (bottom left)

---

### Step 15: Monitor Build Progress 👀

**In Build History:**

**You'll see:** #1 (or next number)

**Status indicators:**
```
⏳ Blue ball blinking = Running
✅ Blue/Green ball = Success
❌ Red ball = Failed
```

---

### Step 16: View Stage View 📊

**Look for:** Stage View (center of page)

**Shows:**
```
┌─────────┬──────┐
│ Deploy  │ Test │
├─────────┼──────┤
│ ✅ 5s  │ ✅ 2s│
└─────────┴──────┘
```

**Both should be green!** ✅✅

---

### Step 17: Check Console Output 📋

**Click:** Build number (#1)

**Click:** `Console Output`

**Expected output:**
```
Started by user admin
[Pipeline] Start of Pipeline
[Pipeline] node
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Deploy)
[Pipeline] git
Cloning repository http://git.stratos.xfusioncorp.com/sarah/web.git
Checking out Revision xxx (refs/remotes/origin/master)
Commit message: "Updated welcome message"
[Pipeline] sh
+ sshpass -p Bl@kW scp -o StrictHostKeyChecking=no index.html natasha@ststor01:/var/www/html/
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Test)
[Pipeline] sh
+ curl -f http://stlb01:8091
Welcome to xFusionCorp Industries
[Pipeline] }
[Pipeline] // stage
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: SUCCESS
```

**Verify:**
- ✅ Git clone successful
- ✅ Commit message matches
- ✅ sshpass scp executed
- ✅ curl returns "Welcome to xFusionCorp Industries"
- ✅ Finished: SUCCESS

---

## ✅ Final Verification

### Test 1: Access via App Button 🌐

**Click:** `App` button (top bar)

**Or open:** http://stlb01:8091

**Expected page content:**
```
Welcome to xFusionCorp Industries
```

**⚠️ Important:**
```
URL should be: http://stlb01:8091
NOT: http://stlb01:8091/web
Must show content at root URL! ✅
```

---

### Test 2: Verify on Storage Server 🔍

**SSH to Storage Server:**

```bash
ssh natasha@ststor01
cd /var/www/html
cat index.html
```

**Should show:**
```
Welcome to xFusionCorp Industries
```

---

### Test 3: Run Pipeline Again 🔄

**Back in Jenkins:**

**Click:** `Build Now` again

**Verify:**
- Deploy stage: Green ✅
- Test stage: Green ✅
- Console shows SUCCESS

**Shows pipeline is reusable!**

---

## 📊 Complete Workflow

```
1. SSH to Storage Server (natasha)
   ↓
2. Navigate to /var/www/html/web
   ↓
3. Update index.html content
   ↓
4. Configure git identity
   ↓
5. Commit changes
   ↓
6. Push to Gitea (sarah credentials)
   ↓
7. Exit Storage Server
   ↓
8. SSH to Jenkins server
   ↓
9. Install sshpass
   ↓
10. Exit Jenkins server
   ↓
11. Login to Jenkins UI (admin)
   ↓
12. Create New Item: deploy-job
   ↓
13. Select Pipeline type
   ↓
14. Paste pipeline script
   ↓
15. Save job
   ↓
16. Build Now
   ↓
17. Monitor Stage View
   ↓
18. Check Console Output
   ↓
19. Verify via App button
   ↓
✅ Website deployed and tested!
```

---

## 🔗 Related Commands

```bash
# On Storage Server
cd /var/www/html/web
git status                    # Check changes
git log --oneline            # View commits
git push origin master       # Push changes

# On Jenkins server
which sshpass                # Verify sshpass installed
sshpass -V                   # Check version

# Test manually
curl http://stlb01:8091      # Test Load Balancer
curl http://stapp01:8080     # Test App Server 1
curl http://stapp02:8080     # Test App Server 2
curl http://stapp03:8080     # Test App Server 3

# On any server
ssh natasha@ststor01 "ls -l /var/www/html/"  # Check files
```

---

## 🛠️ Troubleshooting

### Issue: Git clone fails

**Error:** "fatal: repository not found"

**Check:**
1. URL correct: `http://git.stratos.xfusioncorp.com/sarah/web.git`
2. Repository exists in Gitea
3. Pushed changes from Storage Server

---

### Issue: sshpass not found

**Error:** "sshpass: command not found"

**Fix:**
```bash
ssh jenkins@jenkins
sudo yum install -y sshpass
exit
```

---

### Issue: Permission denied (scp)

**Error:** "Permission denied"

**Fix permissions on Storage Server:**
```bash
ssh natasha@ststor01
sudo chmod 755 /var/www/html
ls -ld /var/www/html  # Verify
```

---

### Issue: Curl fails (Test stage)

**Error:** "curl: (22) The requested URL returned error: 404"

**Check:**
1. File copied to /var/www/html (not /var/www/html/web)
2. Apache running on app servers
3. Load Balancer configured correctly

**Test directly:**
```bash
curl -v http://stlb01:8091
```

---

### Issue: Stage View not showing

**Refresh page:** Press F5

**Or click:** "Full Stage View" (left sidebar)

**Or:** Pipeline Stage View plugin may need installing

---

## 💡 Best Practices

### 1. Use Descriptive Stage Names

```groovy
// ✅ Good - clear purpose
stage('Deploy') { }
stage('Test') { }

// ❌ Bad - unclear
stage('Step1') { }
stage('DoStuff') { }
```

---

### 2. Fail Fast in Test Stage

```groovy
// ✅ Good - use -f flag
sh 'curl -f http://stlb01:8091'

// ❌ Bad - no fail flag
sh 'curl http://stlb01:8091'
# Doesn't fail on HTTP errors!
```

---

### 3. Stage Order Matters

```
✅ Correct order:
1. Deploy (make changes)
2. Test (verify changes)

❌ Wrong order:
1. Test (test old version!)
2. Deploy (change after test)
```

---

### 4. Use Exact Stage Names

```
Task requires:
- Deploy ✅ (capital D)
- Test ✅ (capital T)

Don't use:
- deploy ❌ (lowercase)
- Testing ❌ (wrong name)

Case sensitive!
```

---

## 🎯 Key Takeaways

1. **Pipeline** = Automated workflow 🏗️
2. **Stages** = Organized steps 📋
3. **Deploy stage** = Move code to servers 🚚
4. **Test stage** = Verify it works ✅
5. **git command** = Clone from Gitea 📥
6. **sshpass + scp** = Copy to remote server 📦
7. **curl -f** = Test with auto-fail 🧪
8. **Stages run in order** = Sequential 🔢
9. **Green boxes** = Success! ✅
10. **Multistage** = Better debugging 🔍

---

**Day 81 Complete!** 🎉✨

**Remember:** Jenkins pipelines automate your deployment workflow - write it once, run it forever! The multistage approach makes it easy to see exactly where issues occur if something fails.