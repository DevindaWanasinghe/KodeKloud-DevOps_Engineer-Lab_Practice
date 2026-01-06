# Day 25: Git Merge Branches

## Task Overview
Create a new branch, add a file, commit changes, merge back to master, and push all changes to the remote repository.

**Requirements:**
1. Create branch `xfusion` from `master`
2. Copy `/tmp/index.html` to repository
3. Add and commit the file in new branch
4. Merge branch back into `master`
5. Push both branches to remote (`origin`)

---

## What is Git Merge?

**Merge = Combine changes from different branches**

**Purpose:**
- Integrate feature work into main branch
- Combine parallel development efforts
- Maintain clean project history
- Enable collaborative development

**Merge Types:**
- **Fast-forward** - Linear history (no divergence)
- **Three-way merge** - Creates merge commit
- **Squash merge** - Combines all commits into one

**Merge Workflow:**
```
master    ──●────●─────────●─────●
             │              ↑
             └─●──●──●──────┘
           feature branch
         (merged back)
```

---

## Server Information

| Server | Hostname | Username | Password |
|--------|----------|----------|----------|
| Storage Server | ststor01.stratos.xfusioncorp.com | natasha | Bl@kW |

**Repository Details:**
- Remote: `/opt/ecommerce.git` (bare repo)
- Local: `/usr/src/kodekloudrepos/ecommerce`
- Base branch: `master`
- New branch: `xfusion`
- File to add: `/tmp/index.html`

---

## 📝 Implementation Steps

### Step 1: SSH to Storage Server

```bash
ssh natasha@ststor01.stratos.xfusioncorp.com
# Password: Bl@kW
```

---

### Step 2: Switch to Root User

```bash
sudo su -
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Run command with root privileges |
| `su` | Switch user (default: root) |
| `-` | Load full login environment |

**Why `-` (dash) is important:**

| With `-` | Without `-` |
|----------|-------------|
| Full root environment | Partial environment |
| Root's PATH loaded | User's PATH kept |
| Clean root session | Mixed settings |
| ✅ Recommended | ⚠️ May cause issues |

**Example differences:**
```bash
# Without dash
sudo su
echo $HOME    # Shows: /home/natasha

# With dash
sudo su -
echo $HOME    # Shows: /root
```

**Why needed:**
- Repository owned by root
- Prevents permission errors
- Ensures full access to Git operations

---

### Step 3: Navigate to Repository

```bash
cd /usr/src/kodekloudrepos/ecommerce
```

**Verify location:**
```bash
pwd
```

**Expected:**
```
/usr/src/kodekloudrepos/ecommerce
```

---

### Step 4: Configure Safe Directory

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/ecommerce
```

**Complete command explanation:**

#### 1. `git`
**Purpose:** Run Git command
- Git version control system
- Manages repository operations

#### 2. `config`
**Purpose:** Modify Git settings
- Local (repository-specific)
- Global (user-specific)
- System (all users)

#### 3. `--global`
**Purpose:** Apply to entire user
- Saved in `~/.gitconfig`
- Affects all repositories
- Not just current repo

#### 4. `--add`
**Purpose:** Add new entry
- Doesn't overwrite existing
- Allows multiple safe directories
- Appends to list

#### 5. `safe.directory`
**Purpose:** Security whitelist
- Trust specific directories
- Override ownership checks
- Prevent "dubious ownership" error

#### 6. `/usr/src/kodekloudrepos/ecommerce`
**Purpose:** Directory to trust
- Full path to repository
- Git will allow operations here
- Even if ownership differs

**Why needed:**
```
Problem:
- Repository owned by root
- User is natasha (or even root)
- Git blocks operations (security)

Solution:
- Add to safe.directory
- Git trusts this path
- Operations allowed
```

---

### Step 5: Update Master Branch

```bash
# Download latest from remote
git fetch origin

# Switch to master
git checkout master

# Update local master
git pull origin master
```

**Command purposes:**

| Command | What It Does | When Needed |
|---------|--------------|-------------|
| `git fetch origin` | Download commits (no merge) | Always safe |
| `git checkout master` | Switch to master branch | Change branches |
| `git pull origin master` | Fetch + merge remote changes | Sync with remote |

**Why this sequence:**
- Ensures working with latest code
- Prevents merge conflicts later
- Syncs local with remote
- Best practice before branching

---

### Step 6: Create New Branch

```bash
git checkout -b xfusion
```

**Command breakdown:**
- `git checkout` - Branch switching command
- `-b` - Create new branch
- `xfusion` - Branch name

**What it does:**
1. Creates `xfusion` branch from current branch (master)
2. Switches to new branch immediately
3. Working directory unchanged

**Expected output:**
```
Switched to a new branch 'xfusion'
```

**Verify:**
```bash
git branch
```

**Shows:**
```
  master
* xfusion
```

---

### Step 7: Copy File to Repository

```bash
cp /tmp/index.html .
```

**Command breakdown:**
- `cp` - Copy command
- `/tmp/index.html` - Source file
- `.` - Current directory (repository root)

**Verify file copied:**
```bash
ls -la index.html
```

**Expected:**
```
-rw-r--r-- 1 root root 1234 Dec 26 12:00 index.html
```

---

### Step 8: Stage and Commit File

#### Stage the File

```bash
git add index.html
```

**What it does:**
- Adds file to staging area
- Prepares for commit
- Tracks changes

**Verify staged:**
```bash
git status
```

**Expected:**
```
On branch xfusion
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   index.html
```

---

#### Commit the Changes

```bash
git commit -m "Add index.html file to xfusion branch"
```

**Command breakdown:**
- `git commit` - Save changes
- `-m` - Message flag
- `"..."` - Commit message

**Expected output:**
```
[xfusion abc1234] Add index.html file to xfusion branch
 1 file changed, 10 insertions(+)
 create mode 100644 index.html
```

---

### Step 9: Push New Branch to Remote

```bash
git push -u origin xfusion
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `git push` | Upload commits to remote |
| `-u` | Set upstream tracking |
| `origin` | Remote name |
| `xfusion` | Branch to push |

**What `-u` does:**
- Sets up tracking relationship
- Future `git push` works without arguments
- Links local branch to remote branch

**Expected output:**
```
Counting objects: 3, done.
Writing objects: 100% (3/3), 300 bytes | 300.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To /opt/ecommerce.git
 * [new branch]      xfusion -> xfusion
Branch 'xfusion' set up to track remote branch 'xfusion' from 'origin'.
```

---

### Step 10: Merge Branch into Master

#### Switch to Master

```bash
git checkout master
```

**Expected:**
```
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
```

---

#### Merge xfusion into Master

```bash
git merge xfusion
```

**Expected output (fast-forward):**
```
Updating abc1234..def5678
Fast-forward
 index.html | 10 ++++++++++
 1 file changed, 10 insertions(+)
 create mode 100644 index.html
```

**Or (merge commit):**
```
Merge made by the 'recursive' strategy.
 index.html | 10 ++++++++++
 1 file changed, 10 insertions(+)
 create mode 100644 index.html
```

---

#### Optional: Non-Fast-Forward Merge

```bash
git merge --no-ff xfusion
```

**What `--no-ff` does:**
- Creates merge commit even if fast-forward possible
- Preserves branch history
- Shows that merge occurred

**When to use:**
- Want explicit merge record
- Maintain branch history
- Standard for feature branches

---

### Step 11: Push Updated Master to Remote

```bash
git push origin master
```

**Expected output:**
```
Counting objects: 1, done.
Writing objects: 100% (1/1), 230 bytes | 230.00 KiB/s, done.
Total 1 (delta 0), reused 0 (delta 0)
To /opt/ecommerce.git
   abc1234..def5678  master -> master
```

**Verify both branches pushed:**
```bash
git branch -a
```

**Expected:**
```
* master
  xfusion
  remotes/origin/master
  remotes/origin/xfusion
```

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Switch to root (sudo su -)
   ↓
3. Navigate to repository
   ↓
4. Configure safe directory
   ↓
5. Update master from remote
   ↓
6. Create new branch (xfusion)
   ↓
7. Copy index.html to repo
   ↓
8. Stage file (git add)
   ↓
9. Commit file (git commit)
   ↓
10. Push xfusion to remote
   ↓
11. Switch to master
   ↓
12. Merge xfusion into master
   ↓
13. Push master to remote
   ↓
✅ Both branches updated on remote
```

---

## 🔍 Understanding Merge Types

### Fast-Forward Merge

**Scenario:**
```
master    ──●────●
             └─●──●  xfusion
```

**After merge:**
```
master    ──●────●──●──●
```

**Characteristics:**
- Linear history
- No merge commit
- Master simply moves forward
- Default when possible

---

### Three-Way Merge

**Scenario:**
```
master    ──●────●──●
             └─●──●  xfusion
```

**After merge:**
```
master    ──●────●──●──●
             └─●──●────┘
                    (merge commit)
```

**Characteristics:**
- Creates merge commit
- Preserves both histories
- Shows branch integration
- Required when branches diverged

---

### Comparison

| Type | History | Commit | Best For |
|------|---------|--------|----------|
| Fast-forward | Linear | No merge commit | Simple features |
| Three-way | Branched | Merge commit | Parallel work |
| --no-ff | Branched | Always merge commit | Documented merges |

---

## ✅ Verification Checklist

- [ ] SSH access successful
- [ ] Switched to root user
- [ ] Located in repository directory
- [ ] Safe directory configured
- [ ] Master branch updated from remote
- [ ] New branch created (xfusion)
- [ ] File copied to repository
- [ ] File staged (git add)
- [ ] Changes committed
- [ ] xfusion branch pushed to remote
- [ ] Switched back to master
- [ ] xfusion merged into master
- [ ] Master pushed to remote
- [ ] Both branches exist on remote

---

## 🔗 Related Commands

```bash
# Branch operations
git branch                      # List branches
git checkout branch-name        # Switch branch
git checkout -b new-branch      # Create and switch
git branch -d branch-name       # Delete branch

# Merge operations
git merge branch-name           # Merge branch
git merge --no-ff branch-name   # Force merge commit
git merge --abort               # Cancel merge
git merge --squash branch-name  # Squash commits

# Remote operations
git fetch origin                # Download changes
git pull origin master          # Fetch and merge
git push origin branch-name     # Push branch
git push -u origin branch-name  # Push and set upstream

# Status and history
git status                      # Working directory status
git log --oneline --graph       # Visual history
git branch -a                   # All branches
git remote -v                   # Show remotes

# Safe directory
git config --global --add safe.directory /path/to/repo
git config --global --list      # View all config
```

---

## 🛠️ Troubleshooting

### Issue: Permission denied

**Error:**
```
error: could not lock config file .git/config: Permission denied
```

**Solution:**
```bash
# Make sure you're root
sudo su -

# Or fix ownership
sudo chown -R root:root /usr/src/kodekloudrepos/ecommerce
```

---

### Issue: Merge conflicts

**Error:**
```
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

**Solution:**
```bash
# 1. Check conflicted files
git status

# 2. Edit files to resolve conflicts
vi index.html
# Remove conflict markers (<<<<, ====, >>>>)

# 3. Stage resolved files
git add index.html

# 4. Complete merge
git commit -m "Resolve merge conflicts"
```

---

### Issue: Already up to date

**Message:**
```
Already up to date.
```

**Meaning:**
- No new changes to merge
- Branch already incorporated
- Not an error

---

### Issue: Diverged branches

**Error:**
```
Your branch and 'origin/master' have diverged
```

**Solution:**
```bash
# Option 1: Merge remote changes
git pull origin master

# Option 2: Rebase
git pull --rebase origin master

# Then retry push
git push origin master
```

---

## 💡 Best Practices

### 1. Always Pull Before Creating Branch

```bash
git checkout master
git pull origin master
git checkout -b new-branch
```

**Why:**
- Start from latest code
- Avoid conflicts
- Ensure compatibility

---

### 2. Descriptive Commit Messages

```bash
# Good
git commit -m "Add index.html with homepage layout"

# Bad
git commit -m "Update file"
```

---

### 3. Test Before Merging

```bash
# On feature branch
git checkout xfusion
# Run tests
npm test

# Then merge
git checkout master
git merge xfusion
```

---

### 4. Keep Master Stable

```bash
# Never commit directly to master
# Always use feature branches
git checkout -b feature/new-work
# Make changes
git push origin feature/new-work
# Merge after review
```

---

### 5. Delete Merged Branches

```bash
# After successful merge
git branch -d xfusion           # Local
git push origin --delete xfusion  # Remote
```

---

## 📚 Merge Strategies

### Strategy 1: Feature Branch Workflow

```bash
# 1. Create feature
git checkout -b feature/login master

# 2. Develop
git add .
git commit -m "Implement login"

# 3. Push
git push origin feature/login

# 4. Merge
git checkout master
git merge feature/login
git push origin master
```

---

### Strategy 2: Rebase Before Merge

```bash
# Keep feature branch updated
git checkout feature/login
git rebase master

# Then merge (will be fast-forward)
git checkout master
git merge feature/login
```

---

### Strategy 3: Squash Merge

```bash
# Combine all commits into one
git checkout master
git merge --squash feature/login
git commit -m "Add login feature"
```

---

## 🎯 Key Takeaways

1. **Always work in branches** - Never commit directly to master
2. **Pull before branching** - Start with latest code
3. **Test before merging** - Ensure code works
4. **Push both branches** - Keep remote synchronized
5. **Use descriptive messages** - Document changes clearly
6. **Safe directory** - Required for permission issues
7. **`sudo su -`** - Full root environment needed
8. **Fast-forward vs merge commit** - Understand the difference

---

**Day 25 Complete!** 🔀✨