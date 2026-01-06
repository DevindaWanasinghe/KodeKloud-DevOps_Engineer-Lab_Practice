# Day 78: Jenkins Conditional Pipeline 🔀

## Task Overview

Create a conditional Jenkins pipeline that deploys different Git branches (master or feature) based on a parameter. This allows developers to choose which version of code to deploy without creating separate jobs.

## Objectives

- Add Storage Server as Jenkins slave node
- Create a Pipeline job with string parameter "BRANCH"
- Deploy master branch when BRANCH = "master"
- Deploy feature branch when BRANCH = "feature"
- Use single stage named "Deploy"
- Ensure website loads without subdirectories

## What You'll Learn

- Parameterized Jenkins pipelines
- Conditional logic in pipelines (if/else)
- Git branch management
- Multi-branch deployment strategies
- File permissions in Linux
- Troubleshooting common pipeline errors

## What Are We Doing and Why?

**The Scenario**: Your developer (Sarah) works on two versions of the website:
- **master** branch = Stable, production-ready code 
- **feature** branch = New experimental features 

**The Problem**: You don't want to test unfinished features on the live website!

**The Solution**: Create ONE pipeline that asks: "Which version should I deploy?" Then automatically pulls the correct code.

**Real-World Use**:
- Development teams test features before going live
- Quick rollback to stable version if features break
- No need for multiple deployment jobs

### The Conditional Logic

```
User selects: "master" or "feature"
        ↓
Pipeline checks parameter value
        ↓
If "master" → Deploy master branch
If "feature" → Deploy feature branch
        ↓
Files copied to /var/www/html
        ↓
Website updates immediately
```

## 🔧 Prerequisites

- Jenkins UI access (admin/Adm!n321)
- Gitea UI access (sarah/Sarah_pass123)
- SSH access to Storage Server (natasha/Bl@kW)
- Repository `web_app` has both master and feature branches

## Infrastructure Overview

| Server | IP | User | Password | Purpose |
|--------|----|----|----------|---------|
| Storage Server (ststor01) | 172.16.238.15 | natasha | Bl@kW | Central deployment |
| App Servers | 172.16.238.10-12 | various | various | Web servers (port 8080) |
| Load Balancer (stlb01) | 172.16.238.14 | loki | Mischi3f | Traffic distribution |
| Jenkins | 172.16.238.19 | jenkins | j@rv!s | CI/CD server |
| Gitea | 172.16.238.19:3000 | sarah | Sarah_pass123 | Git repository |

## Common Errors You'll Face (All Fixed Here!)

### Error 1: Java Not Found ❌
**Fix**: Install Java 17 on Storage Server (Step 1)

### Error 2: Permission Denied - remoting.jar ❌
**Fix**: Give natasha ownership of `/var/www/html` (Step 1)

### Error 3: No such file or directory - web_app ❌
**Fix**: Ensure repository is cloned (covered in Step 7)

### Error 4: AccessDeniedException - @tmp ❌
**Fix**: Give permissions to `/var/www` parent directory (Step 1)

### Error 5: Permission denied - index.html ❌
**Fix**: Recursive ownership with `-R` flag (Step 1)

## 📝 CRITICAL Step 1: Prepare Storage Server FIRST! 

**This MUST be done before anything else!**

**SSH to Storage Server**:
```bash
# From Jump Host
ssh natasha@172.16.238.15
# Password: Bl@kW
```

**1. Install Java 17** (Jenkins requirement):
```bash
sudo yum install -y java-17-openjdk-devel
```

**2. Install Git** (for branch operations):
```bash
sudo yum install -y git
```

**3. Verify installations**:
```bash
java -version
# Should show: openjdk version "17.x.x"

git --version
# Should show: git version 2.x.x
```

**4. Fix ALL permissions** (CRITICAL - prevents all permission errors):
```bash
# Give natasha ownership of parent directory
# This prevents "@tmp" folder errors
sudo chown natasha:natasha /var/www

# Give natasha ownership of web directory
# This prevents "remoting.jar" errors
sudo chown -R natasha:natasha /var/www/html

# Set proper permissions
sudo chmod 775 /var/www
sudo chmod 755 /var/www/html
```

**5. Verify permissions**:
```bash
ls -ld /var/www
# Should show: drwxrwxr-x ... natasha natasha ... /var/www

ls -ld /var/www/html
# Should show: drwxr-xr-x ... natasha natasha ... /var/www/html
```

**6. Check if repository exists**:
```bash
ls -la /var/www/html/
# Should see "web_app" directory

# If web_app doesn't exist, clone it:
cd /var/www/html
git clone http://git.stratos.xfusioncorp.com/sarah/web_app.git
```

**7. Verify branches exist**:
```bash
cd /var/www/html/web_app
git branch -a
# Should show: master and feature branches
```

**8. Exit Storage Server**:
```bash
exit
```

## Step 2: Install Required Jenkins Plugins 

**Required plugins**:
1. **Pipeline** - For pipeline job type
2. **Git Plugin** - For Git operations
3. **SSH Build Agents** - For slave node connection

**Installation steps**:
1. Login to Jenkins (admin/Adm!n321)
2. Click **Manage Jenkins** → **Plugins**
3. Click **Available plugins** tab
4. Search and install each plugin:
   - Search: `Pipeline` → Check box
   - Search: `Git` → Check box  
   - Search: `SSH Build Agents` → Check box
5. Click **Install without restart**
6. Check: "Restart Jenkins when installation is complete and no jobs are running"
7. Wait 30-60 seconds
8. Refresh browser (F5)
9. Login again

## Step 3: Create Credentials for Storage Server 

**Add natasha credentials**:
1. Click **Manage Jenkins** → **Credentials**
2. Click **(global)** domain
3. Click **Add Credentials**

**Fill the form exactly**:
- **Kind**: `Username with password`
- **Scope**: `Global (Jenkins, nodes, items, all child items, etc)`
- **Username**: `natasha`
- **Password**: `Bl@kW`
- **ID**: `storage-server-creds` ⚠️ Type exactly!
- **Description**: `Credentials for Storage Server ststor01`
- Click **Create**

## Step 4: Add Storage Server as Slave Node 

**Create the node**:
1. Go to **Manage Jenkins** → **Nodes**
2. Click **New Node**
3. **Node name**: `Storage Server`
4. Select **Permanent Agent**
5. Click **Create**

**Configure the node**:

**Basic Settings**:
- **Name**: `Storage Server`
- **Description**: `Storage Server for web app deployment`
- **Number of executors**: `1`
- **Remote root directory**: `/var/www/html`
- **Labels**: `ststor01` ⚠️ CRITICAL - pipeline uses this!
- **Usage**: `Use this node as much as possible`

**Launch Method**:
- **Launch method**: `Launch agents via SSH`
- **Host**: `172.16.238.15`
- **Credentials**: Select `natasha (storage-server-creds)`
- **Host Key Verification Strategy**: `Non verifying Verification Strategy`

**Save**:
- Click **Save**

## Step 5: Verify Node Connection 

**Check connection**:
1. Go to **Manage Jenkins** → **Nodes**
2. Click **Storage Server**
3. Click **Log**

**Expected successful log**:
```
[SSH] Authentication successful.
[SSH] Copying latest remoting.jar...
[SSH] Starting agent process...
Agent successfully connected and online
```

**If errors occur**:
- `java: command not found` → Back to Step 1, install Java
- `Permission denied` copying jar → Back to Step 1, fix permissions
- `AccessDeniedException` → Back to Step 1, fix parent directory

**Verify in Build Executor Status**:
- Left sidebar should show: `Storage Server 0/1`

## Step 6: Create the Conditional Pipeline Job 

**Create new job**:
1. Jenkins Dashboard → **New Item**
2. **Enter name**: `devops-webapp-job`
3. Select **Pipeline** ⚠️ NOT Multibranch!
4. Click **OK**

## Step 7: Add String Parameter 📝

**Enable parameters**:
1. In job configuration, check: ✅ **This project is parameterized**
2. Click **Add Parameter** → **String Parameter**

**Configure parameter**:
- **Name**: `BRANCH` (EXACTLY as shown - case sensitive!)
- **Default Value**: `master`
- **Description**: `Enter 'master' or 'feature' to deploy that branch`

## Step 8: Configure Pipeline Script 

**Scroll to Pipeline section**:
1. **Definition**: `Pipeline script` (not from SCM)
2. In the **Script** box, paste:

```groovy
pipeline {
    agent {
        label 'ststor01'
    }
    
    parameters {
        string(name: 'BRANCH', defaultValue: 'master', description: 'Branch to deploy (master or feature)')
    }
    
    stages {
        stage('Deploy') {
            steps {
                script {
                    // Conditional deployment based on BRANCH parameter
                    if (params.BRANCH == 'master') {
                        echo "🚀 Deploying Master Branch..."
                        sh '''
                            cd /var/www/html/web_app
                            git fetch origin
                            git checkout master
                            git pull origin master
                        '''
                        // Force copy to overwrite existing files
                        sh 'cp -rf /var/www/html/web_app/* /var/www/html/'
                    } 
                    else if (params.BRANCH == 'feature') {
                        echo "🧪 Deploying Feature Branch..."
                        sh '''
                            cd /var/www/html/web_app
                            git fetch origin
                            git checkout feature
                            git pull origin feature
                        '''
                        // Force copy to overwrite existing files
                        sh 'cp -rf /var/www/html/web_app/* /var/www/html/'
                    }
                    else {
                        error("Invalid BRANCH parameter. Use 'master' or 'feature'")
                    }
                }
            }
        }
    }
}
```

**What this script does**:

```groovy
agent { label 'ststor01' }     // Run on Storage Server
↓
parameters { string... }        // Define BRANCH parameter
↓
stage('Deploy')                 // Single stage (case-sensitive!)
↓
if (params.BRANCH == 'master') // Check parameter value
↓
git checkout master            // Switch to master branch
git pull origin master         // Get latest changes
↓
cp -rf .../web_app/* /var/www/html/  // Copy files (force overwrite)
```

**Key elements**:
- `params.BRANCH` - Accesses the parameter value
- `if/else if` - Conditional logic
- `git fetch origin` - Updates remote branch information
- `git checkout [branch]` - Switches to specified branch
- `git pull origin [branch]` - Gets latest changes
- `cp -rf` - Force copy, recursive, overwrite existing files

3. Click **Save**

## Step 9: Test the Pipeline 🧪

### Test 1: Deploy Master Branch

**Run the job**:
1. Click **Build with Parameters**
2. **BRANCH** field shows: `master` (default)
3. Click **Build**

**Monitor execution**:
1. Click build number (e.g., #1)
2. Click **Console Output**

**Expected output**:
```
Started by user admin
Running on Storage Server in /var/www/html/workspace/devops-webapp-job
[Deploy] 🚀 Deploying Master Branch...
+ cd /var/www/html/web_app
+ git checkout master
Already on 'master'
+ git pull origin master
From http://git.stratos.xfusioncorp.com/sarah/web_app
 * branch master -> FETCH_HEAD
Already up to date.
+ cp -rf /var/www/html/web_app/* /var/www/html/
Finished: SUCCESS
```

### Test 2: Deploy Feature Branch

**Run with different parameter**:
1. Click **Build with Parameters**
2. Change **BRANCH** to: `feature`
3. Click **Build**

**Expected output**:
```
[Deploy] 🧪 Deploying Feature Branch...
+ git checkout feature
Switched to branch 'feature'
+ git pull origin feature
...
Finished: SUCCESS
```

## Step 10: Verify Website 🌐

**Method 1: App Button** (Easiest):
1. Click **App** button in top bar
2. Website should load
3. Try both branches to see different content

**Method 2: Command Line**:
```bash
# From Jump Host
curl http://stlb01:8080

# Or specific app servers
curl http://stapp01:8080
curl http://stapp02:8080
curl http://stapp03:8080
```

**Success indicators**:
- ✅ Website loads without errors
- ✅ No `/web_app` in URL
- ✅ Content changes when switching branches
- ✅ Main index page shows directly

## 🔍 Understanding Conditional Logic

### The if/else Structure

```groovy
if (params.BRANCH == 'master') {
    // Code for master branch
    echo "Deploying Master..."
    sh "git checkout master"
} 
else if (params.BRANCH == 'feature') {
    // Code for feature branch
    echo "Deploying Feature..."
    sh "git checkout feature"
}
else {
    // Invalid input handling
    error("Invalid branch")
}
```

### Parameter Usage

```groovy
parameters {
    string(
        name: 'BRANCH',           // Parameter name
        defaultValue: 'master',   // Default if not specified
        description: '...'        // Help text for users
    )
}

// Access the parameter value:
params.BRANCH                     // Returns user input
```

### Git Operations Explained

```bash
git fetch origin        # Update info about remote branches
git checkout master     # Switch to master branch
git pull origin master  # Download latest changes from remote
```

## ⚠️ Complete Troubleshooting Guide

### Problem 1: Node Won't Connect ❌

**Symptoms**:
- Red X on node
- "java: command not found"
- "Permission denied"

**Diagnosis**:
```bash
ssh natasha@172.16.238.15
java -version
ls -ld /var/www/html
```

**Fixes**:
```bash
# Install Java if missing
sudo yum install -y java-17-openjdk-devel

# Fix permissions
sudo chown -R natasha:natasha /var/www/html
```

### Problem 2: web_app Not Found ❌

**Error**: `cd: /var/www/html/web_app: No such file or directory`

**Fix**:
```bash
ssh natasha@172.16.238.15
cd /var/www/html
ls -la  # Check if web_app exists

# If not, clone it:
git clone http://git.stratos.xfusioncorp.com/sarah/web_app.git
```

### Problem 3: Permission Denied Copying Files ❌

**Error**: `cp: cannot create regular file '/var/www/html/index.html': Permission denied`

**Fix**:
```bash
ssh natasha@172.16.238.15
sudo chown -R natasha:natasha /var/www/html
# The -R is CRITICAL - recursive to all files
```

### Problem 4: @tmp Permission Error ❌

**Error**: `java.nio.file.AccessDeniedException: /var/www/html@tmp`

**Fix**:
```bash
# Give permission to parent directory
sudo chown natasha:natasha /var/www
sudo chmod 775 /var/www
```

### Problem 5: Branch Doesn't Exist ❌

**Error**: `error: pathspec 'feature' did not match any file(s)`

**Fix**:
```bash
cd /var/www/html/web_app
git branch -a  # List all branches

# If feature branch is remote only:
git checkout -b feature origin/feature
```

### Problem 6: Build Stays in Queue ❌

**Symptom**: Build doesn't start, stays pending

**Cause**: Node offline or no executors available

**Fix**:
1. Check **Manage Jenkins** → **Nodes**
2. Ensure Storage Server shows `0/1` (not offline)
3. Click node → **Log** for errors

## 🎓 Key Concepts Learned

1. **Parameterized Builds** - User input controls pipeline behavior
2. **Conditional Logic** - if/else in Groovy scripts
3. **Git Branch Management** - Switching between branches
4. **String Parameters** - Text input from users
5. **Force Copy (`cp -rf`)** - Overwriting existing files
6. **Pipeline Stages** - Organizing deployment steps
7. **Linux Permissions** - Recursive ownership with `-R`

## 💡 Best Practices

### Pipeline Design ✅
- ✅ Use descriptive echo messages
- ✅ Validate parameter values
- ✅ Use `git fetch` before checkout
- ✅ Force copy with `-rf` to avoid errors
- ✅ Handle invalid input gracefully

### Git Operations 🔄
- ✅ Always `fetch` before `checkout`
- ✅ Use `git pull` to get latest changes
- ✅ Check branch exists before switching
- ✅ Clean working directory before switching

### Permission Management 🔒
- ✅ Use `-R` for recursive operations
- ✅ Set permissions BEFORE launching node
- ✅ Give ownership to SSH user (natasha)
- ✅ Test permissions with `ls -la`

## 📊 Complete Pipeline Flow

```
User clicks "Build with Parameters"
        ↓
Selects BRANCH: "master" or "feature"
        ↓
Job queued on Jenkins Master
        ↓
Sent to Storage Server (label: ststor01)
        ↓
Stage "Deploy" starts
        ↓
Check parameter value
        ↓
   ┌─────────────────────┐
   │  If BRANCH='master' │
   └─────────────────────┘
           ↓
   cd /var/www/html/web_app
   git checkout master
   git pull origin master
           ↓
   ┌──────────────────────┐
   │ If BRANCH='feature'  │
   └──────────────────────┘
           ↓
   cd /var/www/html/web_app
   git checkout feature
   git pull origin feature
           ↓
   Copy files to /var/www/html
   (cp -rf web_app/* /var/www/html/)
           ↓
   Files available on all App Servers
   (via shared mount)
           ↓
   Load Balancer serves updated site
           ↓
   SUCCESS ✅
```

## ✅ Validation Checklist

- [ ] Java 17 installed on Storage Server
- [ ] Git installed on Storage Server
- [ ] `/var/www` owned by natasha
- [ ] `/var/www/html` owned by natasha (recursive)
- [ ] web_app repository cloned in `/var/www/html`
- [ ] Both master and feature branches exist
- [ ] Pipeline plugin installed
- [ ] Git plugin installed
- [ ] SSH Build Agents plugin installed
- [ ] Credentials created (ID: storage-server-creds)
- [ ] Node "Storage Server" online
- [ ] Label set to `ststor01`
- [ ] Pipeline job created (NOT Multibranch)
- [ ] Job name: `devops-webapp-job`
- [ ] Parameter named `BRANCH` added
- [ ] Stage named `Deploy` (case-sensitive)
- [ ] Conditional logic (if/else) implemented
- [ ] Master branch deploys successfully
- [ ] Feature branch deploys successfully
- [ ] Website accessible via App button
- [ ] No `/web_app` in URL

## 🎉 Success Criteria

- Pipeline job `devops-webapp-job` created
- String parameter `BRANCH` configured
- Conditional logic based on parameter value
- Single stage named "Deploy"
- Master branch deploys when BRANCH="master"
- Feature branch deploys when BRANCH="feature"
- Website loads without subdirectory
- Build shows SUCCESS status for both branches

## 📌 Important Notes

- **Stage name "Deploy"** is case-sensitive
- **NOT Multibranch Pipeline** - use regular Pipeline
- **Parameter name "BRANCH"** - exact spelling matters
- **Force copy with -rf** - prevents permission errors
- **Recursive chown with -R** - applies to all files
- **Both branches must exist** in repository
- **Test both branches** - deploy each one
- **Check website** - verify content changes

## 🔗 Additional Resources

- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Conditional Build Steps](https://www.jenkins.io/doc/book/pipeline/syntax/#when)
- [Parameters in Pipelines](https://www.jenkins.io/doc/book/pipeline/syntax/#parameters)

---

**Day 78 Complete! You've mastered conditional pipelines with Git branch deployment! 🎊**