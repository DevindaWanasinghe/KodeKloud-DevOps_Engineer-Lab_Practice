# Day 69: Install Jenkins Plugins 🔌

## Task Overview
Install Git and GitLab plugins in Jenkins to enable source code management and CI/CD integration.

**Requirements:**
- Login: admin / Adm!n321
- Install: Git plugin
- Install: GitLab plugin
- Restart Jenkins after installation
- Verify plugins installed

---

## What Are We Doing and Why?

### What are Jenkins Plugins? 

**Plugins = Apps for Jenkins**

```
Think of Jenkins like a smartphone 

Out of box:
- Basic functions only
- Can't do much
- Like phone without apps

With Plugins:
- Git integration 
- GitLab connection 
- Docker support 
- Kubernetes deployment 
- Slack notifications 

Plugins = Superpowers! 
```

---

### Why These Plugins? 

#### Git Plugin

```
What it does:
Connects Jenkins to Git repositories
Pulls code automatically
Detects code changes
Triggers builds on commits

Real-world use:
Developer pushes code → Git
    ↓
Jenkins (via Git plugin) detects push
    ↓
Automatically runs tests
    ↓
Reports results back

Like auto-sync between apps!
```

---

#### GitLab Plugin

```
What it does:
✅ Integrates with GitLab platform
✅ Reads GitLab webhooks
✅ Updates merge request status
✅ Triggers on GitLab events

Real-world use:
Developer creates merge request
    ↓
GitLab notifies Jenkins (via plugin)
    ↓
Jenkins tests the code
    ↓
Updates merge request: ✅ or ❌

Seamless integration!
```

---

### Without Plugins vs With Plugins 📊

```
Without Plugins:
❌ Manual code download
❌ Can't connect to Git/GitLab
❌ No automation
❌ Jenkins is just a shell

With Plugins:
✅ Automatic code fetch
✅ Full Git/GitLab integration
✅ Complete automation
✅ Jenkins is powerful tool!
```

---

## Server Information

| Server | IP Address | Username | Password |
|--------|-----------|----------|----------|
| Jenkins | 172.16.238.19 | admin | Adm!n321 |

---

## 📝 Implementation Steps

### Step 1: Access Jenkins UI 

**Click "Jenkins" button in lab interface**

**Or access:** `http://172.16.238.19:8080`

**Expected:** Jenkins login page

---

### Step 2: Login to Jenkins 

**Enter credentials:**
- Username: `admin`
- Password: `Adm!n321`

**Password is case-sensitive!**
- Capital A
- Exclamation mark (!)
- Number 3, not E

**Click:** `Sign in`

**Expected:** Jenkins Dashboard

---

### Step 3: Navigate to Plugin Manager 

**From Dashboard:**

**Click:** `Manage Jenkins` (left sidebar)

**Scroll down to:** `System Configuration` section

**Click:** `Plugins` (or `Manage Plugins`)

**Expected:** Plugin Manager page

---

### Understanding Plugin Manager Tabs

```
Available plugins:
- Plugins you can install
- Search and select here 

Installed plugins:
- Already installed plugins
- Check here for verification

Updates:
- Plugins with available updates
- Keep plugins current

Advanced:
- Manual plugin upload
- Proxy settings
```

---

### Step 4: Access Available Plugins 

**Click:** `Available plugins` tab (top left)

**You'll see:**
- Search box (top right)
- Long list of plugins
- Checkboxes next to each

**Purpose:**
```
Available = Can be installed
Thousands of plugins available
Search to find specific ones
```

---

### Step 5: Search for Git Plugin 

**In search box, type:** `Git`

**Find plugin named:** `Git`

**Check the box** next to it 

**Make sure it's "Git" not:**
- "Git Parameter"
- "Git Client"
- "GitHub"
- Just plain "Git" 

---

### Understanding Git Plugin

**What it provides:**
```
Core Git integration
Clone repositories
Checkout branches
Pull code updates
Track commits
Branch management

Foundation for Git operations!
```

---

### Step 6: Search for GitLab Plugin 

**Clear search box**

**Type:** `GitLab`

**Find plugin named:** `GitLab`

**Check the box** next to it 

**Both plugins now selected:**
-  Git
-  GitLab

---

### Understanding GitLab Plugin

**What it provides:**
```
GitLab-specific features:
- Merge request triggers
- Pipeline status updates
- GitLab API integration
- Webhook handling
- Authentication

Extends Git plugin for GitLab!
```

---

### Step 7: Install Plugins 

**Scroll to bottom of page**

**Click one of these buttons:**

**Option 1:** `Install without restart`
```
Installs immediately
No restart
May need manual restart later
```

**Option 2:** `Download now and install after restart`
```
Downloads first
Installs on restart
Cleaner installation
```

**Recommended:** Use Option 1 first

---

### Step 8: Monitor Installation Progress 

**You'll see:** Installation log page

**Shows:**
```
Installing: Git
[Progress bar]
Success 

Installing: GitLab
[Progress bar]
Success 

Dependencies may also install:
- Git Client Plugin
- Credentials Plugin
- Plain Credentials Plugin
```

**This is normal!** Plugins often need other plugins.

---

### Understanding Dependencies 

```
GitLab plugin needs Git plugin
Git plugin needs Git Client plugin
All need Credentials plugin

Like apps needing system libraries:
App → Framework → Operating System

Jenkins handles dependencies automatically! 
```

---

### Step 9: Restart Jenkins 

**CRITICAL STEP!**

**At bottom of installation page:**

**Check box:** `Restart Jenkins when installation is complete and no jobs are running`

**What this does:**
```
1. Waits for installations to finish
2. Checks no jobs running
3. Gracefully shuts down Jenkins
4. Starts Jenkins back up
5. Loads new plugins

Like restarting phone after app install!
```

---

### Step 10: Wait for Restart 

**You'll see messages:**
```
"Jenkins is going to shut down"
"Jenkins is restarting"
"Please wait while Jenkins is restarting"
```

**Timeline:**
```
0-30 seconds: Shutdown
30-60 seconds: Restart
60-90 seconds: Loading
90+ seconds: Login page appears

Total: 1-2 minutes usually 
```

**DON'T:**
- Refresh manually
- Click back button
- Close browser
- Panic!

**DO:**
- Wait patiently
- Watch for login page
- Be ready to login again

---

### Step 11: Login Again 

**Once login page appears:**

**Enter credentials again:**
- Username: `admin`
- Password: `Adm!n321`

**Click:** `Sign in`

**Expected:** Dashboard (with plugins loaded!)

---

### Step 12: Verify Plugins Installed 

**Navigate to installed plugins:**

**Click:** `Manage Jenkins`

**Click:** `Plugins`

**Click:** `Installed plugins` tab

**Search for:** `Git`

**Should see:**
- ✅ Git plugin
- ✅ Git Client Plugin (dependency)

**Search for:** `GitLab`

**Should see:**
- ✅ GitLab plugin

**All showing:** Enabled 

---

### Alternative Verification Method

**From Dashboard:**

**Click:** `New Item` (left sidebar)

**In job creation:**
- Look for "Git" in Source Code Management section
- If present, Git plugin working! ✅

---

## 📊 Complete Workflow

```
1. Access Jenkins UI
   ↓
2. Login (admin/Adm!n321)
   ↓
3. Navigate to Manage Jenkins
   ↓
4. Click Plugins
   ↓
5. Go to Available plugins
   ↓
6. Search for "Git"
   ↓
7. Check Git plugin ✅
   ↓
8. Search for "GitLab"
   ↓
9. Check GitLab plugin ✅
   ↓
10. Click Install
   ↓
11. Monitor installation progress
   ↓
12. Check restart box ✅
   ↓
13. Wait for restart (1-2 min)
   ↓
14. Login again
   ↓
15. Verify in Installed plugins
   ↓
✅ Plugins installed and active!
```

---

## ✅ Verification Checklist

**In Jenkins UI:**
- [ ] Successfully logged in
- [ ] Accessed Plugin Manager
- [ ] Found Git plugin in Available
- [ ] Found GitLab plugin in Available
- [ ] Selected both plugins
- [ ] Clicked Install
- [ ] Saw installation progress
- [ ] Checked restart box
- [ ] Waited for restart
- [ ] Logged in again
- [ ] Verified Git in Installed plugins
- [ ] Verified GitLab in Installed plugins
- [ ] Both showing as Enabled

---

## 🔗 Related Operations

```
# Check Jenkins version (UI)
Manage Jenkins → System Information → Jenkins version

# Update existing plugins
Manage Jenkins → Plugins → Updates → Select → Update

# Uninstall plugin
Manage Jenkins → Plugins → Installed → Uninstall

# View plugin dependencies
Installed plugins → Click plugin name → Dependencies tab

# Restart Jenkins manually (CLI)
ssh root@jenkins
systemctl restart jenkins
```

---

## 🛠️ Troubleshooting

### Issue: Can't find Git plugin

**Check spelling:**
- Type exactly: `Git`
- Not: `git` or `GIT`

**Clear filters:**
- Remove any category filters
- Search in Available plugins tab

---

### Issue: Installation fails

**Check internet connection:**
```bash
# From Jenkins server
ping pkg.jenkins.io
```

**Check Jenkins logs:**
```
Manage Jenkins → System Log
Look for download errors
```

---

### Issue: Restart doesn't complete

**Wait longer:** May take 3-5 minutes

**Manual restart if needed:**
```bash
# SSH to Jenkins server
ssh root@jenkins
# Password: S3curePass

# Restart Jenkins
systemctl restart jenkins

# Check status
systemctl status jenkins
```

---

### Issue: Plugin shows but not enabled

**Enable manually:**
1. Go to Installed plugins
2. Find plugin
3. Check if "Uninstall" button exists
4. If exists, plugin installed
5. Restart Jenkins if needed

---

### Issue: Dependencies not installed

**Normal behavior:**
```
Jenkins installs dependencies automatically
You may see extra plugins installed
This is expected! ✅

Examples:
- Git Client Plugin
- Credentials Plugin
- Plain Credentials Plugin
```

---

## 💡 Best Practices

### 1. Install Plugins from Available Tab

```
✅ Good - from Available plugins
Verified by Jenkins community
Safe and tested

❌ Bad - manual upload
May have compatibility issues
Security risks
```

---

### 2. Restart After Installation

```
✅ Good - always restart
Ensures plugins load correctly
Prevents issues

⚠️ May work without restart
But not guaranteed
```

---

### 3. Keep Plugins Updated

```
Check regularly:
Manage Jenkins → Plugins → Updates

Security fixes
Bug fixes
New features
```

---

### 4. Don't Install Too Many

```
✅ Good - install what you need
Better performance
Less complexity

❌ Bad - install everything
Slower Jenkins
More conflicts
```

---

## 🎯 Popular Plugin Categories

### Source Control
- Git ✅ (Today)
- GitHub
- GitLab ✅ (Today)
- Bitbucket

### Build Tools
- Maven
- Gradle
- npm

### Containerization
- Docker
- Kubernetes

### Notifications
- Email Extension
- Slack
- Microsoft Teams

### Testing
- JUnit
- TestNG
- Cucumber

---

## 🎯 Key Takeaways

1. **Plugins** = Apps for Jenkins 🧩
2. **Git plugin** = Git integration ✅
3. **GitLab plugin** = GitLab-specific features ✅
4. **Dependencies** install automatically 🔗
5. **Restart** required for plugins to load 🔄
6. **Wait patiently** during restart ⏳
7. **Verify** in Installed plugins ✅
8. **Available tab** = can install 📦
9. **Installed tab** = already installed ✅
10. **Keep updated** for security 🔒

---

**Day 69 Complete!** 🎉✨

**Remember:** Jenkins plugins are like smartphone apps - they extend functionality and connect Jenkins to the tools you need for your CI/CD pipeline!