# Day 76: Jenkins Project Security 🔐

## Task Overview

Configure project-based security in Jenkins by granting specific permissions to two new developers (sam and rohan) for accessing the "Packages" job. Implement fine-grained access control using Matrix Authorization Strategy.

## Objectives

- Install Matrix Authorization Strategy plugin
- Configure project-based security for the "Packages" job
- Grant specific permissions to user "sam"
- Grant different permissions to user "rohan"
- Use "Inherit permissions from parent ACL" strategy
- Verify users can access the job with correct permissions

## What You'll Learn

- Jenkins security models
- Project-based matrix authorization
- Fine-grained permission control
- User access management
- Security best practices
- Permission inheritance strategies
- Testing and verifying access controls

## What is Jenkins Project Security?

Think of Jenkins security like a **high-security building** :

**Without Project Security**:
- Everyone with building access can enter ALL rooms
- New developers can accidentally modify critical jobs
- No control over who does what

**With Project Security**:
- Global access = Building entry key 
- Project permissions = Room-specific badges 
- Each person only has access to their assigned rooms
- Specific actions allowed per person

### The Principle of Least Privilege

**Definition**: Give users only the minimum permissions needed to do their job.

**Why this matters**:
- **Security** - Limits damage from accidents or malicious actions
- **Compliance** - Meets audit and regulatory requirements
- **Clarity** - Users know exactly what they can/cannot do
- **Accountability** - Easy to track who made changes

## Prerequisites

- Jenkins UI access (admin/Adm!n321)
- Existing Jenkins job named "Packages"
- Two existing users: sam and rohan
- Basic understanding of Jenkins jobs

## User and Permission Overview

### Existing Users

| Username | Password | Purpose |
|----------|----------|---------|
| sam | sam@pass12345 | New Developer 1 |
| rohan | rohan@pass12345 | New Developer 2 |

### Required Permissions

**Sam's Permissions** (Basic Developer):
- ✅ **Build** - Trigger job builds
- ✅ **Configure** - Modify job settings
- ✅ **Read** - View job details

**Rohan's Permissions** (Senior Developer):
- ✅ **Build** - Trigger job builds
- ✅ **Cancel** - Stop running builds
- ✅ **Configure** - Modify job settings
- ✅ **Read** - View job details
- ✅ **Update** - Update job configuration
- ✅ **Tag** - Tag SCM (Source Control) changes

## 📝 Step-by-Step Implementation

### Step 1: Access Jenkins UI 

**Login to Jenkins**:
1. Click Jenkins button in top bar (or navigate to Jenkins URL)
2. Login credentials:
   - **Username**: `admin`
   - **Password**: `Adm!n321`

### Step 2: Install Matrix Authorization Strategy Plugin 🔌

Jenkins needs a special plugin to enable project-based permissions.

**Installation steps**:
1. Click **Manage Jenkins** (left sidebar) ⚙️
2. Click **Plugins** (or **Manage Plugins**)
3. Click **Available plugins** tab
4. In the search box, type: `Matrix Authorization Strategy`
5. Check the checkbox next to **Matrix Authorization Strategy Plugin**
6. Click **Install without restart** (or **Download now and install after restart**)

**Important - Restart Jenkins**:
7. After installation completes, check the box: **"Restart Jenkins when installation is complete and no jobs are running"**
8. Wait 30-60 seconds for Jenkins to restart
9. Refresh browser page (F5) if UI appears stuck
10. Log back in as admin

**What this plugin does**:
- Enables fine-grained permission control
- Allows project-based authorization
- Creates permission matrix for users/groups
- Supports inheritance strategies

### Step 3: Configure Global Security Settings 🌍

Grant basic access so users can see the Jenkins dashboard.

**Configure global authorization**:
1. Click **Manage Jenkins** → **Configure Global Security** (or **Security**)
2. Scroll to **Authorization** section

**Set authorization strategy**:
3. Select the radio button: **Project-based Matrix Authorization Strategy**
   - ⚠️ This enables project-level permissions
   - Allows different permissions per job

**Add users for global access**:
4. In the matrix that appears, click **Add user...** button
5. Enter username: `sam`
6. Click **OK**
7. Click **Add user...** again
8. Enter username: `rohan`
9. Click **OK**

**Grant Overall Read permission**:
10. Look for the **Overall** column in the permission matrix
11. Find the **Read** checkbox under **Overall**
12. Check ✅ the **Read** box for both `sam` and `rohan`
    - This allows them to login and see the dashboard
    - Without this, they can't access Jenkins at all

**Important**: Make sure `admin` user has **ALL** permissions checked (should be already set)

13. Scroll to bottom and click **Save** 💾

**Why "Overall Read"?**
- Minimum permission to login to Jenkins
- Can see the dashboard
- Can view public jobs (if allowed)
- Cannot modify anything globally

### Step 4: Enable Project-Based Security on "Packages" Job 📦

Configure the specific job to use project-based permissions.

**Access the job**:
1. Return to Jenkins **Dashboard**
2. Locate and click on the **Packages** job

**Enter configuration**:
3. Click **Configure** (left sidebar)

**Enable project-based security**:
4. Scroll to the **General** section (usually at the top)
5. Look for checkbox: **Enable project-based security**
6. Check ✅ this box
   - This activates permission control for this specific job
   - Overrides global settings for this job

**Set inheritance strategy**:
7. Look for **Inheritance Strategy** dropdown (appears after enabling project security)
8. Select: **Inherit permissions from parent ACL**
   - ACL = Access Control List
   - Means: Start with global permissions, then add project-specific ones
   - Users need both global and project permissions

### Step 5: Add Users to Project Security Matrix 👥

**Add sam**:
1. In the project security section, click **Add user...** button
2. Enter: `sam`
3. Click **OK**

**Add rohan**:
4. Click **Add user...** again
5. Enter: `rohan`
6. Click **OK**

Now both users appear in the permission matrix for this job.

### Step 6: Grant Permissions to Sam 🧑‍💻

**Sam's required permissions**: Build, Configure, Read

**Grant permissions**:
1. Find **sam** row in the permission matrix
2. Look for the **Job** category columns
3. Check ✅ the following boxes for sam:
   - **Job → Build** (Trigger builds)
   - **Job → Configure** (Modify job settings)
   - **Job → Read** (View job details)

**Visual representation**:
```
User: sam
├── Job
│   ├── ✅ Build
│   ├── ✅ Configure
│   └── ✅ Read
```

### Step 7: Grant Permissions to Rohan 👨‍💻

**Rohan's required permissions**: Build, Cancel, Configure, Read, Update, Tag

**Grant permissions**:
1. Find **rohan** row in the permission matrix
2. Check ✅ the following boxes for rohan:

**Under Job category**:
   - **Job → Build** (Trigger builds)
   - **Job → Cancel** (Stop running builds)
   - **Job → Configure** (Modify job settings)
   - **Job → Read** (View job details)
   - **Job → Update** (Update job configuration)

**Under SCM category**:
   - **SCM → Tag** (Tag source control changes)
   - ⚠️ Note: SCM column may be separate from Job column

**Visual representation**:
```
User: rohan
├── Job
│   ├── ✅ Build
│   ├── ✅ Cancel
│   ├── ✅ Configure
│   ├── ✅ Read
│   └── ✅ Update
└── SCM
    └── ✅ Tag
```

### Step 8: Save Configuration 💾

1. Scroll to the bottom of the configuration page
2. Click **Save** button
3. You'll be returned to the job's main page

### Complete Permission Matrix

| User | Overall Read | Job: Read | Job: Build | Job: Configure | Job: Cancel | Job: Update | SCM: Tag |
|------|--------------|-----------|------------|----------------|-------------|-------------|----------|
| admin | ✅ (All) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| sam | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| rohan | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## 🧪 Step 9: Verify Permissions ✅

Test that permissions are working correctly.

### Test Sam's Access

**Login as sam**:
1. Click on **admin** (top right corner)
2. Click **Log out**
3. Login with:
   - **Username**: `sam`
   - **Password**: `sam@pass12345`

**Verify sam can**:
- ✅ See the Jenkins dashboard
- ✅ See the "Packages" job in the job list
- ✅ Click on "Packages" job
- ✅ See **Build Now** button (Build permission)
- ✅ See **Configure** link (Configure permission)
- ✅ View build history (Read permission)

**Verify sam cannot**:
- ❌ Cancel running builds (no Cancel permission)
- ❌ See "Tag" options (no Tag permission)
- ❌ Access other jobs he doesn't have permission for

### Test Rohan's Access

**Login as rohan**:
1. Log out from sam's account
2. Login with:
   - **Username**: `rohan`
   - **Password**: `rohan@pass12345`

**Verify rohan can**:
- ✅ See the Jenkins dashboard
- ✅ See the "Packages" job
- ✅ Click **Build Now** (Build permission)
- ✅ Access **Configure** (Configure permission)
- ✅ Click red ⏹️ icon to cancel builds (Cancel permission)
- ✅ See Update options (Update permission)
- ✅ See Tag options in SCM section (Tag permission)
- ✅ View all build details (Read permission)

**Verify rohan has more permissions than sam**:
- ✅ Can cancel builds (sam cannot)
- ✅ Can tag SCM (sam cannot)
- ✅ Can update job (sam cannot)

### Test Admin Access

**Login as admin**:
1. Verify admin still has full access to everything
2. Can see all jobs
3. Can modify global settings
4. Has all permissions on all jobs

## 🔍 Understanding Jenkins Permissions

### Permission Categories

**Overall** - Global Jenkins permissions:
- **Administer** - Full Jenkins control
- **Read** - View Jenkins dashboard
- **Manage** - Manage nodes and plugins

**Job** - Job-specific permissions:
- **Build** - Trigger job builds
- **Cancel** - Stop running builds
- **Configure** - Modify job settings
- **Delete** - Remove jobs
- **Discover** - See job exists
- **Move** - Move jobs between folders
- **Read** - View job details
- **Update** - Update job metadata
- **Workspace** - Access workspace files

**SCM** - Source Control permissions:
- **Tag** - Create tags in version control

**Run** - Build execution permissions:
- **Delete** - Delete build records
- **Replay** - Replay pipeline builds
- **Update** - Modify build information

### Inheritance Strategies

**Inherit permissions from parent ACL**:
- ✅ Starts with global permissions
- ✅ Adds project-specific permissions
- ✅ Users need both levels to access
- Example: sam needs "Overall Read" + "Job Read" to see the job

**Do not inherit permissions**:
- ❌ Ignores global settings
- Only uses project-specific permissions
- More restrictive

**Inherit but block specific permissions**:
- Inherits most permissions
- Can block specific ones
- Advanced use case

## ⚠️ Common Errors and Solutions

### Error 1: Cannot see Matrix Authorization option ❌

**Symptom**: "Project-based Matrix Authorization Strategy" not in dropdown

**Cause**: Plugin not installed or Jenkins not restarted

**Solution**:
1. Go to **Manage Jenkins** → **Plugins**
2. Check **Installed plugins** tab
3. Verify "Matrix Authorization Strategy Plugin" is installed
4. If installed, restart Jenkins: **Manage Jenkins** → **Restart Safely**

### Error 2: Users can't login ❌

**Symptom**: sam or rohan get "Access Denied" error

**Cause**: No "Overall Read" permission granted

**Solution**:
1. Login as admin
2. **Manage Jenkins** → **Configure Global Security**
3. Find users in matrix
4. Check ✅ **Overall → Read** for both users
5. Save

### Error 3: Can't see "Packages" job ❌

**Symptom**: User logs in but doesn't see the job

**Causes**:
- No "Job Read" permission
- Project security not enabled
- Wrong inheritance strategy

**Solution**:
1. Verify project-based security is enabled on job
2. Check user has "Job Read" permission in project matrix
3. Verify "Inherit permissions from parent ACL" is selected

### Error 4: Cannot configure job ❌

**Symptom**: User sees job but no "Configure" option

**Cause**: No "Job Configure" permission

**Solution**:
1. Admin → Open "Packages" job → Configure
2. Find user in project security matrix
3. Check ✅ **Job → Configure**
4. Save

### Error 5: Cannot cancel builds ❌

**Symptom**: rohan can start builds but can't stop them

**Cause**: No "Job Cancel" permission

**Solution**:
1. Admin → "Packages" Configure
2. Find rohan in matrix
3. Check ✅ **Job → Cancel**
4. Save

### Error 6: Plugin installation stuck ❌

**Symptom**: Plugin downloads but doesn't install

**Solution**:
1. Wait 2-3 minutes
2. Check **Manage Jenkins** → **System Log** for errors
3. Restart Jenkins manually: **Manage Jenkins** → **Restart Safely**
4. Refresh browser page

## 🎓 Key Concepts Learned

1. **Matrix Authorization** - Fine-grained permission control
2. **Project-Based Security** - Different permissions per job
3. **Permission Inheritance** - Combining global and project permissions
4. **Least Privilege Principle** - Minimum necessary access
5. **User Management** - Controlling who can do what
6. **Permission Categories** - Overall, Job, SCM, Run, etc.
7. **Testing Access** - Verifying permissions work correctly

## 💡 Best Practices

### Security ✅

- ✅ Always use "Project-based Matrix Authorization"
- ✅ Grant minimum necessary permissions
- ✅ Test permissions with actual user accounts
- ✅ Document who has access to what
- ✅ Regular permission audits
- ✅ Remove permissions when users leave

### Permission Design 🎯

- **Junior Developers**: Build, Read
- **Senior Developers**: Build, Configure, Read, Cancel
- **Team Leads**: All job permissions
- **DevOps/Admins**: Global administrative access

### Production Recommendations 🏭

- Use groups instead of individual users (Role-Based Access)
- Integrate with LDAP/Active Directory
- Enable audit logging
- Regular security reviews
- Document permission structures
- Use approval workflows for sensitive jobs

## 📊 Permission Comparison

| Action | Sam Can Do? | Rohan Can Do? | Why Different? |
|--------|-------------|---------------|----------------|
| View job | ✅ | ✅ | Both have Read |
| Trigger build | ✅ | ✅ | Both have Build |
| Modify job | ✅ | ✅ | Both have Configure |
| Stop build | ❌ | ✅ | Only Rohan has Cancel |
| Update metadata | ❌ | ✅ | Only Rohan has Update |
| Tag in SCM | ❌ | ✅ | Only Rohan has Tag |

**Reason**: Rohan is likely a senior developer with more responsibilities.

## 🧹 Cleanup (If Needed)

**Remove user permissions**:
1. Open job → **Configure**
2. Find user in matrix
3. Click **Delete** (trash icon) next to username

**Disable project security**:
1. Open job → **Configure**
2. Uncheck **Enable project-based security**
3. Save

## ✅ Validation Checklist

- [ ] Matrix Authorization Strategy plugin installed
- [ ] Jenkins restarted after plugin installation
- [ ] Global security uses "Project-based Matrix Authorization Strategy"
- [ ] sam user has "Overall Read" permission
- [ ] rohan user has "Overall Read" permission
- [ ] "Packages" job has project-based security enabled
- [ ] Inheritance strategy set to "Inherit permissions from parent ACL"
- [ ] sam has Job: Build, Configure, Read
- [ ] rohan has Job: Build, Cancel, Configure, Read, Update
- [ ] rohan has SCM: Tag
- [ ] Tested login as sam - can access job
- [ ] Tested login as rohan - has more permissions than sam
- [ ] Admin still has full access
- [ ] Screenshots taken for verification
- [ ] No other jobs modified

## 🎉 Success Criteria

- Matrix Authorization Strategy plugin installed and active
- Global security configured with project-based authorization
- Both users (sam, rohan) can login to Jenkins
- Both users can see "Packages" job
- sam has correct 3 permissions (Build, Configure, Read)
- rohan has correct 6 permissions (Build, Cancel, Configure, Read, Update, Tag)
- Inheritance strategy correctly set
- Permissions verified by logging in as each user
- No modifications made to other existing jobs

## 📌 Important Notes

- **Do not modify other jobs** - Only configure "Packages" job
- **Inheritance strategy is critical** - Must use "Inherit permissions from parent ACL"
- **Overall Read is required** - Users can't login without it
- **Test before submitting** - Login as each user to verify
- **Take screenshots** - For proof of completion
- **Plugin restart** - Jenkins must restart after plugin installation
- **Case sensitive** - Username `sam` ≠ `Sam`
- **Password format** - Use exact passwords: `sam@pass12345` and `rohan@pass12345`

## 🔗 Additional Resources

- [Jenkins Security Documentation](https://www.jenkins.io/doc/book/security/)
- [Matrix Authorization Strategy Plugin](https://plugins.jenkins.io/matrix-auth/)
- [Managing Security](https://www.jenkins.io/doc/book/managing/security/)
- [Access Control](https://www.jenkins.io/doc/book/security/access-control/)

---

**Day 76 Complete! You've successfully configured project-based security in Jenkins! 🎊**