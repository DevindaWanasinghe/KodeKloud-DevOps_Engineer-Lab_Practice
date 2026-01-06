# Day 24: Git Create Branches

## Task Overview
Create a new Git branch in an existing repository on the storage server for feature development.

**Requirements:**
- Access storage server
- Navigate to repository: `/usr/src/kodekloudrepos/ecommerce`
- Create new branch: `xfusioncorp_ecommerce`
- Base branch: `master`
- Verify branch creation

---

## 🌿 What are Git Branches?

**Branch = Independent line of development**

**Purpose:**
- Work on features without affecting main code
- Isolate changes until ready
- Enable parallel development
- Safe experimentation

**Common Branch Names:**
- `main`/`master` - Production code
- `develop` - Development integration
- `feature/login` - New features
- `bugfix/error` - Bug fixes
- `hotfix/security` - Urgent fixes

**Branch Workflow:**
```
main    ──●────●────●────●─────●
           │              ↑
           └─●─●─●────●───┘
         feature branch
```

---

## Server Information

| Server | IP Address | Username | Password |
|--------|----------|----------|----------|
| Storage Server | 172.16.238.15 | natasha | Bl@kW |

**Repository Details:**
- Location: `/usr/src/kodekloudrepos/ecommerce`
- Base branch: `master`
- New branch: `xfusioncorp_ecommerce`

---

## 📝 Implementation Steps

### Step 1: SSH to Storage Server

```bash
ssh natasha@172.16.238.15
# Password: Bl@kW
```

**Expected prompt:**
```
[natasha@ststor01 ~]$
```

---

### Step 2: Navigate to Repository

```bash
cd /usr/src/kodekloudrepos/ecommerce
```

**Verify location:**
```bash
pwd
```

**Expected output:**
```
/usr/src/kodekloudrepos/ecommerce
```

---

### Step 3: Fix Git "Unsafe Directory" Warning

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/ecommerce
```

**Why this is needed:**
If you get this error:
```
fatal: detected dubious ownership in repository at '/usr/src/kodekloudrepos/ecommerce'
```

**This means:**
- Git detected folder owned by different user
- Security feature to prevent malicious repos
- Git blocks all operations until approved

---

### Understanding the Command

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/ecommerce
```

**Component breakdown:**

| Component | Purpose |
|-----------|---------|
| `git` | Git command |
| `config` | Modify Git configuration |
| `--global` | Apply to all repos for this user |
| `--add` | Add new entry (don't replace) |
| `safe.directory` | List of trusted directories |
| `/usr/src/kodekloudrepos/ecommerce` | Directory to trust |

**What it does:**
1. Tells Git: "This directory is safe"
2. Adds path to trusted list
3. Allows Git commands in this directory
4. Saved in `~/.gitconfig`

**Alternative (if you own the folder):**
```bash
sudo chown -R natasha:natasha /usr/src/kodekloudrepos/ecommerce
```

---

### Step 4: Create New Branch

```bash
sudo git checkout -b xfusioncorp_ecommerce master
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Run with elevated privileges |
| `git checkout` | Switch branches |
| `-b` | Create new branch |
| `xfusioncorp_ecommerce` | New branch name |
| `master` | Base branch (source) |

**What it does:**
1. Creates new branch from `master`
2. Switches to new branch immediately
3. Working directory updated to new branch

**Expected output:**
```
Switched to a new branch 'xfusioncorp_ecommerce'
```

---

### Alternative: Without sudo

**If safe.directory configured correctly:**
```bash
git checkout -b xfusioncorp_ecommerce master
```

**Or two-step process:**
```bash
# Create branch
git branch xfusioncorp_ecommerce master

# Switch to branch
git checkout xfusioncorp_ecommerce
```

---

### Step 5: Verify Branch Creation

```bash
sudo git branch
```

**Expected output:**
```
* xfusioncorp_ecommerce
  master
```

**What the output means:**
- `*` - Current active branch
- `xfusioncorp_ecommerce` - New branch (active)
- `master` - Original branch

---

### Additional Verification

```bash
# Show current branch
git branch --show-current
```

**Expected output:**
```
xfusioncorp_ecommerce
```

---

```bash
# Show all branches with details
git branch -v
```

**Expected output:**
```
* xfusioncorp_ecommerce abc1234 Initial commit
  master               abc1234 Initial commit
```

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Navigate to repository
   ↓
3. Fix safe.directory warning (if needed)
   ↓
4. Create and checkout new branch
   ↓
5. Verify branch created
   ↓
6. Confirm current branch
   ↓
✅ Ready to work on new branch
```

---

## 🔍 Understanding Git Branches in Detail

### Branch Pointer

**Branches are just pointers to commits:**

```
master              → Commit C
xfusioncorp_ecommerce → Commit C (initially same)

After new commit on xfusioncorp_ecommerce:
master              → Commit C
xfusioncorp_ecommerce → Commit D (moved forward)
```

---

### Branch Creation Methods

#### Method 1: Create and Switch (Our Method)

```bash
git checkout -b new-branch base-branch
```

**Advantages:**
- One command
- Immediate switch
- Most common

---

#### Method 2: Two-Step Process

```bash
# Step 1: Create branch
git branch new-branch base-branch

# Step 2: Switch to branch
git checkout new-branch
```

**Advantages:**
- More explicit
- Can review before switching

---

#### Method 3: Modern Syntax

```bash
git switch -c new-branch base-branch
```

**Advantages:**
- Newer Git command
- Clearer intent
- Recommended for Git 2.23+

---

### HEAD Pointer

```bash
cat .git/HEAD
```

**Shows:**
```
ref: refs/heads/xfusioncorp_ecommerce
```

**Meaning:**
- HEAD points to current branch
- Commands operate on this branch
- Commits go to this branch

---

## 🎯 Common Branch Operations

### List Branches

```bash
# Local branches
git branch

# All branches (including remote)
git branch -a

# Remote branches only
git branch -r
```

---

### Switch Branches

```bash
# Old syntax
git checkout master

# New syntax
git switch master
```

---

### Delete Branch

```bash
# Safe delete (only if merged)
git branch -d branch-name

# Force delete
git branch -D branch-name
```

---

### Rename Branch

```bash
# Rename current branch
git branch -m new-name

# Rename specific branch
git branch -m old-name new-name
```

---

## ✅ Verification Checklist

- [ ] SSH access to storage server successful
- [ ] Located in correct repository directory
- [ ] Safe directory configured (if needed)
- [ ] New branch created successfully
- [ ] Branch based on correct source (master)
- [ ] Current branch is the new branch
- [ ] Old branch (master) still exists
- [ ] No permission errors

---

## 🔗 Related Commands

```bash
# Branch operations
git branch                          # List local branches
git branch -a                       # List all branches
git branch new-branch              # Create branch
git branch -d branch-name          # Delete branch
git branch -m new-name             # Rename current branch

# Switching branches
git checkout branch-name           # Switch branch (old)
git switch branch-name             # Switch branch (new)
git checkout -b new-branch         # Create and switch
git switch -c new-branch           # Create and switch (new)

# Branch information
git branch --show-current          # Show current branch
git branch -v                      # Verbose output
git log --oneline --graph --all    # Visual branch history

# Safe directory
git config --global --add safe.directory /path/to/repo
git config --global --list         # View all global config
git config --global --unset safe.directory  # Remove entry
```

---

## 🛠️ Troubleshooting

### Issue: Dubious ownership error

**Error:**
```
fatal: detected dubious ownership in repository at '/usr/src/kodekloudrepos/ecommerce'
```

**Solution 1: Add to safe directory**
```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/ecommerce
```

**Solution 2: Fix ownership**
```bash
sudo chown -R natasha:natasha /usr/src/kodekloudrepos/ecommerce
```

---

### Issue: Permission denied

**Error:**
```
error: could not lock config file .git/config: Permission denied
```

**Solution:**
```bash
# Use sudo for Git commands
sudo git checkout -b branch-name

# Or fix permissions
sudo chown -R natasha:natasha /usr/src/kodekloudrepos/ecommerce
```

---

### Issue: Branch already exists

**Error:**
```
fatal: A branch named 'xfusioncorp_ecommerce' already exists.
```

**Check:**
```bash
git branch
```

**Solutions:**
```bash
# Switch to existing branch
git checkout xfusioncorp_ecommerce

# Delete and recreate
git branch -D xfusioncorp_ecommerce
git checkout -b xfusioncorp_ecommerce master

# Use different name
git checkout -b xfusioncorp_ecommerce_v2 master
```

---

### Issue: Base branch doesn't exist

**Error:**
```
fatal: Not a valid object name: 'master'
```

**Check branches:**
```bash
git branch -a
```

**Solution:**
```bash
# Use correct branch name
git checkout -b new-branch main  # If main instead of master
```

---

## 💡 Best Practices

### 1. Descriptive Branch Names

```bash
# Good
git checkout -b feature/user-authentication
git checkout -b bugfix/login-error
git checkout -b hotfix/security-patch

# Avoid
git checkout -b new-branch
git checkout -b test
git checkout -b temp
```

---

### 2. Branch Naming Conventions

**Common patterns:**

| Pattern | Example | Purpose |
|---------|---------|---------|
| `feature/` | `feature/shopping-cart` | New features |
| `bugfix/` | `bugfix/payment-error` | Bug fixes |
| `hotfix/` | `hotfix/security-vuln` | Urgent fixes |
| `release/` | `release/v2.0` | Release branches |
| `dev/` | `dev/john-experiment` | Personal dev |

---

### 3. Keep Branches Up to Date

```bash
# Update from base branch regularly
git checkout xfusioncorp_ecommerce
git merge master

# Or rebase
git rebase master
```

---

### 4. Clean Up Old Branches

```bash
# List merged branches
git branch --merged

# Delete merged branches
git branch -d old-branch
```

---

### 5. Always Know Your Current Branch

```bash
# Check before making changes
git branch --show-current

# Or check status
git status
```

---

## 📚 Branch Workflows

### Feature Branch Workflow

```bash
# 1. Create feature branch
git checkout -b feature/new-feature master

# 2. Make changes
echo "new code" > feature.txt
git add feature.txt
git commit -m "Add new feature"

# 3. Push to remote
git push origin feature/new-feature

# 4. Create pull request (on GitHub/GitLab)
# 5. After approval, merge to master

# 6. Delete branch
git checkout master
git branch -d feature/new-feature
```

---

### Parallel Development

```bash
Developer A:                Developer B:
git checkout -b feature/a   git checkout -b feature/b
# Work on feature A         # Work on feature B
git commit                  git commit
git push                    git push

Both merge to master independently
```

---

## 🔍 Viewing Branch History

### Graph View

```bash
git log --oneline --graph --all --decorate
```

**Example output:**
```
* 3a2b1c4 (HEAD -> xfusioncorp_ecommerce) Add new feature
* 5f6e7d8 (master) Initial commit
```

---

### Branch Comparison

```bash
# See commits in branch but not in master
git log master..xfusioncorp_ecommerce

# See differences
git diff master..xfusioncorp_ecommerce
```

---

## 📖 Advanced Branch Operations

### Create Branch from Specific Commit

```bash
git branch new-branch abc1234
```

---

### Create Branch without Switching

```bash
git branch new-branch master
# Still on current branch
```

---

### Track Remote Branch

```bash
git checkout -b local-branch origin/remote-branch
```

---

## 🎯 Key Takeaways

1. **Branches enable parallel development** without affecting main code
2. **`git checkout -b`** creates and switches in one command
3. **Safe directory** warning protects against malicious repos
4. **Always verify** current branch before making changes
5. **Use descriptive names** for better collaboration
6. **Branches are lightweight** - create freely
7. **Base branch** determines starting point of new branch

---

**Day 24 Complete!** 🌿✨