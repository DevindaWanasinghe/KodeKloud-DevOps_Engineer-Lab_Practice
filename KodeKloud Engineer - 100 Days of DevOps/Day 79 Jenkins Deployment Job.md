# Day 79: Jenkins Deployment Job 🚀

## Task Overview

Create an automated Jenkins deployment pipeline that automatically deploys code changes from Git repository to production servers whenever developers push to the master branch. This is a complete CI/CD (Continuous Integration/Continuous Deployment) implementation.

## Objectives

- Install and configure Apache httpd on all app servers (port 8080)
- Create Jenkins job named `nautilus-app-deployment`
- Configure automatic deployment from Git repository
- Set up Gitea webhook for automatic triggers
- Deploy code to `/var/www/html` on Storage Server
- Test automated deployment by pushing changes

## What You'll Learn

- Complete CI/CD pipeline setup
- Automated deployment workflows
- Git webhook configuration
- Apache web server configuration
- SSH-based file deployment
- Permission management for automation
- Build trigger configuration

## What Are We Doing and Why?

**The Challenge**: Developers want their code changes to go live automatically without manual deployment.

**The Solution**: When developer Sarah pushes code to Git, Jenkins automatically:
1. Detects the change (webhook)
2. Pulls latest code
3. Deploys to Storage Server
4. Updates all app servers instantly

**Think of Jenkins as an "Automated Assistant"** :
- Watches Git repository 24/7
- Grabs new code immediately
- Deploys without human intervention
- Never forgets steps
- Works faster than manual deployment

**Real-World Benefits**:
- **Speed** - Instant deployments
- **Consistency** - Same process every time
- **Reliability** - No human errors
- **Tracking** - All deployments logged
- **Rollback** - Easy to undo if needed

## Prerequisites

- Jenkins UI access (admin/Adm!n321)
- Gitea UI access (sarah/Sarah_pass123)
- SSH access to all servers
- Repository `web` exists under sarah's home on Storage Server

## Infrastructure Overview

| Server | IP | User | Password | Purpose |
|--------|----|----|----------|---------|
| App Server 1 (stapp01) | 172.16.238.10 | tony | Ir0nM@n | Web server (httpd) |
| App Server 2 (stapp02) | 172.16.238.11 | steve | Am3ric@ | Web server (httpd) |
| App Server 3 (stapp03) | 172.16.238.12 | banner | BigGr33n | Web server (httpd) |
| Storage Server (ststor01) | 172.16.238.15 | sarah | Sarah_pass123 | Central deployment |
| Load Balancer (stlb01) | 172.16.238.14 | loki | Mischi3f | Traffic distribution |
| Jenkins | 172.16.238.19 | admin | Adm!n321 | CI/CD server |
| Gitea | git.stratos.xfusioncorp.com:80 | sarah | Sarah_pass123 | Git repository |

## 📝 Complete Step-by-Step Implementation

### Step 1: Install Apache httpd on All App Servers 

**Why?** App servers need web server software to serve the website to users.

**Do this on stapp01, stapp02, AND stapp03** (all three servers):

#### On App Server 1 (stapp01):

```bash
# SSH from Jump Host
ssh tony@172.16.238.10
# Password: Ir0nM@n

# Install Apache
sudo yum install -y httpd

# Configure to run on port 8080
sudo sed -i 's/Listen 80/Listen 8080/g' /etc/httpd/conf/httpd.conf

# Start and enable Apache
sudo systemctl start httpd
sudo systemctl enable httpd

# Verify it's running
sudo systemctl status httpd
# Should show: active (running)

# Test port 8080
sudo ss -tulnp | grep 8080
# Should show httpd listening on port 8080

# Exit
exit
```

#### On App Server 2 (stapp02):

```bash
ssh steve@172.16.238.11
# Password: Am3ric@

sudo yum install -y httpd
sudo sed -i 's/Listen 80/Listen 8080/g' /etc/httpd/conf/httpd.conf
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
exit
```

#### On App Server 3 (stapp03):

```bash
ssh banner@172.16.238.12
# Password: BigGr33n

sudo yum install -y httpd
sudo sed -i 's/Listen 80/Listen 8080/g' /etc/httpd/conf/httpd.conf
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
exit
```

**What we just did**:
- Installed Apache web server on all 3 app servers
- Changed default port from 80 to 8080 (as required)
- Started service and enabled auto-start on boot

### Step 2: Prepare Storage Server 

**Why?** Jenkins needs permission to deploy files to the web directory.

```bash
# SSH to Storage Server as natasha (has sudo)
ssh natasha@172.16.238.15
# Password: Bl@kW

# Give sarah ownership of deployment directory
sudo chown -R sarah:sarah /var/www/html

# Set proper permissions
sudo chmod 755 /var/www/html

# Verify
ls -ld /var/www/html
# Should show: drwxr-xr-x ... sarah sarah ... /var/www/html

# Verify repository exists
ls -la /home/sarah/
# Should see 'web' directory

# Check repository content
ls -la /home/sarah/web/
# Should see .git directory and index.html

# Exit
exit
```

### Step 3: Install Required Jenkins Plugins 

**Required plugins**:
1. **Git Plugin** - For Git operations (usually pre-installed)
2. **Gitea Plugin** - For Gitea webhook integration
3. **Publish Over SSH** - For SSH-based deployment (optional but helpful)

**Installation steps**:

1. Login to Jenkins (admin/Adm!n321)
2. Click **Manage Jenkins** → **Plugins**
3. Click **Available plugins** tab
4. Search and install:
   - Search: `Gitea` → Check box
   - Search: `Publish Over SSH` → Check box
   - Search: `Git` → Usually already installed
5. Click **Install without restart**
6. Check: "Restart Jenkins when installation is complete and no jobs are running"
7. Wait 60 seconds, refresh browser (F5)
8. Login again

### Step 4: Create Jenkins Credentials for Sarah 

**Why?** Jenkins needs sarah's credentials to access Git and Storage Server.

**Create Git credentials**:
1. Click **Manage Jenkins** → **Credentials**
2. Click **(global)** domain
3. Click **Add Credentials**

**Fill the form**:
- **Kind**: `Username with password`
- **Scope**: `Global`
- **Username**: `sarah`
- **Password**: `Sarah_pass123`
- **ID**: `sarah-git-creds`
- **Description**: `Sarah's Gitea credentials`
- Click **Create**

**Why two sets?** 
- One for pulling code from Git
- One for deploying to Storage Server (if using different method)

### Step 5: Create Jenkins Freestyle Job 

**Create the job**:
1. Jenkins Dashboard → **New Item**
2. **Name**: `nautilus-app-deployment`
3. Select **Freestyle project**
4. Click **OK**

### Step 6: Configure Source Code Management 

**In the job configuration page**:

1. Scroll to **Source Code Management** section
2. Select **Git** radio button

**Repository configuration**:
- **Repository URL**: `http://git.stratos.xfusioncorp.com/sarah/web.git`
  - ⚠️ Use the exact URL from your Gitea repository
- **Credentials**: Select `sarah (sarah-git-creds)` from dropdown
- **Branch Specifier**: Change from `*/master` to `master`
  - Or use `*/master` (both work)

**What this does**: Tells Jenkins where to get the code and how to authenticate.

### Step 7: Configure Build Triggers 

**Enable automatic builds**:

1. Scroll to **Build Triggers** section
2. Check ✅ **Gitea webhook**
   - This appears if Gitea plugin is installed
   - Allows Gitea to trigger builds automatically

**Alternative** (if Gitea webhook option not available):
- Check ✅ **Poll SCM**
- Schedule: `H/5 * * * *` (checks every 5 minutes)
- Or leave schedule empty and rely on manual webhook

**What this does**: Makes Jenkins listen for changes from Gitea.

### Step 8: Configure Build Steps 🛠️

**Add deployment command**:

1. Scroll to **Build** section
2. Click **Add build step** → **Execute shell**
3. In the command box, paste:

```bash
# Deploy all repository content to Storage Server
# -o StrictHostKeyChecking=no: Skip host key verification
# -r: Recursive copy (includes all files and subdirectories)
# ./*: Everything in current directory
sshpass -p 'Sarah_pass123' scp -o StrictHostKeyChecking=no -r ./* sarah@ststor01:/var/www/html/
```

**Breaking down the command**:
```bash
sshpass -p 'Sarah_pass123'          # Provides password automatically
scp                                  # Secure copy command
-o StrictHostKeyChecking=no          # Skip "Are you sure?" prompt
-r                                   # Recursive (copy directories)
./*                                  # All files in current directory
sarah@ststor01:/var/www/html/       # Destination: Storage Server
```

**Why this works**:
- Jenkins clones Git repo to workspace
- Command copies everything to Storage Server
- `/var/www/html` is mounted to all app servers
- One deployment updates all servers

4. Click **Save**

### Step 9: Configure Gitea Webhook 

**Why?** So Gitea notifies Jenkins immediately when code is pushed.

**Find the webhook URL**:
```
http://172.16.238.19:8080/gitea-webhook/post
```

**Set up webhook in Gitea**:

1. Click **Gitea** button in lab (or navigate to Gitea URL)
2. Login: `sarah` / `Sarah_pass123`
3. Click on **web** repository
4. Click **Settings** (top right)
5. Click **Webhooks** (left sidebar)
6. Click **Add Webhook** → Select **Gitea**

**Configure webhook**:
- **Target URL**: `http://172.16.238.19:8080/gitea-webhook/post`
- **HTTP Method**: `POST`
- **POST Content Type**: `application/json`
- **Secret**: Leave empty
- **Trigger On**: 
  - ✅ Push events (most important)
  - Can check others if needed
- **Active**: ✅ Checked

7. Click **Add Webhook**

**Test the webhook** (optional):
1. Click on the webhook you just created
2. Scroll to bottom
3. Click **Test Delivery**
4. Should show green checkmark if successful

### Step 10: Test the Automated Deployment 🧪

**This is where you become Sarah the developer!**

#### Part A: Update the Code

```bash
# SSH to Storage Server as sarah
ssh sarah@172.16.238.15
# Password: Sarah_pass123

# Navigate to repository
cd ~/web

# Check current content
cat index.html

# Edit the file
vi index.html
```

**In vi editor**:
1. Press `i` (enter insert mode)
2. Change content to exactly: `Welcome to the xFusionCorp Industries`
3. Press `Esc` (exit insert mode)
4. Type `:wq` (write and quit)
5. Press `Enter`

#### Part B: Push Changes to Git

```bash
# Configure Git (if first time)
git config --global user.email "sarah@stratos.xfusioncorp.com"
git config --global user.name "Sarah"

# Stage the changes
git add .

# Commit with message
git commit -m "Updated index.html for deployment"

# Push to master branch
git push origin master
# If asked for password: Sarah_pass123
```

**Expected output**:
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (3/3), 285 bytes | 285.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To http://git.stratos.xfusioncorp.com/sarah/web.git
   25c2d22..8a1b3c4  master -> master
```

#### Part C: Watch Jenkins React

1. Go back to Jenkins browser tab
2. Watch the **Build History** (bottom left)
3. A new build should appear automatically! ⚡
4. Build number increases (e.g., #2, #3)
5. Click on the build number
6. Click **Console Output** to watch progress

**Expected console output**:
```
Started by Gitea Push event
Building in workspace /var/lib/jenkins/workspace/nautilus-app-deployment
Cloning repository http://git.stratos.xfusioncorp.com/sarah/web.git
Checking out Revision 8a1b3c4... (master)
[nautilus-app-deployment] $ /bin/sh -xe /tmp/jenkins...
+ sshpass -p Sarah_pass123 scp -o StrictHostKeyChecking=no -r ./* sarah@ststor01:/var/www/html/
index.html                          100%   56    45.2KB/s   00:00
Finished: SUCCESS
```

#### Part D: Verify Website is Live

**Method 1: App Button** (Easiest):
1. Click **App** button in top bar
2. Website should load
3. Should show: "Welcome to the xFusionCorp Industries"

**Method 2: Command line**:
```bash
# From Jump Host
curl http://stlb01:8080
# Should return HTML with your text

# Test individual servers
curl http://stapp01:8080
curl http://stapp02:8080
curl http://stapp03:8080
```

**Success indicators**:
- ✅ Jenkins build shows SUCCESS (blue/green ball)
- ✅ Website shows updated content
- ✅ No subdirectories in URL (not /web)
- ✅ All app servers show same content

### Step 11: Test Multiple Deployments 🔄

**Why?** Task requires job to work on repetitive runs.

**Test again**:
```bash
# On Storage Server as sarah
cd ~/web

# Make another change
echo "<h1>Welcome to the xFusionCorp Industries</h1>" > index.html

# Push again
git add .
git commit -m "Added HTML tags"
git push origin master
```

**Verify**:
- New build triggers automatically
- Build succeeds again
- Website updates again
- No errors in console

## 🔍 Understanding the Complete Flow

```
Developer (Sarah) edits code
        ↓
git push origin master
        ↓
Gitea receives push
        ↓
Webhook notifies Jenkins
        ↓
Jenkins job triggers automatically
        ↓
Jenkins clones latest code
        ↓
Execute shell: scp files to Storage Server
        ↓
Files copied to /var/www/html on ststor01
        ↓
/var/www/html is mounted on all app servers
        ↓
Apache serves updated files
        ↓
Load Balancer distributes traffic
        ↓
Users see updated website instantly! ✅
```

## ⚠️ Troubleshooting Guide

### Error 1: Host key verification failed ❌

**Error**: `Host key verification failed`

**Cause**: First-time SSH connection asks for confirmation

**Fix**: Add `-o StrictHostKeyChecking=no` to scp command:
```bash
sshpass -p 'Sarah_pass123' scp -o StrictHostKeyChecking=no -r ./* sarah@ststor01:/var/www/html/
```

### Error 2: Permission denied ❌

**Error**: `scp: /var/www/html/index.html: Permission denied`

**Cause**: sarah doesn't own `/var/www/html`

**Fix**:
```bash
ssh natasha@ststor01
sudo chown -R sarah:sarah /var/www/html
sudo chmod 755 /var/www/html
```

### Error 3: sshpass: command not found ❌

**Symptom**: Jenkins can't find sshpass

**Fix**: Install sshpass on Jenkins server:
```bash
ssh admin@172.16.238.19
sudo yum install -y sshpass
```

**Alternative**: Use SSH keys instead of passwords

### Error 4: Build doesn't trigger automatically ❌

**Causes**:
- Webhook not configured
- Wrong webhook URL
- Gitea plugin not installed

**Fixes**:
1. Verify webhook URL: `http://172.16.238.19:8080/gitea-webhook/post`
2. Test webhook in Gitea (Test Delivery button)
3. Check Jenkins logs: **Manage Jenkins** → **System Log**
4. Use Poll SCM as backup: `H/5 * * * *`

### Error 5: Website doesn't update ❌

**Causes**:
- Deployment didn't complete
- Wrong destination path
- Apache not serving correct directory

**Diagnosis**:
```bash
# Check if files were copied
ssh sarah@ststor01
ls -la /var/www/html/
cat /var/www/html/index.html

# Check Apache configuration
ssh tony@stapp01
sudo cat /etc/httpd/conf/httpd.conf | grep DocumentRoot
```

### Error 6: Only index.html copied, not entire repository ❌

**Problem**: Command only copies one file

**Wrong**:
```bash
scp ... ./index.html sarah@ststor01:/var/www/html/
```

**Correct**:
```bash
scp -r ... ./* sarah@ststor01:/var/www/html/
```

**The `-r` and `*` are critical!**

## 🎓 Key Concepts Learned

1. **CI/CD Pipeline** - Automated build and deployment
2. **Git Webhooks** - Event-driven automation
3. **Jenkins Freestyle Jobs** - Basic job configuration
4. **Automated Deployment** - No manual intervention needed
5. **SSH File Transfer** - Using scp for deployment
6. **Apache Configuration** - Port customization
7. **Shared Storage** - Central deployment point
8. **Build Triggers** - Webhook vs polling

## 💡 Best Practices

### Security 🔒
- ✅ Use SSH keys instead of passwords (production)
- ✅ Limit Jenkins user permissions
- ✅ Use credentials store, not hardcoded passwords
- ✅ Enable webhook secrets
- ✅ Use HTTPS for Git connections

### Deployment 🚀
- ✅ Test deployments in staging first
- ✅ Implement rollback mechanism
- ✅ Add health checks after deployment
- ✅ Keep deployment logs
- ✅ Notify team of deployments

### Jenkins Jobs 🔧
- ✅ Use descriptive job names
- ✅ Add job descriptions
- ✅ Keep build history (configure retention)
- ✅ Add notification plugins (email/Slack)
- ✅ Test with multiple runs

## 📊 Architecture Diagram

```
┌─────────────────────┐
│   Developer (Sarah) │
│   Makes code change │
└──────────┬──────────┘
           │
           ↓ git push
┌──────────────────────┐
│   Gitea Repository   │
│   (web.git)          │
└──────────┬───────────┘
           │
           ↓ webhook
┌──────────────────────┐
│   Jenkins Server     │
│   Job: nautilus-app- │
│   deployment         │
└──────────┬───────────┘
           │
           ↓ scp files
┌──────────────────────┐
│  Storage Server      │
│  /var/www/html       │
│  (mounted)           │
└──────────┬───────────┘
           │
           ↓ shared mount
┌────────────────────────────────┐
│  App Servers (stapp01/02/03)   │
│  Apache httpd:8080             │
│  Serve files from shared mount │
└────────────┬───────────────────┘
             │
             ↓ traffic
┌────────────────────┐
│  Load Balancer     │
│  (stlb01)          │
└────────────┬───────┘
             │
             ↓
┌────────────────────┐
│  End Users         │
│  See updated site  │
└────────────────────┘
```

## ✅ Validation Checklist

- [ ] Apache installed on all 3 app servers
- [ ] Apache listening on port 8080 (not 80)
- [ ] Apache started and enabled
- [ ] `/var/www/html` owned by sarah
- [ ] Repository `web` exists in sarah's home
- [ ] Git plugin installed in Jenkins
- [ ] Gitea plugin installed in Jenkins
- [ ] Jenkins credentials created for sarah
- [ ] Job named `nautilus-app-deployment`
- [ ] Git repository configured
- [ ] Gitea webhook build trigger enabled
- [ ] Shell script copies all files (not just index.html)
- [ ] StrictHostKeyChecking disabled in scp command
- [ ] Webhook configured in Gitea
- [ ] Webhook tested successfully
- [ ] index.html updated with required text
- [ ] Changes pushed to master branch
- [ ] Jenkins build triggered automatically
- [ ] Build completed successfully
- [ ] Website shows updated content
- [ ] No `/web` subdirectory in URL
- [ ] Multiple builds work successfully

## 🎉 Success Criteria

- Apache httpd running on port 8080 on all app servers
- Jenkins job `nautilus-app-deployment` created
- Job automatically triggers on Git push
- Code deploys to `/var/www/html` successfully
- Website shows: "Welcome to the xFusionCorp Industries"
- URL loads without subdirectories
- Multiple deployments work without errors
- Build history shows successful automated runs

## 📌 Important Notes

- **Deploy entire repository** - Not just index.html
- **Port 8080** - Apache must use 8080, not 80
- **sarah must own /var/www/html** - Critical for deployment success
- **StrictHostKeyChecking=no** - Prevents host key prompts
- **Test multiple runs** - Job must pass repeatedly
- **Use sudo user for deployment** - If permission issues occur
- **Webhook URL** - Must be exact: `/gitea-webhook/post`
- **No subdirectories** - Files go directly to `/var/www/html`

## 🔗 Additional Resources

- [Jenkins Freestyle Projects](https://www.jenkins.io/doc/book/using/using-freestyle-projects/)
- [Git Hooks and Webhooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)
- [Apache httpd Configuration](https://httpd.apache.org/docs/2.4/)
- [SCP Command Guide](https://linux.die.net/man/1/scp)

---

**Day 79 Complete! You've built a complete CI/CD pipeline with automated deployment! 🎊**