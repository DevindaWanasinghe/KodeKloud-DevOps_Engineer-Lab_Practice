# Day 80: Jenkins Chained Builds ⛓️

## Task Overview

Create two linked Jenkins jobs where the second job (service restart) only runs if the first job (deployment) succeeds. This implements a safe deployment pipeline where Apache restarts only happen after successful code deployment.

## Objectives

- Create upstream job: `nautilus-app-deployment` (deploys code)
- Create downstream job: `manage-services` (restarts Apache)
- Link jobs so downstream triggers only on upstream success
- Deploy code to shared storage
- Restart httpd service on all app servers automatically

## What You'll Learn

- Jenkins job chaining (upstream/downstream)
- Build triggers and dependencies
- Conditional job execution
- Remote command execution with sudo
- SSH automation with sshpass
- Error handling in automation
- Multi-server management

## What Are Chained Builds?

**Chained Builds** = One job automatically triggers another job, but only under certain conditions.

**Think of it like dominoes** :
- First domino falls (deployment succeeds)
- Second domino falls automatically (service restarts)
- If first domino doesn't fall, second one stays standing (safety!)

### The Real-World Scenario

**Problem**: You deploy new code but forget to restart Apache, so users still see old content.

**Worse Problem**: You restart Apache even when deployment failed, causing downtime.

**Solution**: Chain the jobs!
```
Job 1: Deploy code
   ↓
   If SUCCESS → Job 2: Restart Apache
   If FAILURE → Stop (don't restart)
```

**Why This Matters**:
- **Safety** - Services only restart after successful deployment
- **Automation** - No manual steps to remember
- **Tracking** - See exactly what triggered service restarts
- **Consistency** - Same process every time

## Prerequisites

- Jenkins UI access (admin/Adm!n321)
- Gitea UI access (sarah/Sarah_pass123)
- Apache already installed on all app servers
- Shared storage at `/var/www/html`
- Repository `web` exists on Storage Server

## Infrastructure Overview

| Server | IP | User | Password | Purpose |
|--------|----|----|----------|---------|
| Storage Server (ststor01) | 172.16.238.15 | natasha | Bl@kW | Central storage |
| App Server 1 (stapp01) | 172.16.238.10 | tony | Ir0nM@n | Web server |
| App Server 2 (stapp02) | 172.16.238.11 | steve | Am3ric@ | Web server |
| App Server 3 (stapp03) | 172.16.238.12 | banner | BigGr33n | Web server |
| Jenkins | 172.16.238.19 | admin | Adm!n321 | CI/CD server |

## 📝 Step-by-Step Implementation

### Step 1: Install Required Jenkins Plugins 

**Required plugins**:
1. **Git Plugin** - For Git operations (usually pre-installed)
2. **SSH Agent Plugin** - For SSH connections
3. **Parameterized Trigger Plugin** - For job chaining

**Installation steps**:
1. Login to Jenkins (admin/Adm!n321)
2. Click **Manage Jenkins** → **Plugins**
3. Click **Available plugins** tab
4. Search and install each:
   - Search: `SSH Agent` → Check box
   - Search: `Parameterized Trigger` → Check box
   - Search: `Git` → Usually already installed
5. Click **Install without restart**
6. Check: "Restart Jenkins when installation is complete and no jobs are running"
7. Wait 60 seconds
8. Refresh browser (F5)
9. Login again

### Step 2: Create Upstream Job (Deployment) 

**Create the job**:
1. Jenkins Dashboard → **New Item**
2. **Name**: `nautilus-app-deployment`
3. Select **Freestyle project**
4. Click **OK**

### Step 3: Configure Git Repository 

**Source Code Management**:
1. In job configuration, scroll to **Source Code Management**
2. Select **Git** radio button

**If you don't see "Git" option**:
- You might have selected wrong job type (use Freestyle, not Pipeline)
- Git plugin might not be installed (go back to Step 1)

**Repository configuration**:
- **Repository URL**: `http://git.stratos.xfusioncorp.com/sarah/web.git`
- **Credentials**: 
  - If needed, click **Add** → **Jenkins**
  - **Kind**: Username with password
  - **Username**: `sarah`
  - **Password**: `Sarah_pass123`
  - **ID**: `sarah-git`
  - Click **Add**
  - Select from dropdown
- **Branch Specifier**: `*/master` or `master`

### Step 4: Configure Deployment Build Step 

**Add build step**:
1. Scroll to **Build** section
2. Click **Add build step** → **Execute shell**
3. In the command box, paste:

```bash
# Deploy code to Storage Server
# All files will be copied to shared storage
sshpass -p 'Bl@kW' scp -o StrictHostKeyChecking=no -r ./* natasha@ststor01:/var/www/html/
```

**Command breakdown**:
```bash
sshpass -p 'Bl@kW'              # Provide password automatically
scp                              # Secure copy command
-o StrictHostKeyChecking=no      # Skip "Are you sure?" prompt
-r                               # Recursive (all files/folders)
./*                              # Everything in workspace
natasha@ststor01:/var/www/html/  # Destination
```

**Why this works**:
- Jenkins clones Git repo to workspace
- Command copies all files to Storage Server
- Storage Server's `/var/www/html` is shared with all app servers
- One copy updates all servers

### Step 5: Configure Post-Build Actions (Job Linking) 🔗

**Link to downstream job**:
1. Scroll to **Post-build Actions** section
2. Click **Add post-build action** → **Build other projects**
3. **Projects to build**: `manage-services`
4. **Trigger only if build is stable**: ✅ Check this box
   - This is CRITICAL - only triggers on success

**What this does**:
- After deployment finishes successfully
- Automatically starts `manage-services` job
- If deployment fails, service restart is skipped

5. Click **Save**

### Step 6: Create Downstream Job (Service Management) 🔧

**Create second job**:
1. Jenkins Dashboard → **New Item**
2. **Name**: `manage-services`
3. Select **Freestyle project**
4. Click **OK**

### Step 7: Configure Build Triggers 📡

**Set up automatic triggering**:
1. In job configuration, scroll to **Build Triggers**
2. Check ✅ **Build after other projects are built**
3. **Projects to watch**: `nautilus-app-deployment`
4. **Trigger only if build is stable**: ✅ Must be checked
   - Ensures restart only happens after successful deployment

**What this does**:
- Job waits for `nautilus-app-deployment` to finish
- Only triggers if upstream job succeeds (is "stable")
- Skipped if upstream fails

### Step 8: Configure Service Restart Commands 🔄

**Add build step**:
1. Scroll to **Build** section
2. Click **Add build step** → **Execute shell**
3. In the command box, paste:

```bash
# Restart Apache on all app servers
# Only runs if deployment was successful

# App Server 1
sshpass -p 'Ir0nM@n' ssh -o StrictHostKeyChecking=no tony@stapp01 "echo 'Ir0nM@n' | sudo -S systemctl restart httpd"

# App Server 2
sshpass -p 'Am3ric@' ssh -o StrictHostKeyChecking=no steve@stapp02 "echo 'Am3ric@' | sudo -S systemctl restart httpd"

# App Server 3
sshpass -p 'BigGr33n' ssh -o StrictHostKeyChecking=no banner@stapp03 "echo 'BigGr33n' | sudo -S systemctl restart httpd"
```

**Command breakdown**:
```bash
sshpass -p 'Ir0nM@n'                    # SSH password
ssh -o StrictHostKeyChecking=no         # Connect without prompt
tony@stapp01                            # Server and user
"echo 'Ir0nM@n' | sudo -S ..."         # Provide sudo password
systemctl restart httpd                 # Restart Apache
```

**Critical parts explained**:
- `"..."` - Quotes around entire command
- `echo 'password'` - Types password
- `|` - Pipe: passes password to next command
- `sudo -S` - Read sudo password from input
- Without `-S`, sudo waits for terminal input that never comes

4. Click **Save**

## 🧪 Step 9: Test the Complete Chain 🔗

### Test 1: Manual Trigger

**Trigger upstream job**:
1. Go to `nautilus-app-deployment` job
2. Click **Build Now**
3. Watch build progress

**Expected behavior**:
```
nautilus-app-deployment
   ↓ (Building...)
   ↓ (Cloning Git...)
   ↓ (Copying files...)
   ↓ (SUCCESS)
   ↓ (Triggers downstream)
manage-services
   ↓ (Starting automatically)
   ↓ (Restarting httpd on stapp01...)
   ↓ (Restarting httpd on stapp02...)
   ↓ (Restarting httpd on stapp03...)
   ↓ (SUCCESS)
```

**Visual indicators**:
- Both jobs show blue/green balls (success)
- Build history shows linked builds
- Console output shows trigger message

### Test 2: Verify Website Updates

**Check the deployed content**:
1. Click **App** button in top bar
2. Website should load
3. Content should match latest from Git
4. No `/web` subdirectory in URL

**Command line verification**:
```bash
# From Jump Host
curl http://stlb01:8080
# Should show latest content

# Check individual servers
curl http://stapp01:8080
curl http://stapp02:8080
curl http://stapp03:8080
# All should show same content
```

### Test 3: Verify Services Restarted

**Check Apache status**:
```bash
# SSH to any app server
ssh tony@172.16.238.10

# Check Apache status
sudo systemctl status httpd
# Should show: active (running)
# Recent start time confirms restart

# Check last restart time
sudo journalctl -u httpd | tail -20
# Should show recent restart logs
```

## 🔍 Understanding the Complete Flow

```
1. User clicks "Build Now" on nautilus-app-deployment
        ↓
2. Jenkins clones Git repository
   (Pulls latest code from Gitea)
        ↓
3. Build step: Copy files to Storage Server
   (scp ./* to ststor01:/var/www/html/)
        ↓
4. Build completes: SUCCESS
        ↓
5. Post-build action: Trigger manage-services
   (Only if build is stable)
        ↓
6. manage-services job starts automatically
        ↓
7. SSH to stapp01 and restart httpd
        ↓
8. SSH to stapp02 and restart httpd
        ↓
9. SSH to stapp03 and restart httpd
        ↓
10. All services restarted: SUCCESS
        ↓
11. Users see updated website immediately
```

## ⚠️ Complete Troubleshooting Guide

### Error 1: Git Option Not Visible ❌

**Symptom**: No "Git" in Source Code Management section

**Causes**:
- Wrong job type selected (Pipeline instead of Freestyle)
- Git plugin not installed

**Fixes**:
1. **Check job type**: Must be Freestyle project
2. **Install Git plugin**:
   - **Manage Jenkins** → **Plugins** → **Available**
   - Search: `Git`
   - Install and restart Jenkins

### Error 2: Host Key Verification Failed ❌

**Error**: `Host key verification failed`

**Console shows**:
```
+ sshpass -p natasha scp -r ./* natasha@ststor01:/var/www/html/
Host key verification failed.
```

**Cause**: First-time SSH connection requires confirmation

**Fix**: Add `-o StrictHostKeyChecking=no`:
```bash
sshpass -p 'Bl@kW' scp -o StrictHostKeyChecking=no -r ./* natasha@ststor01:/var/www/html/
```

### Error 3: Permission Denied (Wrong Password) ❌

**Error**: `Permission denied, please try again`

**Console shows**:
```
Warning: Permanently added 'ststor01' to known hosts.
Permission denied, please try again.
```

**Cause**: Wrong password used

**Wrong**:
```bash
sshpass -p 'natasha' scp ...  # natasha is username, not password!
```

**Correct**:
```bash
sshpass -p 'Bl@kW' scp ...    # Bl@kW is the correct password
```

### Error 4: Sudo Requires Terminal ❌

**Error**: `sudo: a terminal is required to read the password`

**Console shows**:
```
sudo: a terminal is required to read the password
sudo: a password is required
```

**Cause**: sudo waits for interactive password input

**Wrong**:
```bash
ssh tony@stapp01 "sudo systemctl restart httpd"
```

**Correct**:
```bash
ssh tony@stapp01 "echo 'Ir0nM@n' | sudo -S systemctl restart httpd"
```

**Key changes**:
- Add quotes around entire command
- Use `echo 'password' |` to provide password
- Add `-S` flag to sudo (read from stdin)

### Error 5: Downstream Job Doesn't Trigger ❌

**Symptom**: Upstream succeeds but downstream doesn't start

**Causes**:
- Not linked correctly in post-build actions
- Wrong job name specified
- "Trigger only if stable" not checked

**Diagnosis**:
1. Check upstream job **Console Output**
2. Should show: `Triggering a new build of manage-services`
3. If missing, post-build action not configured

**Fix**:
1. Open upstream job → **Configure**
2. **Post-build Actions** → **Build other projects**
3. **Projects to build**: `manage-services`
4. ✅ **Trigger only if build is stable**
5. Save

### Error 6: Only Copies Single File ❌

**Problem**: Only `index.html` copied, not entire repository

**Wrong**:
```bash
scp ... ./index.html natasha@ststor01:/var/www/html/
```

**Correct**:
```bash
scp -r ... ./* natasha@ststor01:/var/www/html/
```

**Key changes**:
- Add `-r` flag (recursive)
- Use `./*` (all files) not `./index.html`

## 🎓 Key Concepts Learned

1. **Chained Builds** - Jobs triggering other jobs
2. **Upstream/Downstream** - Parent and child job relationships
3. **Conditional Triggers** - Only run if previous job succeeds
4. **Remote Execution** - SSH commands from Jenkins
5. **Sudo Automation** - Providing passwords to sudo non-interactively
6. **Build Stability** - Success/failure states
7. **Post-Build Actions** - Tasks after main build completes

## 💡 Best Practices

### Job Design ✅
- ✅ Separate concerns (deployment vs service management)
- ✅ Chain only related jobs
- ✅ Use "stable" trigger for critical operations
- ✅ Add job descriptions
- ✅ Use meaningful names

### Error Handling 🛡️
- ✅ Check exit codes
- ✅ Add verification steps
- ✅ Log all operations
- ✅ Send notifications on failure
- ✅ Implement rollback procedures

### Security 🔒
- ✅ Use SSH keys instead of passwords (production)
- ✅ Store credentials in Jenkins vault
- ✅ Limit sudo permissions
- ✅ Use least privilege principle
- ✅ Audit automated actions

### Testing 🧪
- ✅ Test both success and failure scenarios
- ✅ Verify job doesn't run on upstream failure
- ✅ Check all servers receive updates
- ✅ Confirm services restart correctly
- ✅ Test multiple consecutive runs

## 📊 Job Chaining Patterns

### Pattern 1: Linear Chain (Our Implementation)
```
Deploy → Restart Services
```
**Use when**: Single sequential dependency

### Pattern 2: Parallel Chain
```
Deploy → Restart App Servers
      → Restart Load Balancer
```
**Use when**: Multiple independent downstream jobs

### Pattern 3: Conditional Chain
```
Deploy → Test
      → If tests pass → Production Deploy
      → If tests fail → Notify Team
```
**Use when**: Quality gates required

## 📈 Monitoring and Validation

### Check Job Status
```bash
# View recent builds
# Both jobs should show blue/green status

# Check last build
# Should show: "Triggered by upstream project"
```

### Verify Deployment
```bash
# On Storage Server
ssh natasha@ststor01
ls -la /var/www/html/
# Should show all repository files
```

### Verify Service Status
```bash
# On each app server
for server in stapp01 stapp02 stapp03; do
  ssh user@$server "sudo systemctl status httpd | grep Active"
done
# All should show: active (running)
```

## ✅ Validation Checklist

- [ ] Git plugin installed
- [ ] SSH Agent plugin installed
- [ ] Parameterized Trigger plugin installed
- [ ] Job `nautilus-app-deployment` created
- [ ] Git repository configured with credentials
- [ ] Deployment script uses correct password (Bl@kW)
- [ ] StrictHostKeyChecking disabled
- [ ] Post-build action links to manage-services
- [ ] "Trigger only if stable" checked
- [ ] Job `manage-services` created
- [ ] Build trigger set to wait for upstream
- [ ] Service restart commands include sudo -S
- [ ] All three app servers in restart script
- [ ] Passwords correct for all servers
- [ ] Manual build of upstream works
- [ ] Downstream triggers automatically
- [ ] Services restart successfully
- [ ] Website updates correctly
- [ ] Multiple builds work consecutively

## 🎉 Success Criteria

- Upstream job `nautilus-app-deployment` deploys successfully
- Downstream job `manage-services` triggers automatically
- Downstream only runs when upstream succeeds
- Apache restarts on all 3 app servers
- Website shows latest content
- No manual intervention required
- Multiple builds work correctly
- All builds show SUCCESS status

## 📌 Important Notes

- **Chaining is conditional** - Downstream only runs on upstream success
- **Passwords in quotes** - Always quote passwords in shell commands
- **sudo -S is critical** - Without it, sudo waits for terminal
- **StrictHostKeyChecking=no** - Prevents host key prompts
- **Test both jobs separately first** - Easier to debug
- **Quotes around SSH commands** - Entire command in quotes
- **All files copied** - Use `.*` not single filename
- **Multiple runs must work** - Job should be repeatable

## 🔗 Additional Resources

- [Jenkins Parameterized Trigger Plugin](https://plugins.jenkins.io/parameterized-trigger/)
- [Jenkins Build Pipeline](https://www.jenkins.io/doc/book/pipeline/)
- [SSH Authentication](https://www.ssh.com/academy/ssh)
- [Sudo Non-Interactive](https://unix.stackexchange.com/questions/50584)

---

**Day 80 Complete! You've mastered Jenkins chained builds! 🎊**