# Day 30: Git Hard Reset

## Task Overview
Clean up a Git repository by resetting commit history to remove unwanted test commits, keeping only the essential commits.

**Requirements:**
- Keep only 2 commits: "initial commit" and "add data.txt file"
- Remove all test commits after these
- Force push changes to remote
- Repository: `/usr/src/kodekloudrepos/games`

---

## ⚠️ What is Git Reset --hard?

**Git Reset --hard = Move HEAD backward and discard all changes**

**Purpose:**
- Remove unwanted commits
- Clean up commit history
- Discard work completely
- Return to previous state

**Reset Types:**

| Type | HEAD | Index | Working Directory | Use Case |
|------|------|-------|-------------------|----------|
| `--soft` | Moves | Keeps | Keeps | Undo commit, keep changes |
| `--mixed` | Moves | Resets | Keeps | Unstage files |
| `--hard` | Moves | Resets | Resets | **Complete removal** |

---

## DANGER: When NOT to Use --hard

**NEVER use --hard if:**
- ❌ Commits already pushed and shared
- ❌ Other people are using the repository
- ❌ You're not sure what you're doing
- ❌ You want to keep any changes
- ❌ Working on public/shared branch

**Safe alternatives:**
- ✅ Use `git revert` for shared commits
- ✅ Use `git reset --soft` to keep changes
- ✅ Create backup branch first

---

## 🎯 Understanding the Task

### Current State (Before)
```
History has 12 commits:

initial commit              ← Keep 
add data.txt file          ← Keep 
Test Commit1               ← Remove 
Test Commit2               ← Remove 
Test Commit3               ← Remove 
...
Test Commit10              ← Remove  (HEAD)
```

### Desired State (After)
```
History has 2 commits:

initial commit              ← Kept ✅
add data.txt file          ← Kept ✅ (HEAD)
```

---

## Server Information

| Server | Hostname | Username | Password |
|--------|----------|----------|----------|
| Storage Server | ststor01.stratos.xfusioncorp.com | natasha | Bl@kW |

**Repository Details:**
- Location: `/usr/src/kodekloudrepos/games`
- Target commits: 2 (initial + add data.txt)
- Commits to remove: Test commits (10)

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

### Step 3: Check Current Commit History

```bash
git log --oneline
```

**Example output:**
```
f9e8d7c Test Commit10       ← HEAD (will be removed)
e8d7c6b Test Commit9        ← Remove
d7c6b5a Test Commit8        ← Remove
c6b5a4d Test Commit7        ← Remove
b5a4d3c Test Commit6        ← Remove
a4d3c2b Test Commit5        ← Remove
3c2b1a9 Test Commit4        ← Remove
2b1a987 Test Commit3        ← Remove
1a98765 Test Commit2        ← Remove
9876543 Test Commit1        ← Remove
1959080 add data.txt file   ← TARGET: Keep this
5d617f9 initial commit      ← Keep this
```

**Screenshot placeholder:**

![alt text](Images/image-30.png)

---

### Step 4: Identify Target Commit

**Find "add data.txt file" commit:**
- Look through `git log --oneline` output
- Find commit with message "add data.txt file"
- Note its hash (e.g., `1959080`)

**Alternative: Search for commit**
```bash
git log --oneline | grep "add data.txt file"
```

**Expected:**
```
1959080 add data.txt file
```

**This is your target hash!**

---

### Step 5: Create Backup (Safety Measure)

**IMPORTANT: Always create backup before --hard reset**

```bash
# Create backup branch
git branch backup-before-reset
```

**Or:**
```bash
# Tag current state
git tag backup-$(date +%Y%m%d) HEAD
```

**Verify backup:**
```bash
git branch
```

**Expected:**
```
  backup-before-reset
* master
```

---

### Step 6: Perform Hard Reset

```bash
git reset --hard 1959080
```

**Replace `1959080` with your actual commit hash**

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `git reset` | Move HEAD to different commit |
| `--hard` | Reset index AND working directory |
| `1959080` | Target commit hash |

**Expected output:**
```
HEAD is now at 1959080 add data.txt file
```

**What just happened:**
1. ✅ HEAD moved to "add data.txt file"
2. ✅ Index (staging area) reset
3. ✅ Working directory reset
4. ✅ All commits after 1959080 removed
5. ⚠️ Changes are GONE (not in history)

---

### Understanding Reset Process

**Before reset:**
```
HEAD → f9e8d7c (Test Commit10)
       e8d7c6b (Test Commit9)
       ...
       9876543 (Test Commit1)
       1959080 (add data.txt file)
       5d617f9 (initial commit)
```

**After reset:**
```
HEAD → 1959080 (add data.txt file)
       5d617f9 (initial commit)

Gone: All test commits deleted
```

---

### Step 7: Verify Reset Locally

```bash
git log --oneline
```

**Expected output (cleaned):**
```
1959080 add data.txt file   ← HEAD
5d617f9 initial commit
```

**Screenshot placeholder:**

![alt text](Images/image-30-1.png)

**Verification:**
- ✅ Only 2 commits visible
- ✅ "initial commit" present
- ✅ "add data.txt file" present
- ✅ No test commits
- ✅ HEAD points to "add data.txt file"

---

```bash
# Check working directory
git status
```

**Expected:**
```
On branch master
Your branch is behind 'origin/master' by 10 commits, and can be fast-forwarded.

nothing to commit, working tree clean
```

**Note:** Branch is "behind" because remote still has deleted commits

---

### Step 8: Force Push to Remote

**⚠️ WARNING: This rewrites remote history!**

```bash
git push -f origin master
```

**Or if branch is named `main`:**
```bash
git push -f origin main
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `git push` | Upload commits |
| `-f` or `--force` | Overwrite remote history |
| `origin` | Remote name |
| `master` | Branch name |

**Expected output:**
```
Total 0 (delta 0), reused 0 (delta 0)
To /opt/games.git
 + f9e8d7c...1959080 master -> master (forced update)
```

**What `-f` does:**
- Overwrites remote history
- Forces remote to match local
- Deletes commits on remote
- **Cannot be undone easily!**

---

### Step 9: Verify Remote Repository

```bash
git log --oneline
```

**Expected output:**
```
1959080 add data.txt file   ← HEAD
5d617f9 initial commit
```

**Check remote branch:**
```bash
git log origin/master --oneline
```

**Should match local:**
```
1959080 add data.txt file
5d617f9 initial commit
```

---

```bash
# Verify sync status
git status
```

**Expected:**
```
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

✅ **Local and remote are now synchronized!**

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Navigate to repository
   ↓
3. View commit history (git log)
   ↓
4. Identify target commit hash
   ↓
5. Create backup branch (safety)
   ↓
6. Reset to target commit (--hard)
   ↓
7. Verify local repository (2 commits)
   ↓
8. Force push to remote (-f)
   ↓
9. Verify remote repository
   ↓
10. Confirm synchronization
   ↓
✅ Clean repository with 2 commits
```

---

## 🔍 Understanding Reset Types

### Soft Reset (Keep Everything)

```bash
git reset --soft HEAD~3
```

**Result:**
```
HEAD moves back 3 commits
Staging area: Changes kept
Working directory: Changes kept
Use: Undo commits, keep work
```

---

### Mixed Reset (Default)

```bash
git reset HEAD~3
# Same as: git reset --mixed HEAD~3
```

**Result:**
```
HEAD moves back 3 commits
Staging area: Changes unstaged
Working directory: Changes kept
Use: Unstage files
```

---

### Hard Reset (Delete Everything)

```bash
git reset --hard HEAD~3
```

**Result:**
```
HEAD moves back 3 commits
Staging area: Changes deleted
Working directory: Changes deleted
Use: Complete removal ⚠️
```

---

## ✅ Verification Checklist

- [ ] SSH access successful
- [ ] Located in repository directory
- [ ] Viewed full commit history
- [ ] Identified target commit hash
- [ ] Created backup (branch or tag)
- [ ] Performed hard reset
- [ ] Local history shows 2 commits only
- [ ] "initial commit" present
- [ ] "add data.txt file" present
- [ ] No test commits visible
- [ ] Force pushed to remote
- [ ] Remote synchronized with local
- [ ] Working directory clean

---

## 🔗 Related Commands

```bash
# Reset commands
git reset --soft <commit>       # Keep changes in staging
git reset --mixed <commit>      # Keep changes unstaged
git reset --hard <commit>       # Delete all changes
git reset --hard HEAD           # Reset to current commit
git reset --hard HEAD~1         # Reset to previous commit
git reset --hard HEAD~3         # Reset 3 commits back
git reset --hard origin/master  # Match remote

# View history
git log --oneline               # Compact log
git log --oneline -n 10         # Last 10 commits
git log --graph --oneline       # Visual graph
git reflog                      # All HEAD movements

# Backup
git branch backup               # Create backup branch
git tag backup-YYYYMMDD         # Tag current state

# Force push
git push -f origin master       # Force push
git push --force origin master  # Same as -f
git push --force-with-lease     # Safer force push

# Recovery (if needed)
git reflog                      # Find lost commits
git reset --hard <lost-commit>  # Recover
git cherry-pick <commit>        # Restore specific commit
```

---

## 🛠️ Troubleshooting

### Issue: Can't force push (rejected)

**Error:**
```
! [rejected]        master -> master (non-fast-forward)
error: failed to push some refs
```

**Cause:**
- Remote has commits you don't have
- Someone else pushed

**Solution:**
```bash
# Verify you want to overwrite
git log origin/master --oneline

# Force push (if sure)
git push -f origin master
```

---

### Issue: Lost commits accidentally

**Panic mode!** 😱

**Recovery:**
```bash
# Find lost commits
git reflog

# Expected output:
# 1959080 HEAD@{0}: reset: moving to 1959080
# f9e8d7c HEAD@{1}: commit: Test Commit10
# ...

# Restore to before reset
git reset --hard HEAD@{1}
# Or
git reset --hard f9e8d7c
```

---

### Issue: Reset to wrong commit

**Solution:**
```bash
# Check reflog
git reflog

# Reset to correct commit
git reset --hard <correct-hash>

# Or use backup
git reset --hard backup-before-reset
```

---

### Issue: Working directory dirty

**Error:**
```
error: Your local changes to the following files would be overwritten by reset
```

**Solution:**
```bash
# Save changes
git stash

# Perform reset
git reset --hard <commit>

# Restore changes if needed
git stash pop
```

---

## 💡 Best Practices

### 1. Always Create Backup

```bash
# Before any hard reset
git branch backup-$(date +%Y%m%d-%H%M)
git reset --hard <commit>
```

---

### 2. Communicate with Team

**Before force push:**
```
🚨 ALERT TO TEAM:
About to force push to master
Reason: Cleaning test commits
Impact: History will change
Action: Please pull after push
```

---

### 3. Use Safer Alternatives When Possible

```bash
# Instead of reset, use revert
git revert <commit>

# Instead of force push, use --force-with-lease
git push --force-with-lease origin master
```

---

### 4. Verify Before Force Push

```bash
# Check what will be pushed
git log origin/master..master

# Check difference
git diff origin/master master
```

---

### 5. Document Why

```bash
# Create summary
echo "Reset to: add data.txt file
Reason: Remove test commits
Date: $(date)
By: $(git config user.name)" > RESET_LOG.txt

git add RESET_LOG.txt
git commit -m "Document history reset"
```

---

## 📚 Reset vs Revert vs Checkout

### Reset (Rewrite History)

```bash
git reset --hard HEAD~3
```

**Characteristics:**
- ⚠️ Changes history
- ⚠️ Requires force push
- ⚠️ Can lose work
- Use: Local cleanup

---

### Revert (Safe Undo)

```bash
git revert HEAD
```

**Characteristics:**
- ✅ Preserves history
- ✅ Creates new commit
- ✅ Safe for shared repos
- Use: Undo in production

---

### Checkout (View Only)

```bash
git checkout HEAD~3
```

**Characteristics:**
- ℹ️ Detached HEAD
- ℹ️ No history change
- ℹ️ Temporary
- Use: Inspection

---

## 🎯 When to Use Each

### Use Reset When:
- ✅ Local-only commits
- ✅ Private branch
- ✅ Cleaning up before push
- ✅ You're sure no one else has commits

### Use Revert When:
- ✅ Commits already pushed
- ✅ Shared repository
- ✅ Public branch
- ✅ Need audit trail

### Use Checkout When:
- ✅ Temporary inspection
- ✅ Testing old code
- ✅ No permanent change needed

---

## ⚠️ Warning Summary

**Before using `git reset --hard`:**

1.  **Backup your work** - Create branch/tag
2.  **Verify target commit** - Double-check hash
3.  **Check reflog** - Know how to recover
4.  **Communicate** - Tell team if shared repo
5.  **Test locally** - Verify before force push
6.  **Use -f carefully** - Understand implications
7.  **Document** - Record why you did it

---

## 🔄 Recovery Options

### If Reset Went Wrong

```bash
# Option 1: Use reflog
git reflog
git reset --hard HEAD@{1}

# Option 2: Use backup branch
git reset --hard backup-before-reset

# Option 3: Use backup tag
git reset --hard backup-20241226

# Option 4: Cherry-pick lost commits
git reflog
git cherry-pick <lost-commit>
```

---

## 📖 Real-World Scenarios

### Scenario 1: Clean Up Test Commits

```bash
# Before release, remove test commits
git log --oneline
git reset --hard <last-good-commit>
git push -f origin master
```

---

### Scenario 2: Undo Accidental Commits

```bash
# Committed to wrong branch
git reset --hard HEAD~1
git checkout correct-branch
git cherry-pick <commit>
```

---

### Scenario 3: Match Remote

```bash
# Local is messed up, match remote
git fetch origin
git reset --hard origin/master
```

---

## 🎯 Key Takeaways

1. **`--hard` deletes everything** - No recovery without reflog
2. **Always backup first** - Create branch or tag
3. **Force push required** - Use `-f` to update remote
4. **Communicate with team** - If shared repository
5. **Check reflog** - Your safety net
6. **Verify target commit** - Wrong hash = disaster
7. **Use alternatives** - Revert for shared repos
8. **Document changes** - Explain why history changed

---

## 📸 Screenshot Checklist

**Required screenshots:**

1. [ ] Initial git log showing all test commits
2. [ ] Identified target commit hash
3. [ ] After reset - git log showing only 2 commits
4. [ ] Force push output
5. [ ] Final verification of clean history

---

**Day 30 Complete!** ✨

**Remember:** `git reset --hard` is powerful but dangerous. Use with extreme caution, always backup, and communicate with your team!