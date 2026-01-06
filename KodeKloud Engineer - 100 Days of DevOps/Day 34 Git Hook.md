# Day 34: Git Hook

## Task Overview
Set up a post-update hook in a Git repository that automatically creates a release tag with the current date whenever changes are pushed to the master branch.

**Requirements:**
- Merge `feature` branch into `master`
- Create post-update hook in remote repository
- Hook creates tag: `release-YYYY-MM-DD` (current date)
- Tag must be on master branch
- Push changes to trigger hook
- Verify tag creation

---

## 🪝 What are Git Hooks?

**Git Hooks = Scripts that run automatically on Git events**

**Purpose:**
- Automate workflows
- Enforce policies
- Trigger actions
- Validate commits
- Deploy code
- Create releases

**Hook Types:**

| Type | Location | Trigger | Use Case |
|------|----------|---------|----------|
| **Client-side** | Local `.git/hooks/` | Local operations | Pre-commit checks |
| **Server-side** | Remote `hooks/` | Push/receive | Post-update actions |

---

## Hook Locations

### Client-side Hooks
```
/usr/src/kodekloudrepos/games/.git/hooks/
├── pre-commit
├── pre-push
├── commit-msg
└── post-commit
```

**Run on:** Developer's machine

---

### Server-side Hooks (Our Task)
```
/opt/games.git/hooks/
├── pre-receive
├── update
└── post-update  ← We'll use this
```

**Run on:** Remote repository (server)

---

## Common Git Hooks

| Hook | When It Runs | Purpose |
|------|--------------|---------|
| `pre-commit` | Before commit | Linting, tests |
| `commit-msg` | After commit message | Validate message |
| `pre-push` | Before push | Run tests |
| `post-update` | After push received | Deploy, tag, notify |
| `pre-receive` | Before accepting push | Validate incoming |

---

## Server Information

| Server | Hostname | Username | Password |
|--------|----------|----------|----------|
| Storage Server | ststor01 | natasha | Bl@kW |

**Repository Details:**
- Remote (bare): `/opt/apps.git` (or `/opt/games.git`)
- Local (clone): `/usr/src/kodekloudrepos/games`
- Branches: `master`, `feature`
- Tag format: `release-YYYY-MM-DD`

---

## ⚠️ Common Mistake to Avoid

**ERROR:** "release tag was not created from the master branch"

**Wrong approach:**
```bash
# ❌ Creating tag manually in local repo
git tag release-2023-06-20
git push origin release-2023-06-20
```

**Correct approach:**
```bash
# ✅ Let hook create tag automatically
git push origin master
# Hook runs on server and creates tag
```

**Key points:**
1. Hook must be in **remote** repository (`/opt/games.git/hooks/`)
2. Hook must explicitly target **master** branch
3. Tag created **automatically** by push, not manually

---

## 📝 Implementation Steps

### Step 0: SSH to Storage Server

```bash
ssh natasha@ststor01
# Password: Bl@kW
```

**Expected prompt:**
```
[natasha@ststor01 ~]$
```

---

### Step 1: Create Post-Update Hook in Remote Repository

**CRITICAL: Hook goes in REMOTE repository, not local!**

#### Navigate to Remote Repository Hooks

```bash
cd /opt/games.git/hooks/
```

**Or if repository named differently:**
```bash
cd /opt/apps.git/hooks/
```

**Verify location:**
```bash
pwd
```

**Expected:**
```
/opt/games.git/hooks
```

---

#### Create Post-Update Hook Script

```bash
vi post-update
```

**Insert this script:**
```bash
#!/bin/bash

# Get current date in YYYY-MM-DD format
DATE=$(date +%Y-%m-%d)

# Create the tag specifically on the master branch
git tag release-$DATE master
```

**Script breakdown:**

| Line | Purpose |
|------|---------|
| `#!/bin/bash` | Shebang - specifies bash interpreter |
| `DATE=$(date +%Y-%m-%d)` | Get current date (2023-06-20) |
| `git tag release-$DATE master` | Create tag on master branch |

**Key:** `master` at end ensures tag is on master branch!

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

#### Make Hook Executable

**CRITICAL STEP - Hook won't run without this!**

```bash
chmod +x post-update
```

**Verify permissions:**
```bash
ls -la post-update
```

**Expected:**
```
-rwxr-xr-x 1 natasha natasha 123 Dec 26 12:00 post-update
```

**The `x` indicates executable!**

---

### Step 2: Navigate to Local Repository

```bash
cd /usr/src/kodekloudrepos/games
```

**Verify location:**
```bash
pwd
```

**Expected:**
```
/usr/src/kodekloudrepos/games
```

---

### Step 3: Configure Git Identity (Optional but Recommended)

```bash
git config user.email "natasha@xfusioncorp.com"
git config user.name "Natasha"
```

**Why needed:**
- Avoids warnings during merge
- Proper commit attribution
- Professional practice

**Verify configuration:**
```bash
git config --list | grep user
```

**Expected:**
```
user.email=natasha@xfusioncorp.com
user.name=Natasha
```

---

### Step 4: Check Current Branches

```bash
git branch
```

**Example output:**
```
  feature
* master
```

**Or:**
```bash
git branch -a
```

**Shows all branches including remote:**
```
* master
  feature
  remotes/origin/HEAD -> origin/master
  remotes/origin/feature
  remotes/origin/master
```

---

### Step 5: Merge Feature Branch into Master

#### Ensure on Master Branch

```bash
git checkout master
```

**Expected:**
```
Already on 'master'
Your branch is up to date with 'origin/master'.
```

---

#### Perform Merge

```bash
git merge feature
```

**Possible outcomes:**

**1. Fast-forward merge (no conflicts):**
```
Updating abc1234..def5678
Fast-forward
 file1.txt | 10 ++++++++--
 file2.txt |  5 +++--
 2 files changed, 11 insertions(+), 4 deletions(-)
```

**2. Merge commit (diverged histories):**
```
Merge made by the 'recursive' strategy.
 file1.txt | 10 ++++++++--
 file2.txt |  5 +++--
 2 files changed, 11 insertions(+), 4 deletions(-)
```

**3. Conflicts (requires resolution):**
```
Auto-merging file1.txt
CONFLICT (content): Merge conflict in file1.txt
Automatic merge failed; fix conflicts and then commit the result.
```

---

#### If Conflicts Occur

**1. Check conflicted files:**
```bash
git status
```

**2. Edit and resolve:**
```bash
vi file1.txt
# Remove conflict markers
# Keep desired content
```

**3. Stage resolved files:**
```bash
git add file1.txt
```

**4. Complete merge:**
```bash
git commit -m "Merge feature branch into master"
```

---

### Step 6: Verify Merge

```bash
git log --oneline -5
```

**Expected:**
```
def5678 (HEAD -> master) Merge feature into master
abc1234 (feature) Feature work
ghi9012 Master work
jkl3456 Initial commit
```

---

```bash
git status
```

**Expected:**
```
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

---

### Step 7: Push to Trigger Hook

**This is THE moment - the push triggers the hook!**

```bash
git push origin master
```

**Expected output:**
```
Counting objects: 5, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (5/5), 500 bytes | 500.00 KiB/s, done.
Total 5 (delta 2), reused 0 (delta 0)
To /opt/games.git
   abc1234..def5678  master -> master
```

**What happens:**
1. Local commits pushed to remote
2. Remote receives push
3. Post-update hook triggers automatically
4. Hook creates release tag on master
5. Tag stored in remote repository

---

### Understanding the Hook Execution

**Push sequence:**
```
1. git push origin master
   ↓
2. Server receives push
   ↓
3. Server updates master branch
   ↓
4. Server runs post-update hook
   ↓
5. Hook executes: git tag release-2023-06-20 master
   ↓
6. Tag created on master branch
   ↓
7. Push completes
```

---

### Step 8: Verify Tag Creation

#### Check Remote Tags

```bash
git ls-remote --tags origin
```

**Expected output:**
```
abc1234567890def  refs/tags/release-2023-06-20
```

**Or with current date:**
```
abc1234567890def  refs/tags/release-2023-12-26
```

**Verify:**
- Tag exists
- Format is `release-YYYY-MM-DD`
- Date is today's date

---

#### Fetch Tags to Local

```bash
git fetch --tags
```

**Expected:**
```
From /opt/games.git
 * [new tag]         release-2023-12-26 -> release-2023-12-26
```

---

#### List Local Tags

```bash
git tag
```

**Expected:**
```
release-2023-12-26
```

---

#### Show Tag Details

```bash
git show release-2023-12-26
```

**Expected:**
```
tag release-2023-12-26
Tagger: Git Hook <hook@server>
Date:   Thu Dec 26 12:00:00 2023 +0000

commit def5678901234567890abcdef (tag: release-2023-12-26, origin/master, master)
Merge: abc1234 def5678
Author: Natasha <natasha@xfusioncorp.com>
Date:   Thu Dec 26 12:00:00 2023 +0000

    Merge feature into master
```

**Verify:**
- Tag points to master branch commit
- Date is correct
- Tag is annotated (has metadata)

---

### Step 9: Final Verification

```bash
# Check branch and tag status
git log --oneline --decorate --all -5
```

**Expected:**
```
def5678 (HEAD -> master, tag: release-2023-12-26, origin/master) Merge feature
abc1234 (origin/feature, feature) Feature work
ghi9012 Master work
jkl3456 Initial commit
```

**Key points:**
- Tag appears on master commit
- Tag shown in log output
- Master and origin/master synchronized

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Navigate to remote repo hooks (/opt/games.git/hooks/)
   ↓
3. Create post-update hook script
   ↓
4. Make hook executable (chmod +x)
   ↓
5. Navigate to local repo
   ↓
6. Configure git identity (optional)
   ↓
7. Check branches
   ↓
8. Checkout master branch
   ↓
9. Merge feature branch
   ↓
10. Resolve conflicts (if any)
   ↓
11. Verify merge successful
   ↓
12. Push to origin master (triggers hook)
   ↓
13. Verify tag created remotely
   ↓
14. Fetch tags to local
   ↓
15. Verify tag details
   ↓
Hook working, tag created automatically
```

---

## ✅ Verification Checklist

- [ ] SSH access successful
- [ ] Hook created in remote repository (`/opt/games.git/hooks/`)
- [ ] Hook script contains date logic
- [ ] Hook explicitly targets master branch
- [ ] Hook is executable (`chmod +x`)
- [ ] Located in local repository
- [ ] Git identity configured
- [ ] On master branch
- [ ] Feature merged into master
- [ ] Conflicts resolved (if any)
- [ ] Pushed to origin master
- [ ] Tag visible in `git ls-remote --tags`
- [ ] Tag format: `release-YYYY-MM-DD`
- [ ] Date is current date
- [ ] Tag on master branch

---

## 🔗 Related Commands

```bash
# Hook management
cd /opt/games.git/hooks/
ls -la                          # List hooks
chmod +x hook-name              # Make executable
cat post-update                 # View hook content

# Branch operations
git branch                      # List local branches
git branch -a                   # List all branches
git checkout master             # Switch to master
git merge feature               # Merge feature

# Push operations
git push origin master          # Push to master
git push --all                  # Push all branches
git push --tags                 # Push all tags

# Tag operations
git tag                         # List local tags
git tag release-date            # Create lightweight tag
git tag -a release-date -m ""   # Create annotated tag
git ls-remote --tags origin     # List remote tags
git fetch --tags                # Fetch tags
git show tag-name               # Show tag details

# Verification
git log --oneline --decorate    # Show commits with tags
git log --oneline --graph --all # Visual history
git show-ref --tags             # Show tag references
```

---

## 🛠️ Troubleshooting

### Issue: Hook not executing

**Symptoms:**
- Push succeeds but no tag created
- No errors shown

**Causes and solutions:**

**1. Hook not executable**
```bash
cd /opt/games.git/hooks/
ls -la post-update
# If no 'x' in permissions:
chmod +x post-update
```

**2. Hook in wrong location**
```bash
# Wrong: /usr/src/kodekloudrepos/games/.git/hooks/
# Right: /opt/games.git/hooks/
```

**3. Syntax error in script**
```bash
cd /opt/games.git/hooks/
bash -n post-update  # Check syntax
```

---

### Issue: Tag not on master branch

**Error:**
```
release tag was not created from the master branch
```

**Cause:** Hook doesn't specify master branch

**Wrong script:**
```bash
git tag release-$DATE
# Creates tag on current ref, not master
```

**Correct script:**
```bash
git tag release-$DATE master
# Explicitly targets master
```

---

### Issue: Tag already exists

**Error:**
```
remote: error: cannot lock ref 'refs/tags/release-2023-12-26'
```

**Cause:** Tag already created earlier today

**Solutions:**

**Option 1: Delete and recreate**
```bash
cd /opt/games.git
git tag -d release-2023-12-26
# Push again to recreate
```

**Option 2: Update hook to check**
```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d)
TAG="release-$DATE"

# Check if tag exists
if ! git rev-parse $TAG >/dev/null 2>&1; then
    git tag $TAG master
fi
```

---

### Issue: Permission denied

**Error:**
```
Permission denied: /opt/games.git/hooks/post-update
```

**Solution:**
```bash
# Check ownership
ls -la /opt/games.git/hooks/

# Fix if needed
sudo chown natasha:natasha /opt/games.git/hooks/post-update
sudo chmod +x /opt/games.git/hooks/post-update
```

---

## 💡 Best Practices

### 1. Always Make Hooks Executable

```bash
# After creating any hook
chmod +x hook-name

# Verify
ls -la hook-name
# Should show: -rwxr-xr-x
```

---

### 2. Test Hooks Before Relying On Them

```bash
# Test hook manually
cd /opt/games.git
bash hooks/post-update

# Verify result
git tag
```

---

### 3. Add Error Handling

```bash
#!/bin/bash

DATE=$(date +%Y-%m-%d)
TAG="release-$DATE"

# Create tag with error handling
if git tag $TAG master 2>/dev/null; then
    echo "Created tag: $TAG"
else
    echo "Failed to create tag: $TAG" >&2
    exit 1
fi
```

---

### 4. Log Hook Execution

```bash
#!/bin/bash

LOG_FILE="/tmp/post-update.log"
DATE=$(date +%Y-%m-%d)

echo "$(date): Creating tag release-$DATE" >> $LOG_FILE
git tag release-$DATE master

if [ $? -eq 0 ]; then
    echo "$(date): Tag created successfully" >> $LOG_FILE
else
    echo "$(date): Tag creation failed" >> $LOG_FILE
fi
```

---

### 5. Avoid Modifying Permissions

**Task note:** "ensure the repository or existing directory permissions are not altered"

```bash
# Check current permissions first
ls -ld /opt/games.git
ls -la /opt/games.git/hooks/

# Only change what's needed (hook executable bit)
chmod +x /opt/games.git/hooks/post-update

# Don't change:
# - Directory ownership
# - Directory permissions
# - Other hooks' permissions
```

---

## 📚 Hook Examples

### Pre-commit: Prevent Large Files

```bash
#!/bin/bash

# Prevent commits of files larger than 10MB
MAX_SIZE=10485760  # 10MB in bytes

for file in $(git diff --cached --name-only); do
    size=$(wc -c < "$file" 2>/dev/null || echo 0)
    if [ $size -gt $MAX_SIZE ]; then
        echo "Error: $file exceeds 10MB"
        exit 1
    fi
done
```

---

### Pre-push: Run Tests

```bash
#!/bin/bash

echo "Running tests before push..."
npm test

if [ $? -ne 0 ]; then
    echo "Tests failed! Push aborted."
    exit 1
fi

echo "Tests passed! Proceeding with push."
```

---

### Post-receive: Deploy Code

```bash
#!/bin/bash

# Deploy to production after push
DEPLOY_DIR="/var/www/production"

git --work-tree=$DEPLOY_DIR --git-dir=/opt/repo.git checkout -f master

echo "Deployed to production"
```

---

## 🎯 Understanding Hook Flow

### Client-side Hook Flow
```
Developer works locally
    ↓
Pre-commit hook runs
    ↓
Commit created (if hook passes)
    ↓
Pre-push hook runs
    ↓
Push to remote (if hook passes)
```

---

### Server-side Hook Flow (Our Task)
```
Developer pushes
    ↓
Server receives push
    ↓
Pre-receive hook runs (optional)
    ↓
Update hook runs (optional)
    ↓
Changes applied to repository
    ↓
Post-update hook runs ← Our hook
    ↓
Tag created automatically
```

---

##  Advanced Hook Techniques

### Conditional Tag Creation

```bash
#!/bin/bash

DATE=$(date +%Y-%m-%d)
TAG="release-$DATE"
BRANCH="master"

# Only create tag if pushing to master
while read oldrev newrev refname; do
    if [ "$refname" = "refs/heads/$BRANCH" ]; then
        git tag $TAG $BRANCH
        echo "Created tag: $TAG on $BRANCH"
    fi
done
```

---

### Notification Hook

```bash
#!/bin/bash

DATE=$(date +%Y-%m-%d)
git tag release-$DATE master

# Send notification
echo "Release tag release-$DATE created" | \
    mail -s "New Release" team@example.com
```

---

### Version Increment Hook

```bash
#!/bin/bash

# Get last version tag
LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")

# Increment version
VERSION=$(echo $LAST_TAG | awk -F. '{$NF = $NF + 1;} 1' OFS=.)

# Create new version tag
git tag $VERSION master
echo "Created version tag: $VERSION"
```

---

## 🎯 Key Takeaways

1. **Hooks go in remote repository** for server-side hooks
2. **Must be executable** (`chmod +x`)
3. **Explicitly specify master** in tag command
4. **Let hook create tag** - don't create manually
5. **Push triggers hook** automatically
6. **Test hook** before relying on it
7. **Post-update runs after** push completes
8. **Verify with** `git ls-remote --tags`

---

**Day 34 Complete!** 🪝✨

**Remember:** Hooks automate Git workflows. Server-side hooks run on the remote repository when specific events occur!