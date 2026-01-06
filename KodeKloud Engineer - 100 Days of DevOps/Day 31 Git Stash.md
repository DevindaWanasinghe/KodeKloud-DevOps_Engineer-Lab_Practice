# Day 31: Git Stash

## Task Overview
Restore specific stashed changes, commit them, and push to the remote repository.

**Requirements:**
- Repository: `/usr/src/kodekloudrepos/demo`
- Restore: `stash@{1}`
- Commit restored changes
- Push to origin

---

## 📦 What is Git Stash?

**Git Stash = Temporarily save uncommitted changes**

**Purpose:**
- Save work in progress
- Switch branches without committing
- Clean working directory
- Experiment without losing work
- Handle interruptions

**Stash Workflow:**
```
Working on feature
    ↓
Need to switch branches
    ↓
git stash (save changes)
    ↓
Switch branches & work
    ↓
Switch back
    ↓
git stash apply (restore changes)
    ↓
Continue working
```

---

## Understanding Stash Stack

**Stash = Stack data structure (LIFO - Last In, First Out)**

```
stash@{0}  ← Most recent stash (top)
stash@{1}  ← Second stash
stash@{2}  ← Third stash
stash@{3}  ← Oldest stash (bottom)
```

**Identifiers:**
- `stash@{0}` - Latest stash
- `stash@{1}` - Second latest (our target)
- `stash@{2}` - Third latest
- Can reference by number only

---

## Server Information

| Server | Hostname | Username | Password |
|--------|----------|----------|----------|
| Storage Server | ststor01.stratos.xfusioncorp.com | natasha | Bl@kW |

**Repository Details:**
- Location: `/usr/src/kodekloudrepos/demo`
- Target stash: `stash@{1}`
- Action: Restore, commit, push

---

## 📝 Implementation Steps

### Step 1: SSH to Storage Server

```bash
ssh natasha@ststor01.stratos.xfusioncorp.com
# Password: Bl@kW
```

**Expected prompt:**
```
[natasha@ststor01 ~]$
```

---

### Step 2: Navigate to Repository

```bash
cd /usr/src/kodekloudrepos/demo
```

**Verify location:**
```bash
pwd
```

**Expected:**
```
/usr/src/kodekloudrepos/demo
```

---

### Step 3: View Available Stashes

```bash
git stash list
```

**Example output:**
```
stash@{0}: WIP on master: abc1234 Latest commit
stash@{1}: WIP on feature: def5678 Feature work
stash@{2}: On master: Work in progress
```

**What it shows:**

| Identifier | Branch | Commit | Message |
|------------|--------|--------|---------|
| `stash@{0}` | master | abc1234 | Latest commit |
| `stash@{1}` | feature | def5678 | Feature work ← **Target** |
| `stash@{2}` | master | - | Work in progress |

**Verify:**
- ✅ `stash@{1}` exists
- ✅ Note which branch it's from
- ✅ Note the description

---

### Step 4: View Stash Contents (Optional but Recommended)

#### Summary View

```bash
sudo git stash show stash@{1}
```

**Example output:**
```
 file1.txt | 10 ++++++++--
 file2.txt |  5 +++--
 2 files changed, 11 insertions(+), 4 deletions(-)
```

**What it shows:**
- Files modified
- Number of changes
- Insertions (+) and deletions (-)

---

#### Detailed View (Patch)

```bash
sudo git stash show -p stash@{1}
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Root privileges if needed |
| `git stash show` | Display stash contents |
| `-p` | Patch format (detailed) |
| `stash@{1}` | Specific stash identifier |

**Example output:**
```
diff --git a/file1.txt b/file1.txt
index 1234567..abcdefg 100644
--- a/file1.txt
+++ b/file1.txt
@@ -1,3 +1,5 @@
 Original line 1
 Original line 2
+New line added
+Another new line
 Original line 3
```

**Screenshot placeholder:**

![alt text](Images/image-31.png)

---

### Understanding Diff Symbols

**Common Git diff symbols:**

| Symbol | Meaning | Example |
|--------|---------|---------|
| `+` | Line added | `+New content` |
| `-` | Line removed | `-Old content` |
| (space) | Line unchanged | ` Context line` |
| `@@` | Location marker | `@@ -1,3 +1,5 @@` |
| `---` | Original file | `--- a/file.txt` |
| `+++` | Modified file | `+++ b/file.txt` |

**Example interpretation:**
```
@@ -1,3 +1,5 @@
   ↑    ↑
   │    └─ New: Starting line 1, 5 lines total
   └────── Old: Starting line 1, 3 lines total

+ This line was added
- This line was removed
  This line is context (unchanged)
```

---

### Step 5: Restore the Stash

```bash
sudo git stash apply stash@{1}
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Root privileges if needed |
| `git stash apply` | Restore stashed changes |
| `stash@{1}` | Specific stash to restore |

**Expected output:**
```
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   file1.txt
        modified:   file2.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

---

### Stash Apply vs Pop

**Two ways to restore stash:**

#### Apply (Recommended)
```bash
git stash apply stash@{1}
```

**Characteristics:**
- ✅ Restores changes
- ✅ Keeps stash in list
- ✅ Can apply again if needed
- ✅ Safer approach

---

#### Pop (Removes Stash)
```bash
git stash pop stash@{1}
```

**Characteristics:**
- ⚠️ Restores changes
- ⚠️ Removes from stash list
- ⚠️ Cannot reapply
- ⚠️ Use with caution

**For this task: Use `apply` (safer)**

---

### Step 6: Check Repository Status

```bash
git status
```

**Expected output:**
```
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   file1.txt
        modified:   file2.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        newfile.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

**Verify:**
- ✅ Modified files shown
- ✅ New files shown (if any)
- ✅ Changes not staged yet
- ✅ Working directory has changes

---

### Step 7: Stage Changes

#### Stage All Changes

```bash
git add .
```

**Stages:**
- All modified files
- All new files
- All deletions

---

#### Stage Specific Files

```bash
git add file1.txt file2.txt
```

**Stages:**
- Only specified files
- More control
- Selective staging

---

#### Verify Staging

```bash
git status
```

**Expected after staging:**
```
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   file1.txt
        modified:   file2.txt
        new file:   newfile.txt
```

**Verify:**
- ✅ Files in "Changes to be committed"
- ✅ All intended files staged
- ✅ Ready for commit

---

### Step 8: Commit Changes

```bash
git commit -m "Restored changes from stash@{1}"
```

**Command breakdown:**
- `git commit` - Create commit
- `-m` - Message flag
- `"..."` - Commit message

**Expected output:**
```
[master abc1234] Restored changes from stash@{1}
 3 files changed, 15 insertions(+), 2 deletions(-)
 create mode 100644 newfile.txt
```

**Alternative: More descriptive message**
```bash
git commit -m "feat: Apply stashed feature changes

Restored stash@{1} containing:
- Updates to file1.txt
- Modifications to file2.txt
- Added newfile.txt

Changes include feature improvements from previous work."
```

---

### Step 9: Check Current Branch

**Before pushing, verify branch:**

```bash
git branch
```

**Example output:**
```
* master
  feature
  develop
```

**The `*` shows current branch**

---

**Or check branch in status:**
```bash
git status
```

**Shows:**
```
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
```

---

### Step 10: Push to Origin

```bash
git push origin master
```

**Replace `master` with your actual branch name if different**

**Common branch names:**
- `master` - Traditional main branch
- `main` - Modern main branch
- `develop` - Development branch

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `git push` | Upload commits |
| `origin` | Remote name |
| `master` | Branch name |

**Expected output:**
```
Counting objects: 5, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (5/5), 500 bytes | 500.00 KiB/s, done.
Total 5 (delta 2), reused 0 (delta 0)
To /opt/demo.git
   def5678..abc1234  master -> master
```

---

### Step 11: Verify Push Success

```bash
git log --oneline -5
```

**Expected output:**
```
abc1234 (HEAD -> master, origin/master) Restored changes from stash@{1}
def5678 Previous commit
ghi9012 Earlier commit
jkl3456 Initial commit
```

**Verify:**
- ✅ New commit visible
- ✅ `origin/master` points to new commit
- ✅ HEAD points to new commit
- ✅ Commit message correct

---

```bash
# Check remote status
git status
```

**Expected:**
```
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

✅ **Local and remote synchronized!**

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Navigate to repository
   ↓
3. List available stashes
   ↓
4. View stash@{1} contents (optional)
   ↓
5. Apply stash@{1} changes
   ↓
6. Check status
   ↓
7. Stage all changes (git add)
   ↓
8. Commit with message
   ↓
9. Verify current branch
   ↓
10. Push to origin
   ↓
11. Verify push success
   ↓
✅ Stashed changes restored and pushed
```

---

## 🔍 Understanding Stash Operations

### Creating Stashes

```bash
# Save current changes
git stash

# Save with message
git stash save "Work in progress on feature X"

# Include untracked files
git stash -u

# Include ignored files too
git stash -a
```

---

### Viewing Stashes

```bash
# List all stashes
git stash list

# Show summary
git stash show stash@{1}

# Show detailed diff
git stash show -p stash@{1}
```

---

### Applying Stashes

```bash
# Apply latest stash (stash@{0})
git stash apply

# Apply specific stash
git stash apply stash@{1}

# Pop (apply and remove)
git stash pop stash@{1}
```

---

### Managing Stashes

```bash
# Drop specific stash
git stash drop stash@{1}

# Clear all stashes
git stash clear

# Create branch from stash
git stash branch new-branch stash@{1}
```

---

## ✅ Verification Checklist

- [ ] SSH access successful
- [ ] Located in repository directory
- [ ] Listed all stashes
- [ ] Verified stash@{1} exists
- [ ] Viewed stash contents (optional)
- [ ] Applied stash@{1}
- [ ] Checked status showing changes
- [ ] Staged all changes
- [ ] Committed with descriptive message
- [ ] Verified current branch
- [ ] Pushed to correct remote branch
- [ ] Confirmed push successful
- [ ] Log shows new commit
- [ ] Remote and local synchronized

---

## 🔗 Related Commands

```bash
# Stash operations
git stash                          # Save changes
git stash save "message"          # Save with message
git stash -u                      # Include untracked
git stash list                    # List stashes
git stash show stash@{1}          # Show summary
git stash show -p stash@{1}       # Show details
git stash apply stash@{1}         # Apply stash
git stash pop stash@{1}           # Apply and remove
git stash drop stash@{1}          # Delete stash
git stash clear                   # Delete all stashes
git stash branch name stash@{1}   # Create branch

# Status and staging
git status                        # Check status
git add .                         # Stage all
git add file.txt                  # Stage specific
git diff                          # See unstaged changes
git diff --staged                 # See staged changes

# Commit and push
git commit -m "message"           # Commit
git branch                        # Show branches
git push origin master            # Push to remote
git log --oneline -5              # Recent commits
```

---

## 🛠️ Troubleshooting

### Issue: Stash conflicts during apply

**Error:**
```
Auto-merging file.txt
CONFLICT (content): Merge conflict in file.txt
```

**Cause:**
- File changed since stash created
- Conflicting modifications

**Solution:**
```bash
# 1. Check conflicted files
git status

# 2. Edit files to resolve
vi file.txt
# Remove <<<<<<, ======, >>>>>> markers

# 3. Stage resolved files
git add file.txt

# 4. Continue (no commit needed for apply)
git status  # Verify resolved
```

---

### Issue: Can't find stash@{1}

**Error:**
```
fatal: Needed a single revision
```

**Solution:**
```bash
# List all stashes
git stash list

# Use correct identifier
# If only stash@{0} exists:
git stash apply stash@{0}
```

---

### Issue: Nothing to apply

**Message:**
```
No stash entries found.
```

**Cause:**
- No stashes exist
- Already cleared

**Solution:**
```bash
# Check stash list
git stash list

# If empty, task may be complete
# Or stashes were cleared
```

---

### Issue: Permission denied

**Error:**
```
error: could not write to .git/refs/stash
```

**Solution:**
```bash
# Use sudo
sudo git stash apply stash@{1}

# Or fix permissions
sudo chown -R natasha:natasha /usr/src/kodekloudrepos/demo
```

---

## 💡 Best Practices

### 1. Use Descriptive Stash Messages

```bash
# Good
git stash save "WIP: User authentication feature"

# Bad
git stash
```

---

### 2. Keep Stash List Clean

```bash
# Regularly review stashes
git stash list

# Drop old stashes
git stash drop stash@{3}

# Or clear all
git stash clear
```

---

### 3. Use Apply Over Pop Initially

```bash
# Safer - keeps stash
git stash apply stash@{1}

# After verifying it works
git stash drop stash@{1}
```

---

### 4. Create Branch from Stash for Complex Work

```bash
# Instead of applying to current branch
git stash branch feature-branch stash@{1}

# Benefits:
# - Isolated work
# - Easy to test
# - Can merge later
```

---

### 5. Check What's in Stash Before Applying

```bash
# Always preview
git stash show -p stash@{1}

# Verify it's what you want
# Then apply
git stash apply stash@{1}
```

---

## 📚 Stash Scenarios

### Scenario 1: Quick Branch Switch

```bash
# Working on feature
# Need to switch to hotfix urgently

git stash save "Feature work in progress"
git checkout hotfix-branch
# Fix the bug
git commit -am "Fix critical bug"
git checkout feature-branch
git stash apply stash@{0}
# Continue feature work
```

---

### Scenario 2: Experiment Without Committing

```bash
# Try something experimental
# Make changes
git stash save "Experimental approach"

# Try different approach
# Make changes

# If first approach better:
git stash apply stash@{0}
```

---

### Scenario 3: Clean Working Directory for Pull

```bash
# Have local changes
# Need to pull latest

git stash save "Local work before pull"
git pull origin master
git stash apply stash@{0}
# Resolve any conflicts
git add .
git commit -m "Merge local work with remote"
```

---

## 🎯 Stash vs Other Approaches

### Stash vs Commit

| Aspect | Stash | Commit |
|--------|-------|--------|
| Permanence | Temporary | Permanent |
| History | Not in log | In log |
| Use case | WIP | Complete work |
| Undo | Easy | Requires revert/reset |

---

### Stash vs Branch

| Aspect | Stash | Branch |
|--------|-------|--------|
| Isolation | Same branch | Separate branch |
| Visibility | Hidden | Visible |
| Collaboration | Local only | Can push |
| Use case | Quick save | Long-term work |

---

### When to Use Each

**Use Stash:**
- ✅ Quick interruptions
- ✅ Temporary context switch
- ✅ Not ready to commit
- ✅ Local-only changes

**Use Commit:**
- ✅ Work is complete
- ✅ Want in history
- ✅ Ready to share
- ✅ Logical checkpoint

**Use Branch:**
- ✅ Parallel development
- ✅ Feature isolation
- ✅ Collaboration needed
- ✅ Long-term work

---

## 🔍 Advanced Stash Techniques

### Partial Stashing

```bash
# Stash only staged changes
git stash --keep-index

# Stash specific files
git stash push -m "Partial stash" file1.txt file2.txt
```

---

### Stash with Untracked Files

```bash
# Include untracked files
git stash -u

# Include ignored files too
git stash -a
```

---

### Inspect Stash Without Applying

```bash
# Create temporary branch to inspect
git stash branch temp-inspect stash@{1}

# Look around
# If not what you want
git checkout original-branch
git branch -D temp-inspect
```

---

## 🎯 Key Takeaways

1. **Stash = Temporary storage** for uncommitted changes
2. **stash@{1}** is second-most-recent stash
3. **Apply keeps stash** in list (safer than pop)
4. **Show -p** displays detailed changes
5. **Always check** what's in stash before applying
6. **Stage and commit** after applying
7. **Push to share** restored changes
8. **Use descriptive messages** when stashing

---

**Day 31 Complete!** 📦✨

**Remember:** Stash is for temporary storage. Don't rely on it long-term – commit your work when ready!