# Day 70: Configure Jenkins User Access 

## Task Overview
Configure Role-Based Access Control (RBAC) in Jenkins using Matrix Authorization Strategy.

**Requirements:**
- Create user: `yousuf` (password: ksH85UJjhb, full name: Yousuf)
- Install Matrix Authorization Strategy plugin
- Grant yousuf overall Read permission
- Remove Anonymous user permissions
- Grant yousuf Read permission on existing job
- Keep admin full permissions

---

## What Are We Doing and Why?

### What is RBAC? 

**RBAC = Role-Based Access Control**

```
Think of it like building access levels 

Without RBAC:
Everyone has master key 
Anyone can do anything ❌
Chaos! Delete, modify, break things

With RBAC:
Admin: Master key (all access)
Developer: Room key (limited access)
Visitor: Lobby only (read only)

Controlled access! ✅
```

---

### Why Restrict Access? 

```
Real-world scenario:

Developer needs to:
✅ View job status
✅ Check build results
✅ Read logs

Developer should NOT:
❌ Delete jobs
❌ Change server settings
❌ Modify security
❌ Install plugins

Protection from accidents and intentional harm!
```

---

### The Security Principle 

```
Least Privilege Principle:
Give users MINIMUM permissions needed

Example:
If Yousuf only needs to read build results
→ Give only Read permission
→ Nothing more!

Like: Hotel guest gets room key
Not: Master key to entire hotel!
```

---

## Permission Levels

```
Overall Permissions (Global):
├── Administer (admin only) - Full control
├── Read (yousuf) - View dashboard
├── Configure - Change settings
└── Delete - Remove items

Job Permissions (Project-specific):
├── Read (yousuf for job) - View job
├── Build - Run builds
├── Configure - Modify job
└── Delete - Remove job

We're giving yousuf:
✅ Overall: Read (see dashboard)
✅ Job: Read (view specific job)
❌ Everything else: NO
```

---

## Server Information

| Server | IP Address | Username | Password |
|--------|-----------|----------|----------|
| Jenkins | 172.16.238.19 | admin | Adm!n321 |

**New User to Create:**
| Username | Password | Full Name |
|----------|----------|-----------|
| yousuf | ksH85UJjhb | Yousuf |

---

## 📝 Implementation Steps

### Step 1: Login to Jenkins 

**Access Jenkins UI**

**Enter credentials:**
- Username: `admin`
- Password: `Adm!n321`

**Click:** `Sign in`

**Expected:** Jenkins Dashboard

---

### Step 2: Install Matrix Authorization Strategy Plugin 🔌

**Why needed:**
```
Default Jenkins: Simple security
Matrix Authorization: Granular control

Like:
Basic lock → Advanced keycard system
```

---

#### Navigate to Plugin Manager

**Click:** `Manage Jenkins` (left sidebar)

**Click:** `Plugins`

**Click:** `Available plugins` tab

---

#### Search and Install

**In search box, type:** `Matrix Authorization Strategy`

**Find plugin:** `Matrix Authorization Strategy Plugin`

**Check the box** 

**Click:** `Install without restart`

---

#### Restart Jenkins

**⚠️ CRITICAL:**

**Check box at bottom:** `Restart Jenkins when installation is complete and no jobs are running`

**Wait for restart:** 1-2 minutes ⏳

**Login page reappears**

**Login again:** admin / Adm!n321

---

### Step 3: Create User (Yousuf) 👤

#### Navigate to User Management

**Click:** `Manage Jenkins`

**Scroll down, click:** `Users` (or `Manage Users`)

**Expected:** User list (currently shows admin)

---

#### Create New User

**Click:** `Create User` (left sidebar)

**Fill in form:**

| Field | Value |
|-------|-------|
| Username | `yousuf` |
| Password | `ksH85UJjhb` |
| Confirm password | `ksH85UJjhb` |
| Full name | `Yousuf` |
| E-mail address | (optional) |

**⚠️ Username must be lowercase:** `yousuf`

**⚠️ Password is case-sensitive:** `ksH85UJjhb`

**Click:** `Create User`

**Expected:** User list now shows both admin and yousuf ✅

---

### Step 4: Configure Global Security 🔐

#### Navigate to Security Settings

**Click:** `Manage Jenkins`

**Click:** `Security` (or `Configure Global Security`)

**Expected:** Long security configuration page

---

#### Select Authorization Strategy

**Find:** `Authorization` section

**Select radio button:** `Project-based Matrix Authorization Strategy`

**Why this one:**
```
Project-based Matrix:
- Global permissions (overall)
- Per-project permissions (jobs)
- Fine-grained control ✅

Other options:
- Anyone can do anything ❌ (no security)
- Logged-in users can do anything ❌ (all or nothing)
```

---

#### Configure Admin User (Critical!)

**⚠️ DON'T LOCK YOURSELF OUT!**

**Click:** `Add user...` button

**Type:** `admin`

**Click:** `OK`

**In admin row:**

**Option 1:** Click checkbox in "Administer" column under "Overall"
- This automatically checks all boxes

**Option 2:** Click "Select all" icon (double checkmark)
- Usually on right side of row

**Verify:** All checkboxes in admin row checked ✅

**Why critical:**
```
If you don't give admin full permissions:
→ You lock yourself out! 🔒
→ Can't access settings anymore
→ Need server access to fix

Always secure admin first!
```

---

#### Add Yousuf User

**Click:** `Add user...` button again

**Type:** `yousuf`

**Click:** `OK`

**In yousuf row:**

**Find:** `Overall` column

**Check ONLY:** `Read` checkbox ✅

**Leave everything else UNCHECKED** ❌

**What this means:**
```
Yousuf can:
✅ Login
✅ See dashboard
✅ View Jenkins UI

Yousuf cannot:
❌ Create jobs
❌ Delete jobs
❌ Configure settings
❌ Manage users
❌ Install plugins
```

---

#### Remove Anonymous Access

**Find row:** `Anonymous`

**Uncheck ALL boxes** in that row ❌

**Why:**
```
Anonymous = Not logged in users
We don't want random people accessing Jenkins
Security best practice! 🔒
```

---

#### Save Configuration

**Scroll to bottom**

**Click:** `Save`

**Expected:** Settings saved, returns to Manage Jenkins

---

### Understanding Permission Matrix

```
         Overall    Job      Agent    SCM    Build
         Read Cfg   Read Cfg Read     Read   Build
admin    ✅✅✅   ✅✅✅  ✅✅    ✅✅   ✅
yousuf   ✅❌❌   (later) ❌❌    ❌❌   ❌
Anonymous ❌❌❌  ❌❌❌  ❌❌    ❌❌   ❌

Legend:
✅ = Allowed
❌ = Denied
Cfg = Configure
```

---

### Step 5: Configure Job-Level Permissions 🏗️

**Now configure specific job access**

---

#### Find Existing Job

**Return to Dashboard:** Click "Dashboard" or Jenkins logo

**Expected:** See existing job (e.g., "Helloworld")

**Click:** Job name (the blue link)

**Expected:** Job page

---

#### Open Job Configuration

**Click:** `Configure` (left sidebar)

**Expected:** Job configuration page

---

#### Enable Project-Based Security

**Find:** `General` section (top of page)

**Check box:** `Enable project-based security` ✅

**What appears:**
```
Permission matrix for THIS job
Initially empty
Add users here for job-specific permissions
```

---

#### Add Yousuf to Job

**Click:** `Add user or group...` button

**Type:** `yousuf`

**Click:** `OK`

**Expected:** Yousuf row appears in matrix

---

#### Set Job Permissions

**In yousuf row:**

**Find column:** `Job` (or `Item`)

**Check ONLY:** `Read` checkbox ✅

**⚠️ DO NOT CHECK:**
- ❌ Build
- ❌ Cancel
- ❌ Configure
- ❌ Delete
- ❌ Workspace
- ❌ SCM
- ❌ Agent

**Only Read!** 📖

**What this allows:**
```
Yousuf can:
✅ View job page
✅ See build history
✅ Read console output
✅ View workspace files

Yousuf cannot:
❌ Start builds
❌ Modify job config
❌ Delete job
❌ Change SCM settings
```

---

#### Save Job Configuration

**Scroll to bottom**

**Click:** `Save`

**Expected:** Returns to job page

---

## ✅ Verification Steps

### Test 1: Login as Yousuf 🧪

**Logout from admin:**
- Click username (top right)
- Click `Log out`

**Login as yousuf:**
- Username: `yousuf`
- Password: `ksH85UJjhb`
- Click `Sign in`

---

### Test 2: Check Dashboard Access 👀

**Expected:**
- ✅ Can see Jenkins dashboard
- ✅ Can see job (e.g., Helloworld)
- ❌ Cannot see "Manage Jenkins" in sidebar
- ❌ Limited menu options

**If you see Manage Jenkins:**
```
Problem: Too many permissions given
Fix: Check Step 4, only Read should be checked
```

---

### Test 3: Check Job Access 📊

**Click:** Job name

**Expected:**
- ✅ Can view job page
- ✅ Can see build history
- ✅ Can click build numbers
- ✅ Can read console output
- ❌ No "Build Now" button
- ❌ No "Configure" option
- ❌ No "Delete" option

**If you see Build Now:**
```
Problem: Build permission given
Fix: Check Step 5, only Read should be checked
```

---

### Test 4: Verify No Build Access 🚫

**Try to find:** `Build Now` button

**Expected:** Button NOT visible

**Try to access:** `/build` URL directly

**Expected:** "Access Denied" error

---

### Test 5: Login Back as Admin ✅

**Logout as yousuf**

**Login as admin:** admin / Adm!n321

**Verify:**
- ✅ Full access restored
- ✅ Manage Jenkins visible
- ✅ Can configure everything

---

## 📊 Complete Workflow

```
1. Login as admin
   ↓
2. Install Matrix Authorization plugin
   ↓
3. Restart Jenkins
   ↓
4. Login again as admin
   ↓
5. Create user: yousuf
   ↓
6. Configure Global Security
   ↓
7. Select Project-based Matrix
   ↓
8. Add admin (full permissions)
   ↓
9. Add yousuf (Overall Read only)
   ↓
10. Remove Anonymous permissions
   ↓
11. Save global security
   ↓
12. Open existing job
   ↓
13. Configure job
   ↓
14. Enable project-based security
   ↓
15. Add yousuf to job
   ↓
16. Give yousuf Read permission only
   ↓
17. Save job configuration
   ↓
18. Logout
   ↓
19. Test login as yousuf
   ↓
20. Verify limited access
   ↓
✅ User access configured!
```

---

## 🔗 Related Commands

```bash
# Check Jenkins users (from server)
cat /var/lib/jenkins/users/users.xml

# Restart Jenkins (if needed)
systemctl restart jenkins

# Check Jenkins security config
cat /var/lib/jenkins/config.xml | grep -A20 authorizationStrategy

# Backup security config
cp /var/lib/jenkins/config.xml /var/lib/jenkins/config.xml.backup
```

---

## 🛠️ Troubleshooting

### Issue: Locked Out (Can't Login as Admin)

**Cause:** Removed admin permissions

**Fix (from server):**
```bash
# SSH to Jenkins server
ssh root@jenkins

# Disable security temporarily
vi /var/lib/jenkins/config.xml

# Find: <useSecurity>true</useSecurity>
# Change to: <useSecurity>false</useSecurity>

# Restart Jenkins
systemctl restart jenkins

# Login without password
# Re-configure security properly
# Re-enable security
```

---

### Issue: Can't Find "Enable project-based security"

**Cause:** Not using Matrix Authorization Strategy

**Fix:**
1. Check Step 4 completed
2. Verify "Project-based Matrix" selected
3. Save global security settings
4. Refresh job configuration page

---

### Issue: Yousuf Sees Everything

**Cause:** Too many global permissions

**Check:**
1. Go to Manage Jenkins → Security
2. Find yousuf row
3. Should have ONLY "Overall Read" checked
4. All other boxes should be empty

---

### Issue: Yousuf Sees Nothing

**Cause:** Missing job-level permissions

**Fix:**
1. Go to job configuration
2. Check "Enable project-based security" is checked
3. Verify yousuf added to matrix
4. Verify Read permission checked

---

## 💡 Best Practices

### 1. Always Secure Admin First

```
✅ Good order:
1. Add admin user
2. Give admin full permissions
3. Then add other users

❌ Bad order:
1. Add other users first
2. Forget admin
3. Lock yourself out!
```

---

### 2. Follow Least Privilege

```
✅ Good - minimum needed:
yousuf: Overall Read, Job Read

❌ Bad - too much:
yousuf: Overall Administer
(Why give full admin??)
```

---

### 3. Remove Anonymous Access

```
✅ Good - security:
Anonymous: No permissions

❌ Bad - security risk:
Anonymous: Can read
(Anyone can access!)
```

---

### 4. Test User Access

```
✅ Good - verify:
Login as new user
Check what they see
Confirm restrictions work

❌ Bad - assume:
Create user
Don't test
Problems in production
```

---

## 🎯 Permission Matrix Reference

| Permission | Level | Purpose |
|-----------|-------|---------|
| **Overall** | | |
| Administer | Global | Full control |
| Read | Global | View dashboard |
| Configure | Global | Change settings |
| **Job** | | |
| Read | Per-job | View job details |
| Build | Per-job | Start builds |
| Configure | Per-job | Modify job |
| Delete | Per-job | Remove job |
| **Credentials** | | |
| Create | Global | Add credentials |
| View | Global | See credentials |

---

## 🎯 Key Takeaways

1. **RBAC** = Role-Based Access Control 🔐
2. **Matrix Authorization** = Granular permissions ✅
3. **Least Privilege** = Minimum needed access 🎯
4. **Overall Read** = View dashboard 👀
5. **Job Read** = View specific job 📖
6. **Admin first** = Don't lock yourself out! 🔑
7. **Test access** = Verify restrictions work ✅
8. **Remove Anonymous** = Security best practice 🛡️
9. **Project-based** = Per-job control 🏗️
10. **Documentation** = Capture screenshots 📸

---

**Day 70 Complete!** 🎉✨

**Remember:** Security is like a hotel - give admin the master key, developers room keys, and visitors lobby access only. Never give everyone full access!