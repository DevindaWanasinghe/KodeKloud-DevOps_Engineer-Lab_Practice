# Day 28: Git Cherry Pick

## Task Overview
Merge a specific commit from the `feature` branch into the `master` branch without merging the entire branch, using Git cherry-pick.

**Requirements:**
- Repository: `/usr/src/kodekloudrepos`
- Source branch: `feature`
- Target branch: `master`
- Specific commit: "Update info.txt"
- Push changes to remote

---

## 🍒 What is Git Cherry Pick?

**Cherry Pick = Select and apply specific commits to another branch**

**Purpose:**
- Apply specific commits without merging entire branch
- Port bug fixes to multiple branches
- Selective feature integration
- Emergency hotfixes

**Cherry Pick vs Merge:**

| Operation | What It Does | Use Case |
|-----------|--------------|----------|
| **Cherry Pick** | Copy specific commits | Selective changes |
| **Merge** | Combine all commits | Complete integration |

**Visual Comparison:**

### Merge (All Commits)
```
master    ──A────B────────────M
             │                ↑
             └─C──D──E────────┘
                feature
                (all merged)
```

### Cherry Pick (Specific Commit)
```
master    ──A────B────D'
             │        ↑
             └─C──D──E
                feature
           (only D cherry-picked)
```

---

## Server Information

| Server | Hostname | Username | Password |
|--------|----------|----------|----------|
| Storage Server | ststor01 | natasha | Bl@kW |

**Repository Details:**
- Location: `/usr/src/kodekloudrepos`
- Remote: `/opt/official.git`
- Branches: `master`, `feature`
- Target commit: "Update info.txt"

---

## 📝 Implementation Steps

### Step 1: SSH to Storage Server

```bash
ssh natasha@ststor01
# Password: Bl@kW
```

**Expected prompt:**
```
[natasha@ststor01 ~]$
```

---

### Step 2: Navigate to Repository

```bash
cd /usr/src/kodekloudrepos
```

**Verify location:**
```bash
pwd
```

**Expected:**
```
/usr/src/kodekloudrepos
```

---

### Step 3: Check Available Branches

```bash
git branch
```

**Expected output:**
```
  feature
* master
```

**What the output shows:**
- `*` indicates current branch
- Both `feature` and `master` branches exist
- Currently on `master` (or whichever has `*`)

---

### Step 4: Switch to Master Branch

```bash
git checkout master
```

**Expected output:**
```
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
```

**Why this step:**
- Cherry-pick applies to current branch
- Must be on target branch (master)
- Ensures commits go to correct location

**Verify:**
```bash
git branch
```

**Should show:**
```
  feature
* master
```

---

### Step 5: Find Target Commit Hash

```bash
git log feature --oneline
```

**Command breakdown:**
- `git log` - Show commit history
- `feature` - From feature branch
- `--oneline` - Compact format

**Example output:**
```
e7a2b9c Update info.txt         ← Target commit
d4f3c1e Add new feature
a1b2c3d Initial feature work
f9e8d7c Feature base
```

**Identify target:**
- Look for commit with message "Update info.txt"
- Note the hash (e.g., `e7a2b9c`)
- This is what we'll cherry-pick

---

### Alternative: Show Commit Details

```bash
git show e7a2b9c
```

**Expected output:**
```
commit e7a2b9c1234567890abcdef
Author: Developer <dev@example.com>
Date:   Thu Dec 26 12:00:00 2024

    Update info.txt

diff --git a/info.txt b/info.txt
index 1234567..abcdefg 100644
--- a/info.txt
+++ b/info.txt
@@ -1 +1,2 @@
 Original content
+Updated content
```

**Verify:**
- ✅ Correct commit message
- ✅ Expected file changes
- ✅ Right author/date

---

### Step 6: Cherry-Pick the Commit

```bash
git cherry-pick e7a2b9c
```

**Replace `e7a2b9c` with actual hash from Step 5**

**Expected output (success):**
```
[master abc1234] Update info.txt
 Date: Thu Dec 26 12:00:00 2024
 1 file changed, 1 insertion(+)
```

**What it does:**
1. Creates new commit on master
2. Applies changes from feature commit
3. Preserves commit message
4. Uses same file changes
5. Gets new commit hash

---

### Understanding Cherry-Pick Process

**Before cherry-pick:**
```
master:  A ← B ← HEAD

feature: A ← B ← C ← D (Update info.txt) ← E
```

**After cherry-pick:**
```
master:  A ← B ← D' (Update info.txt) ← HEAD

feature: A ← B ← C ← D (Update info.txt) ← E
                      (unchanged)
```

**Note:**
- `D'` is a new commit
- Same changes as `D`
- Different hash than `D`
- Both branches keep their commits

---

### Step 7: Verify Cherry-Pick Success

```bash
git log --oneline -5
```

**Command breakdown:**
- `git log` - Show history
- `--oneline` - Compact format
- `-5` - Last 5 commits

**Expected output:**
```
abc1234 Update info.txt         ← Cherry-picked commit
f9e8d7c Previous master commit
e6d5c4b Earlier commit
d3c2b1a Initial commit
```

**Verification points:**
- ✅ "Update info.txt" appears in master
- ✅ Commit has new hash
- ✅ Message preserved
- ✅ HEAD points to new commit

---

### Check File Changes

```bash
cat info.txt
```

**Or:**
```bash
git diff HEAD~1
```

**Verify:**
- ✅ File has expected changes
- ✅ Content matches feature branch
- ✅ No unexpected modifications

---

### Step 8: Push Changes to Remote

```bash
sudo git push origin master
```

**Command breakdown:**
- `sudo` - Root privileges (if needed)
- `git push` - Upload commits
- `origin` - Remote name
- `master` - Branch to push

**Expected output:**
```
Counting objects: 3, done.
Writing objects: 100% (3/3), 300 bytes | 300.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To /opt/official.git
   f9e8d7c..abc1234  master -> master
```

**What it does:**
- Uploads cherry-picked commit
- Updates remote master branch
- Makes changes available to team

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Navigate to repository
   ↓
3. Check available branches
   ↓
4. Switch to master branch
   ↓
5. Find target commit in feature branch
   ↓
6. Note commit hash
   ↓
7. Cherry-pick specific commit
   ↓
8. Verify commit in master
   ↓
9. Check file changes
   ↓
10. Push to remote
   ↓
✅ Specific commit merged to master
```

---

## 🔍 Cherry Pick Use Cases

### Use Case 1: Bug Fix

**Scenario:**
- Bug fix committed to feature branch
- Need fix in production immediately
- Don't want entire feature yet

**Solution:**
```bash
git checkout production
git cherry-pick bugfix-commit
git push origin production
```

---

### Use Case 2: Hotfix to Multiple Branches

**Scenario:**
- Security fix needed
- Apply to multiple release branches
- Same fix everywhere

**Solution:**
```bash
# Fix in main
git checkout main
git commit -m "Security fix"

# Apply to release branches
git checkout release-1.0
git cherry-pick security-fix-hash

git checkout release-2.0
git cherry-pick security-fix-hash
```

---

### Use Case 3: Selective Feature Integration

**Scenario:**
- Feature branch has many commits
- Only some are ready for master
- Rest still in development

**Solution:**
```bash
git checkout master
git cherry-pick ready-commit-1
git cherry-pick ready-commit-2
# Leave others in feature branch
```

---

## ✅ Verification Checklist

- [ ] SSH access to storage server
- [ ] Located in repository directory
- [ ] Both branches visible (master, feature)
- [ ] Switched to master branch
- [ ] Target commit identified in feature
- [ ] Commit hash noted
- [ ] Cherry-pick executed successfully
- [ ] Commit appears in master log
- [ ] File changes verified
- [ ] No conflicts occurred
- [ ] Changes pushed to remote
- [ ] Remote master updated

---

## 🔗 Related Commands

```bash
# Cherry pick operations
git cherry-pick <hash>              # Pick single commit
git cherry-pick <hash1> <hash2>     # Pick multiple commits
git cherry-pick <start>..<end>      # Pick range of commits
git cherry-pick --continue          # Continue after resolving conflicts
git cherry-pick --abort             # Cancel cherry-pick
git cherry-pick --skip              # Skip current commit
git cherry-pick -n <hash>           # Cherry-pick without commit
git cherry-pick -x <hash>           # Add source reference

# Finding commits
git log feature --oneline           # List feature commits
git log --grep="text"               # Search by message
git log --author="name"             # Search by author
git show <hash>                     # Show commit details

# Branch operations
git branch                          # List branches
git checkout master                 # Switch branch
git log --oneline -n 10             # Recent commits

# Verification
git log --oneline --graph           # Visual history
git diff HEAD~1                     # Compare with previous
git show HEAD                       # Show latest commit
```

---

## 🛠️ Troubleshooting

### Issue: Cherry-pick conflicts

**Error:**
```
error: could not apply abc1234... Update info.txt
hint: after resolving the conflicts, mark the corrected paths
hint: with 'git add <paths>' or 'git rm <paths>'
hint: and commit the result with 'git commit'
```

**Cause:**
- File changed in both branches
- Conflicting modifications
- Cannot automatically merge

**Solution:**
```bash
# 1. Check conflicted files
git status

# 2. Edit files to resolve conflicts
vi info.txt
# Remove <<<<<<, ======, >>>>>> markers

# 3. Stage resolved files
git add info.txt

# 4. Continue cherry-pick
git cherry-pick --continue
```

---

### Issue: Wrong commit hash

**Error:**
```
fatal: bad revision 'abc1234'
```

**Solution:**
```bash
# List commits again
git log feature --oneline

# Find correct hash
# Use exact hash from output
git cherry-pick <correct-hash>
```

---

### Issue: Already applied

**Message:**
```
The previous cherry-pick is now empty, possibly due to conflict resolution.
```

**Cause:**
- Changes already in master
- Duplicate commit

**Solution:**
```bash
# Skip this commit
git cherry-pick --skip

# Or abort entire operation
git cherry-pick --abort
```

---

### Issue: Permission denied on push

**Error:**
```
error: insufficient permission for adding an object to repository database
```

**Solution:**
```bash
# Use sudo
sudo git push origin master

# Or fix permissions
sudo chown -R natasha:natasha /usr/src/kodekloudrepos
```

---

## 💡 Best Practices

### 1. Always Verify Commit Before Picking

```bash
# Show full commit details
git show abc1234

# Check affected files
git show --name-only abc1234

# Review changes
git show --stat abc1234
```

---

### 2. Test After Cherry-Pick

```bash
# After cherry-pick
git cherry-pick abc1234

# Run tests
npm test
./run-tests.sh
```

---

### 3. Use -x for Traceability

```bash
git cherry-pick -x abc1234
```

**Adds reference in commit message:**
```
Update info.txt

(cherry picked from commit abc1234567890)
```

**Benefits:**
- Track original commit
- Audit trail
- Easier debugging

---

### 4. Document Why

```bash
# Add context
git cherry-pick abc1234
git commit --amend -m "Update info.txt

Cherry-picked from feature branch for urgent bug fix.
Original commit: abc1234"
```

---

### 5. Communicate with Team

**Before cherry-picking:**
- Notify team
- Explain reason
- Check for dependencies

**After cherry-picking:**
- Update documentation
- Notify stakeholders
- Update issue tracker

---

## 📚 Advanced Cherry-Pick Options

### Cherry-Pick Multiple Commits

```bash
# Pick multiple specific commits
git cherry-pick abc1234 def5678 ghi9012

# Pick range (excluding start)
git cherry-pick start-hash..end-hash

# Pick range (including start)
git cherry-pick start-hash^..end-hash
```

---

### Cherry-Pick Without Commit

```bash
# Stage changes without committing
git cherry-pick -n abc1234

# Make additional changes
echo "extra" >> file.txt
git add file.txt

# Commit everything together
git commit -m "Combined changes"
```

---

### Cherry-Pick with Edit

```bash
# Edit commit message
git cherry-pick -e abc1234

# Editor opens
# Modify message
# Save and exit
```

---

### Cherry-Pick Merge Commit

```bash
# Specify parent (1 = first parent, 2 = second parent)
git cherry-pick -m 1 merge-commit-hash
```

---

## 🎯 Cherry-Pick vs Alternatives

### When to Cherry-Pick

✅ Need specific commit only  
✅ Bug fix to multiple branches  
✅ Selective integration  
✅ Feature not ready to merge fully  

### When to Merge

✅ Integrate entire feature  
✅ Complete branch work  
✅ All commits needed  
✅ Standard workflow  

### When to Rebase

✅ Clean up commit history  
✅ Linear history desired  
✅ Before merging feature  
✅ Local-only commits  

---

## 📖 Cherry-Pick Scenarios

### Scenario 1: Emergency Fix

```bash
# Bug found in production
git checkout production

# Fix committed to develop
git log develop --grep="fix"

# Cherry-pick to production
git cherry-pick fix-commit-hash
git push origin production
```

---

### Scenario 2: Feature Preview

```bash
# Pick one feature for demo
git checkout demo-branch
git cherry-pick feature-commit
git push origin demo-branch
```

---

### Scenario 3: Backport Fix

```bash
# Fix in version 2.0
git checkout v2.0
git commit -m "Fix bug"

# Backport to version 1.0
git checkout v1.0
git cherry-pick bug-fix-hash
git push origin v1.0
```

---

## 🔍 Understanding Commit Hashes

### Short vs Long Hash

```bash
# Short hash (7 characters)
e7a2b9c

# Long hash (40 characters)
e7a2b9c1234567890abcdef1234567890abcdef
```

**Both work for cherry-pick:**
```bash
git cherry-pick e7a2b9c
git cherry-pick e7a2b9c1234567890abcdef1234567890abcdef
```

---

### Finding Hashes

```bash
# By message
git log --grep="Update info.txt"

# By author
git log --author="John"

# By file
git log --oneline -- info.txt

# Recent commits
git log --oneline -10
```

---

## 🎯 Key Takeaways

1. **Cherry-pick = Selective commit integration**
2. **Copy specific commits** without merging entire branch
3. **Creates new commit** with same changes
4. **Use for bug fixes** across multiple branches
5. **Verify before picking** - check commit contents
6. **Test after picking** - ensure nothing breaks
7. **Document why** - add context for team
8. **Push changes** to share with team

---

**Day 28 Complete!** 🍒✨