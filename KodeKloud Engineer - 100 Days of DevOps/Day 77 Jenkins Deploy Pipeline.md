# Day 77: Jenkins Deploy Pipeline 

## Task Overview

Create a Jenkins pipeline job that automatically deploys a static website from a Gitea repository to all app servers. The deployment uses the Storage Server as an intermediary, which is mounted to all app servers' document roots.

## Objectives

- Add Storage Server as a Jenkins slave node
- Create a Pipeline job (NOT Multibranch)
- Deploy code from Gitea repository to `/var/www/html`
- Ensure website is accessible via Load Balancer
- Use single stage named "Deploy"

## What You'll Learn

- Jenkins Pipeline creation
- Agent configuration with labels
- Git integration with Jenkins
- Automated deployment workflows
- Troubleshooting Java version issues
- File permission management
- Load balancer verification

## What Are We Doing and Why?

**The Goal**: Automatically deploy a website from version control (Gitea) to production servers.

**The Architecture**:
```
Developer (Sarah) → Gitea Repository → Jenkins Pipeline → Storage Server → App Servers → Load Balancer
```

**Why This Approach?**
- **Automation** - No manual file copying
- **Central Deployment** - Storage Server is mounted to all app servers
- **Version Control** - All changes tracked in Git
- **Fast Updates** - One deployment updates all servers

**The Storage Server Strategy**: Instead of deploying to 3 separate app servers, we deploy to Storage Server once. Because `/var/www/html` on Storage Server is mounted to all app servers, one deployment reaches everywhere!

## Prerequisites

- Jenkins UI access (admin/Adm!n321)
- Gitea UI access (sarah/Sarah_pass123)
- SSH access to Storage Server (natasha/Bl@kW)
- Repository `web_app` already cloned on Storage Server

## Infrastructure Overview

| Server | IP | User | Password | Purpose |
|--------|----|----|----------|---------|
| Storage Server (ststor01) | 172.16.238.15 | natasha | Bl@kW | Central deployment point |
| App Server 1 (stapp01) | 172.16.238.10 | tony | Ir0nM@n | Web server (port 8080) |
| App Server 2 (stapp02) | 172.16.238.11 | steve | Am3ric@ | Web server (port 8080) |
| App Server 3 (stapp03) | 172.16.238.12 | banner | BigGr33n | Web server (port 8080) |
| Load Balancer (stlb01) | 172.16.238.14 | loki | Mischi3f | Traffic distribution |
| Jenkins | 172.16.238.19 | jenkins | j@rv!s | CI/CD server |
| Gitea | 172.16.238.19:3000 | sarah | Sarah_pass123 | Git repository |

## Common Errors You'll Encounter (And How to Fix Them)

### Error 1: Java Not Found ❌
**Error**: `bash: line 1: java: command not found`
**Cause**: Jenkins agent requires Java, but Storage Server doesn't have it
**Fix**: Install Java (covered in Step 1)

### Error 2: Java Version Mismatch ❌
**Error**: `class file version 61.0 ... only recognizes class file versions up to 55.0`
**Cause**: Jenkins Master runs Java 17, Storage Server has Java 11
**Fix**: Upgrade to Java 17 (covered in Step 1)

### Error 3: Permission Denied ❌
**Error**: `Permission denied (SSH_FX_PERMISSION_DENIED)`
**Cause**: natasha user can't write to `/var/www/html`
**Fix**: Change ownership (covered in Step 1)

### Error 4: Can't Find Pipeline Option ❌
**Cause**: Pipeline plugin not installed
**Fix**: Install plugin (covered in Step 2)

## 📝 Step-by-Step Implementation

### CRITICAL: Step 1 - Prepare Storage Server First! 

**This MUST be done BEFORE adding the node in Jenkins!**

**SSH to Storage Server**:
```bash
# From Jump Host
ssh natasha@172.16.238.15
# Password: Bl@kW
```

**1. Install Java 17** (Required for Jenkins agent):
```bash
sudo yum install -y java-17-openjdk-devel
```

**2. Verify Java installation**:
```bash
java -version
# Should show: openjdk version "17.x.x"
```

**If you have multiple Java versions**:
```bash
# Set Java 17 as default
sudo alternatives --config java
# Select the number for java-17
```

**3. Fix permissions** (CRITICAL):
```bash
# Give natasha ownership of web directory
sudo chown -R natasha:natasha /var/www/html

# Verify permissions
ls -ld /var/www/html
# Should show: drwxr-xr-x ... natasha natasha ... /var/www/html
```

**4. Install Git** (if not already installed):
```bash
sudo yum install -y git
```

**5. Exit Storage Server**:
```bash
exit
```

### Step 2: Install Required Plugins 🔌

**Install SSH Build Agents plugin**:
1. Login to Jenkins (admin/Adm!n321)
2. Click **Manage Jenkins** → **Plugins**
3. Click **Available plugins** tab
4. Search: `SSH Build Agents`
5. Check the box and click **Install without restart**

**Install Pipeline plugin** (if not already installed):
1. In the same plugins page, search: `Pipeline`
2. Check **Pipeline** plugin
3. Click **Install without restart**

**Install Git plugin** (if not already installed):
1. Search: `Git`
2. Check **Git Plugin**
3. Click **Install without restart**

**Restart Jenkins**:
4. Check "Restart Jenkins when installation is complete and no jobs are running"
5. Wait 30-60 seconds
6. Refresh browser (F5)
7. Login again

### Step 3: Create Credentials for Storage Server 🔑

**Add natasha credentials**:
1. Click **Manage Jenkins** → **Credentials**
2. Click **(global)** domain link
3. Click **Add Credentials** (left sidebar)

**Fill the form**:
- **Kind**: `Username with password`
- **Scope**: `Global (Jenkins, nodes, items, all child items, etc)`
- **Username**: `natasha`
- **Password**: `Bl@kW`
- **ID**: `ststor01-pass` (IMPORTANT: Type this exactly!)
- **Description**: `Storage Server credentials`
- Click **Create**

### Step 4: Add Storage Server as Slave Node 🖇️

**Create the node**:
1. Go to **Manage Jenkins** → **Nodes**
2. Click **New Node** (left sidebar)
3. **Node name**: `Storage Server` (exactly as specified)
4. Select **Permanent Agent**
5. Click **Create**

**Configure the node**:

**Basic Settings**:
- **Name**: `Storage Server` (auto-filled)
- **Description**: `Storage Server for web app deployment`
- **Number of executors**: `1`
- **Remote root directory**: `/var/www/html` ⚠️ Must start with `/`
- **Labels**: `ststor01` (CRITICAL: This is used in pipeline)
- **Usage**: `Use this node as much as possible`

**Launch Method**:
- **Launch method**: `Launch agents via SSH`

**SSH Configuration**:
- **Host**: `172.16.238.15`
- **Credentials**: Select `natasha (ststor01-pass)` from dropdown
- **Host Key Verification Strategy**: `Non verifying Verification Strategy`

**Advanced** (leave defaults):
- **Port**: 22
- **JavaPath**: (leave empty)
- **JVM Options**: (leave empty)
- **Prefix Start Agent Command**: (leave empty)
- **Suffix Start Agent Command**: (leave empty)

**Availability**:
- **Availability**: `Keep this agent online as much as possible`

**Save**:
- Click **Save** at bottom

### Step 5: Verify Node Connection ✅

**Check node status**:
1. Go to **Manage Jenkins** → **Nodes**
2. Click **Storage Server**
3. Click **Log** (left sidebar)

**Expected successful log**:
```
[SSH] Authentication successful.
[SSH] Starting agent process...
Agent successfully connected and online
```

**If you see errors**:
- `java: command not found` → Go back to Step 1, install Java
- `class file version 61.0` → Go back to Step 1, upgrade to Java 17
- `Permission denied` → Go back to Step 1, fix permissions

**Relaunch if needed**:
- Click **Relaunch agent** button
- Wait for "Agent successfully connected and online"

**Verify in Build Executor Status**:
- Check left sidebar on Jenkins Dashboard
- Should show: `Storage Server 0/1`

### Step 6: Get Gitea Repository URL 🔗

**Find the repository URL**:
1. Click **Gitea** button in top bar
2. Login: `sarah` / `Sarah_pass123`
3. Navigate to **web_app** repository
4. Click the **Clone** button
5. Copy the **HTTP** URL

**Typical URL format**:
```
http://git.stratos.xfusioncorp.com/sarah/web_app.git
```
or
```
http://172.16.238.19:3000/sarah/web_app.git
```

**IMPORTANT**: Copy this URL exactly - you'll need it for the pipeline!

### Step 7: Create the Pipeline Job 🚀

**Create new job**:
1. Return to Jenkins Dashboard
2. Click **New Item** (left sidebar)
3. **Enter name**: `xfusion-webapp-job`
4. Select **Pipeline** (⚠️ NOT Multibranch Pipeline!)
5. Click **OK**

**Why "Pipeline" and not "Multibranch"?**
- Pipeline = Single job for one repository
- Multibranch = Multiple branches, separate jobs
- Task specifically requires: "must not be a Multibranch pipeline"

### Step 8: Configure Pipeline Script 📝

**In the configuration page**:

1. Scroll to **Pipeline** section (near bottom)
2. **Definition**: Select `Pipeline script`
3. In the **Script** text box, paste:

```groovy
pipeline {
    agent {
        label 'ststor01'
    }
    stages {
        stage('Deploy') {
            steps {
                // Clone repository to /var/www/html
                git url: 'http://git.stratos.xfusioncorp.com/sarah/web_app.git', 
                    branch: 'master'
                
                // Move files from web_app directory to parent
                sh '''
                    if [ -d ".git" ]; then
                        # Remove .git directory to save space
                        rm -rf .git
                    fi
                    
                    # Ensure all files are in the root directory
                    # (Not in a subdirectory)
                    if [ "$(ls -A)" ]; then
                        echo "Files deployed successfully to /var/www/html"
                    fi
                '''
            }
        }
    }
}
```

**⚠️ IMPORTANT**: Replace the Git URL with your actual Gitea URL from Step 6!

**What this pipeline does**:
1. **agent { label 'ststor01' }** - Runs on Storage Server
2. **stage('Deploy')** - Named exactly as required (case-sensitive!)
3. **git url: ...** - Clones repository to current directory (`/var/www/html`)
4. **sh '''...'''** - Cleanup commands to ensure proper deployment

4. Click **Save**

### Step 9: Run the Pipeline 🎬

**Execute the job**:
1. You'll be on the job's main page
2. Click **Build Now** (left sidebar)
3. Watch **Build History** (bottom left)
4. A new build (#1) should appear

**Monitor the build**:
1. Click on the build number (e.g., `#1`)
2. Click **Console Output**
3. Watch the deployment progress

**Expected output**:
```
Started by user admin
Running on Storage Server in /var/www/html
Cloning repository http://git.stratos.xfusioncorp.com/sarah/web_app.git
Cloning into '/var/www/html'...
[Deploy] $ /bin/sh -xe /tmp/jenkins...
Files deployed successfully to /var/www/html
Finished: SUCCESS
```

**Success indicators**:
- ✅ Build shows **Blue/Green** ball
- ✅ Console says **Finished: SUCCESS**
- ✅ Stage View shows green "Deploy" stage

### Step 10: Verify Website is Live 🌐

**Method 1: Using App Button** (Easiest):
1. Look for **App** button in top bar
2. Click it
3. Website should open in new tab

**Method 2: Check from Terminal**:
```bash
# From Jump Host, test Load Balancer
curl http://stlb01:8080

# Or try port 8091 (varies by environment)
curl http://stlb01:8091
```

**Method 3: Direct Server Check**:
```bash
# Test individual app servers
curl http://stapp01:8080
curl http://stapp02:8080
curl http://stapp03:8080
```

**What you should see**:
- ✅ Website content loads
- ✅ No "Directory Index" page
- ✅ No `/web_app` in the URL
- ✅ Main page shows directly

**Common issues**:

**If you see directory listing**:
- Problem: Files are in `/var/www/html/web_app` instead of `/var/www/html`
- Fix: Modify pipeline to move files up one level

**If you see 403 Forbidden**:
- Problem: Permission issue
- Fix: Run on Storage Server: `sudo chown -R natasha:natasha /var/www/html`

**If connection refused**:
- Problem: Wrong port
- Try: ports 80, 8080, 8091, or use the App button

## 🔍 Understanding the Pipeline Script

### Line-by-Line Explanation

```groovy
pipeline {
    // Define where this pipeline runs
    agent {
        label 'ststor01'  // Use node with this label (Storage Server)
    }
    
    stages {
        // Single stage named "Deploy" (case-sensitive!)
        stage('Deploy') {
            steps {
                // Clone Git repository
                git url: 'http://git...com/sarah/web_app.git', 
                    branch: 'master'
                
                // Execute shell commands
                sh '''
                    # Clean up .git directory (optional)
                    if [ -d ".git" ]; then
                        rm -rf .git
                    fi
                    
                    # Confirmation message
                    if [ "$(ls -A)" ]; then
                        echo "Files deployed successfully"
                    fi
                '''
            }
        }
    }
}
```

### Why These Specific Commands?

**`agent { label 'ststor01' }`**:
- Ensures deployment runs on Storage Server
- Not on Jenkins Master
- Matches the label we set in Step 4

**`git url: ...`**:
- Clones repository to current directory
- Current directory is `/var/www/html` (our remote root)
- Overwrites existing files with latest version

**`rm -rf .git`**:
- Git metadata not needed on production
- Saves disk space
- Optional but good practice

## ⚠️ Troubleshooting Guide

### Problem: Node Shows Red X ❌

**Check 1: Java installed?**
```bash
ssh natasha@172.16.238.15
java -version
# Should show version 17
```

**Check 2: Correct Java version?**
```bash
# If showing Java 11, upgrade:
sudo yum install -y java-17-openjdk-devel
sudo alternatives --config java
# Select Java 17
```

**Check 3: Permissions correct?**
```bash
ls -ld /var/www/html
# Should show natasha as owner
```

**Fix**: Relaunch agent in Jenkins UI

### Problem: Build Fails with Git Error ❌

**Error**: `Couldn't find any revision to build`

**Causes**:
- Wrong Git URL
- Wrong branch name
- Repository doesn't exist

**Fix**:
1. Verify URL in Gitea
2. Check branch name (usually `master` or `main`)
3. Update pipeline script with correct URL

### Problem: Files in Wrong Location ❌

**Symptom**: URL shows `/web_app` subdirectory

**Cause**: Git clones into subdirectory matching repo name

**Fix - Add to pipeline**:
```groovy
sh '''
    # Move files from subdirectory to parent
    if [ -d "web_app" ]; then
        mv web_app/* .
        rm -rf web_app
    fi
'''
```

### Problem: Build Shows Success But Site Not Updated ❌

**Check 1: Files actually deployed?**
```bash
ssh natasha@172.16.238.15
ls -la /var/www/html/
# Should show HTML files, not empty
```

**Check 2: Mounting working?**
```bash
# From any app server
ssh tony@172.16.238.10
ls -la /var/www/html/
# Should show same files as Storage Server
```

**Check 3: Apache running?**
```bash
ssh tony@172.16.238.10
sudo systemctl status httpd
# Should show "active (running)"
```

### Problem: Can't Select Pipeline Type ❌

**Symptom**: Only see "Freestyle project", no "Pipeline" option

**Cause**: Pipeline plugin not installed

**Fix**:
1. **Manage Jenkins** → **Plugins**
2. **Available plugins** tab
3. Search and install **Pipeline**
4. Restart Jenkins

## 🎓 Key Concepts Learned

1. **Jenkins Pipelines** - Code-based job definitions
2. **Pipeline Syntax** - Declarative pipeline structure
3. **Agent Labels** - Targeting specific nodes
4. **Git Integration** - Cloning repositories
5. **Shell Commands** - Executing bash in pipelines
6. **Shared Storage** - Central deployment point
7. **Java Compatibility** - Version matching requirements

## 💡 Best Practices

### Pipeline Design ✅
- ✅ Use descriptive stage names
- ✅ Keep stages focused (one purpose each)
- ✅ Add error handling
- ✅ Include verification steps
- ✅ Clean up unnecessary files

### Security 🔒
- ✅ Use credentials, never hardcode passwords
- ✅ Limit agent permissions
- ✅ Clean up sensitive data after deployment
- ✅ Use HTTPS for Git (when available)

### Deployment 🚀
- ✅ Test locally first
- ✅ Deploy to staging before production
- ✅ Implement rollback procedures
- ✅ Monitor logs for errors
- ✅ Verify deployment success

## 📊 Pipeline Flow Diagram

```
User clicks "Build Now"
        ↓
Jenkins Master schedules job
        ↓
Job sent to Storage Server agent (ststor01)
        ↓
Stage: Deploy starts
        ↓
Git clone from Gitea repository
        ↓
Files written to /var/www/html
        ↓
Shell cleanup commands execute
        ↓
Stage: Deploy completes ✅
        ↓
Files immediately available on all App Servers
(via shared mount)
        ↓
Load Balancer distributes traffic
        ↓
Website live!
```

## ✅ Validation Checklist

- [ ] Java 17 installed on Storage Server
- [ ] Permissions set: `natasha` owns `/var/www/html`
- [ ] SSH Build Agents plugin installed
- [ ] Pipeline plugin installed
- [ ] Git plugin installed
- [ ] Credentials created (ID: ststor01-pass)
- [ ] Node "Storage Server" created
- [ ] Label set to `ststor01`
- [ ] Remote directory: `/var/www/html`
- [ ] Node shows as online (0/1)
- [ ] Pipeline job created (NOT Multibranch)
- [ ] Job name: `xfusion-webapp-job`
- [ ] Stage named: `Deploy` (case-sensitive)
- [ ] Correct Git URL in script
- [ ] Build completed successfully
- [ ] Website accessible via App button
- [ ] No `/web_app` subdirectory in URL
- [ ] Screenshots taken

## 🎉 Success Criteria

- Storage Server node online and working
- Pipeline job created with correct name
- Single stage named "Deploy"
- Build shows SUCCESS status
- Website loads from Load Balancer
- Content displays without subdirectory
- All app servers serving same content

## 📌 Important Notes

- **Java 17 is MANDATORY** - Jenkins won't connect without it
- **Permissions are CRITICAL** - natasha must own `/var/www/html`
- **Label must match** - Pipeline uses `ststor01`, node must have this label
- **NOT Multibranch** - Use regular Pipeline job type
- **Stage name is case-sensitive** - Must be exactly `Deploy`
- **URL should be clean** - No `/web_app` in final URL
- **Test before submitting** - Click App button to verify

## 🔗 Additional Resources

- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Git Plugin Documentation](https://plugins.jenkins.io/git/)
- [SSH Build Agents](https://plugins.jenkins.io/ssh-slaves/)
- [Declarative Pipeline](https://www.jenkins.io/doc/book/pipeline/)

---

**Day 77 Complete! You've successfully created an automated deployment pipeline! 🎊**