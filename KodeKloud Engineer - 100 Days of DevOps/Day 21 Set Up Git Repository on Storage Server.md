# Day 21: Set Up Git Repository on Storage Server

## Task Overview
Set up a Git repository on the Storage Server for the Nautilus development team's new application project.

**Requirements:**
- Install Git package using yum
- Create a bare repository at `/opt/blog.git`
- Use exact name specified

---

## What is Git?

**Git = Distributed version control system**

**Key Features:**
- Track code changes over time
- Collaborate with multiple developers
- Branch and merge code
- Revert to previous versions
- Distributed (every developer has full history)

**Common Use Cases:**
- Source code management
- Collaboration workflows
- Release management
- Code review process
- Deployment automation

---

##  Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| Storage Server | ststor01.stratos.xfusioncorp.com | - | natasha | Bl@kW |

**Repository Details:**
- Location: `/opt/blog.git`
- Type: Bare repository
- Purpose: Central repository for team collaboration

---

## 📝 Implementation Steps

### Step 1: Access Storage Server

```bash
ssh natasha@ststor01.stratos.xfusioncorp.com
# Password: Bl@kW
```

**First connection prompt:**
```
The authenticity of host 'ststor01...' can't be established.
Are you sure you want to continue connecting (yes/no)? yes
```

---

### Step 2: Check if Git is Installed

```bash
git --version
```

**Possible outcomes:**

#### Already Installed ✅
```
git version 2.43.0
```

**Action:** Skip to Step 4

---

#### Not Installed ❌
```
bash: git: command not found
```

**Action:** Proceed to Step 3

---

### Step 3: Install Git

```bash
sudo yum install git -y
```

**Command breakdown:**
- `sudo` - Run with administrator privileges
- `yum` - Package manager for RHEL/CentOS
- `install git` - Install Git package
- `-y` - Automatically answer yes to prompts

**What gets installed:**
- Git core binaries
- Git command-line tools
- Dependencies (perl, openssh, curl)

**Installation output example:**
```
Installed:
  git-2.43.0-1.el8.x86_64
  
Dependency Installed:
  perl-Git-2.43.0-1.el8.noarch
  ...
  
Complete!
```

---

### Step 4: Verify Git Installation

```bash
git --version
```

**Expected output:**
```
git version 2.43.0
```

✅ Git successfully installed

---

### Step 5: Navigate to /opt Directory

```bash
cd /opt
```

**Verify current location:**
```bash
pwd
```

**Expected output:**
```
/opt
```

---

### Step 6: Create Bare Git Repository

```bash
sudo git init --bare blog.git
```

**Command breakdown:**
- `sudo` - Root privileges (required for /opt)
- `git init` - Initialize new Git repository
- `--bare` - Create bare repository (no working directory)
- `blog.git` - Repository name (exact name required)

**Expected output:**
```
Initialized empty Git repository in /opt/blog.git/
```

---

### Step 7: Verify Repository Structure

```bash
cd /opt/blog.git
ls -la
```

**Expected contents (bare repository):**
```
drwxr-xr-x  7 root root  119 Dec 26 12:00 .
drwxr-xr-x  4 root root   32 Dec 26 12:00 ..
-rw-r--r--  1 root root   23 Dec 26 12:00 HEAD
drwxr-xr-x  2 root root    6 Dec 26 12:00 branches
-rw-r--r--  1 root root   66 Dec 26 12:00 config
-rw-r--r--  1 root root   73 Dec 26 12:00 description
drwxr-xr-x  2 root root 4096 Dec 26 12:00 hooks
drwxr-xr-x  2 root root   21 Dec 26 12:00 info
drwxr-xr-x  4 root root   30 Dec 26 12:00 objects
drwxr-xr-x  4 root root   31 Dec 26 12:00 refs
```

**Key files/directories:**

| Item | Purpose |
|------|---------|
| `HEAD` | Points to current branch |
| `config` | Repository configuration |
| `description` | Repository description |
| `hooks/` | Git hooks (scripts) |
| `objects/` | Git objects (commits, trees, blobs) |
| `refs/` | References (branches, tags) |

✅ **This is a bare repository!**

---

## 🔍 Understanding Bare vs Normal Repositories

### Normal Repository (Non-Bare)

**Structure:**
```
my-project/
├── .git/              ← Git metadata (hidden)
├── index.html         ← Working files
├── style.css          ← Working files
└── app.js             ← Working files
```

**Characteristics:**
- Has working directory
- Can edit files directly
- Used for development
- Located on developer machines

**Use case:**
```bash
git clone https://github.com/user/repo.git
cd repo
# Edit files here
git add .
git commit -m "Changes"
```

---

### Bare Repository

**Structure:**
```
my-project.git/
├── HEAD               ← No .git folder
├── config             ← Git data directly
├── objects/           ← Git internals
└── refs/              ← Branches/tags
```

**Characteristics:**
- No working directory
- Cannot edit files directly
- Used as central repository
- Located on servers

**Use case:**
```bash
# Server side
git init --bare project.git

# Developers push/pull
git push origin main
git pull origin main
```

---

### Visual Comparison

```
Developer Workflow:

Local (Normal Repo)          →  Remote (Bare Repo)
┌──────────────────┐            ┌─────────────────┐
│  Working Files   │            │  No Files       │
│  index.html      │   push     │  Only History   │
│  style.css       │  ──────→   │  & Metadata     │
│  app.js          │   pull     │                 │
│                  │  ←──────   │                 │
│  .git/ (hidden)  │            │  blog.git/      │
└──────────────────┘            └─────────────────┘
   Your Desk                       Filing Cabinet
```

---

### Analogy

| Type | Analogy | Purpose |
|------|---------|---------|
| **Normal Repo** | Your personal desk | Where you write and edit |
| **Bare Repo** | Office filing cabinet | Where everyone stores updates |

**Key Point:**
- Normal repo = Work on files
- Bare repo = Share and collaborate

---

## 🎯 Why Use Bare Repository?

### 1. Central Hub for Multiple Developers

```
Developer 1  ──┐
               ├──→  Bare Repo (blog.git)
Developer 2  ──┘
```

**Benefits:**
- Single source of truth
- Everyone pushes/pulls to same location
- Prevents conflicts

---

### 2. Prevent Working Directory Conflicts

**Problem without bare:**
```
Server has working files
Developer pushes changes
Server's files and Git state conflict
```

**Solution with bare:**
```
Server has no working files
Only Git history stored
No conflicts possible
```

---

### 3. Required for Remote Git

**All remote repositories are bare:**
- GitHub repositories
- GitLab repositories
- Bitbucket repositories
- Internal Git servers

---

### 4. Keeps History Safe

**Bare repository:**
- Pure Git data
- No accidental file edits
- Clean history
- Professional setup

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Check Git installation
   ↓
3. Install Git (if needed)
   ↓
4. Verify installation
   ↓
5. Navigate to /opt
   ↓
6. Create bare repository
   ↓
7. Verify repository structure
   ↓
✅ Central Git repository ready
```

---

## ✅ Verification Checklist

- [ ] SSH access to storage server successful
- [ ] Git installed and version checked
- [ ] Located in /opt directory
- [ ] Bare repository created at `/opt/blog.git`
- [ ] Repository contains Git internals (HEAD, objects, refs)
- [ ] No working directory files present
- [ ] Proper bare repository structure confirmed

---

## 🔗 Related Commands

```bash
# Git installation
git --version
sudo yum install git -y
sudo yum info git

# Repository creation
git init                    # Normal repository
git init --bare repo.git   # Bare repository

# Repository information
cd /opt/blog.git
cat HEAD
cat config
ls -la objects/
ls -la refs/

# File operations
cd /opt
ls -la blog.git/
pwd

# Permissions (if needed)
sudo chown -R natasha:natasha /opt/blog.git
sudo chmod -R 755 /opt/blog.git
```

---

## 🛠️ Troubleshooting

### Issue: Git not found after installation

**Solution:**
```bash
# Reload shell
exec bash

# Or logout and login again
exit
ssh natasha@ststor01.stratos.xfusioncorp.com
```

---

### Issue: Permission denied creating repository

**Error:**
```
fatal: could not create work tree dir 'blog.git': Permission denied
```

**Solution:**
```bash
# Use sudo
sudo git init --bare blog.git
```

---

### Issue: Wrong repository type created

**Check if bare:**
```bash
ls /opt/blog.git/
```

**If you see working files (index.html, etc.):**
```bash
# Remove and recreate
sudo rm -rf /opt/blog.git
sudo git init --bare blog.git
```

---

### Issue: Repository exists but wrong location

**Move repository:**
```bash
sudo mv /opt/blog /opt/blog.git
```

---

## 💡 Best Practices

### 1. Use Bare Repositories on Servers

```bash
# Server side (always bare)
sudo git init --bare /opt/repo.git

# Developer side (normal)
git clone user@server:/opt/repo.git
```

---

### 2. Set Proper Permissions

```bash
# Create group for developers
sudo groupadd developers

# Set ownership
sudo chown -R root:developers /opt/blog.git

# Set permissions
sudo chmod -R 775 /opt/blog.git
```

---

### 3. Add Repository Description

```bash
# Edit description file
sudo vi /opt/blog.git/description
```

**Add content:**
```
Blog application repository for Nautilus team
```

---

### 4. Configure Shared Repository

```bash
cd /opt/blog.git
sudo git config core.sharedRepository group
```

**What it does:**
- Makes repository group-writable
- Ensures proper permissions on new objects

---

### 5. Set Up Git Hooks (Optional)

```bash
cd /opt/blog.git/hooks

# Example: post-receive hook
sudo vi post-receive
```

**Hook content:**
```bash
#!/bin/bash
echo "Repository updated successfully"
```

**Make executable:**
```bash
sudo chmod +x post-receive
```

---

## 📚 Next Steps: Using the Repository

### For Developers

#### Clone the Repository

```bash
# From developer machine
git clone natasha@ststor01:/opt/blog.git
cd blog
```

---

#### Make First Commit

```bash
# Create a file
echo "# Blog Application" > README.md

# Stage and commit
git add README.md
git commit -m "Initial commit"

# Push to server
git push origin main
```

---

#### Check Remote

```bash
git remote -v
```

**Expected output:**
```
origin  natasha@ststor01:/opt/blog.git (fetch)
origin  natasha@ststor01:/opt/blog.git (push)
```

---

### Verify on Server

```bash
# On storage server
cd /opt/blog.git
git log --oneline
```

**Should show commit history**

---

## 🔍 Git Repository Internals

### Objects Directory

```bash
ls -R /opt/blog.git/objects/
```

**Contains:**
- **Blobs** - File contents
- **Trees** - Directory structures
- **Commits** - Commit objects
- **Tags** - Tag objects

---

### Refs Directory

```bash
ls -R /opt/blog.git/refs/
```

**Contains:**
```
refs/
├── heads/        ← Branches
│   └── main
└── tags/         ← Tags
```

---

### HEAD File

```bash
cat /opt/blog.git/HEAD
```

**Example output:**
```
ref: refs/heads/main
```

**Points to current branch**

---

## 📖 Common Git Workflows

### Centralized Workflow

```
Developer A                Developer B
    ↓                          ↓
    └───→ Central Bare Repo ←──┘
          (/opt/blog.git)
```

**Steps:**
1. Clone from central repo
2. Make changes locally
3. Push to central repo
4. Pull others' changes

---

### Feature Branch Workflow

```bash
# Create feature branch
git checkout -b feature/new-blog-post

# Make changes
git add .
git commit -m "Add new blog post"

# Push feature branch
git push origin feature/new-blog-post

# Merge to main (after review)
git checkout main
git merge feature/new-blog-post
git push origin main
```

---

## 🎯 Key Takeaways

1. **Bare repositories** are for servers (no working files)
2. **Normal repositories** are for developers (has working files)
3. **Git init --bare** creates central collaboration repository
4. **Exact names matter** - use specified name exactly
5. **Proper permissions** ensure team access
6. **Central repo** acts as single source of truth
7. **Developers push/pull** to collaborate

---

**Day 21 Complete!** 🔄✨