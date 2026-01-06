# Day 32: Git Rebase

## Task Overview
Rebase the feature branch onto master to incorporate latest changes while maintaining a linear history without merge commits.

**Requirements:**
- Rebase `feature` branch with `master` branch
- No data loss from feature branch
- No merge commits
- Push rebased changes
- Repository: `/usr/src/kodekloudrepos/ecommerce`

---

## 🔄 What is Git Rebase?

**Git Rebase = Move commits to a new base**

**Purpose:**
- Integrate changes from another branch
- Maintain linear history
- Avoid merge commits
- Keep clean commit log
- Replay commits on new base

**Analogy:**
```
Stack of papers (commits):

Master stack: 1, 2, 3
You add:      4, 5, 6 (your feature work)
Master gets:  7, 8 (new changes)

Merge would create:
1, 2, 3 → 4, 5, 6
       ↘      ↗
         7, 8
       (merge commit)

Rebase creates:
1, 2, 3, 7, 8, 4', 5', 6'
(linear history)
```

---

## 🔀 Rebase vs Merge

### Visual Comparison

**Before (Common History):**
```
      C1 ← C2 ← C3 (master)
       ↑
       └─ C4 ← C5 (feature)
```

**After Merge:**
```
      C1 ← C2 ← C3 ←────── M (merge commit)
       ↑          ↗
       └─ C4 ← C5
```

**After Rebase:**
```
      C1 ← C2 ← C3 ← C4' ← C5' (feature)
                   ↑
                 (master)
```

---
### Screenshot Placeholders

![alt text](Images/image-33.png)

---
![alt text](Images/image-33-2.png)

### Comparison Table

| Aspect | Rebase | Merge |
|--------|--------|-------|
| **History** | Linear (straight line) | Branching (shows splits) |
| **Commits** | Rewrites feature commits | Preserves all commits |
| **Merge Commit** | No merge commit | Creates merge commit |
| **Readability** | Clean, easy to follow | Shows actual development |
| **Safety** | Rewrites history ⚠️ | Preserves history ✅ |
| **Use When** | Feature branches, cleanup | Shared branches, releases |


---

## Server Information

| Server | Hostname | Username | Password |
|--------|----------|----------|----------|
| Storage Server | ststor01.stratos.xfusioncorp.com | natasha | Bl@kW |

**Repository Details:**
- Remote: `/opt/ecommerce.git`
- Local: `/usr/src/kodekloudrepos/ecommerce`
- Target: Rebase `feature` onto `master`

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

### Step 3: Verify Current State

```bash
# Check which branch you're on
git branch
```

**Example output:**
```
* feature
  master
```

**The `*` shows current branch**

---

```bash
# Check repository status
git status
```

**Expected:**
```
On branch feature
Your branch is up to date with 'origin/feature'.

nothing to commit, working tree clean
```

---

### Step 4: Fetch Latest Changes

```bash
git fetch origin
```

**Command explanation:**
- Fetches updates from **ALL** remote branches
- Does not modify local branches
- Downloads commits, files, refs
- Safe operation (no merge)

**Expected output:**
```
From /opt/ecommerce
   abc1234..def5678  master     -> origin/master
```

**What it does:**
```
Remote: C1 ← C2 ← C3 ← C7 ← C8
              ↑
Local:  C1 ← C2 ← C3
                   ↑
After fetch: Remote info downloaded
             Local unchanged
```

---

### Step 5: Checkout Feature Branch (If Not Already On It)

**This is CONDITIONAL - check `git branch` output from Step 3**

```bash
git checkout feature
```

**When to run:**
- If currently on `master` or another branch
- Skip if already on `feature` (indicated by `*`)

**Expected output:**
```
Switched to branch 'feature'
Your branch is up to date with 'origin/feature'.
```

---

### Step 6: Update Master Branch

#### Switch to Master

```bash
sudo git checkout master
```

**Expected:**
```
Switched to branch 'master'
Your branch is behind 'origin/master' by 2 commits.
```

---

#### Pull Latest Master

```bash
sudo git pull origin master
```

**Expected output:**
```
From /opt/ecommerce
 * branch            master     -> FETCH_HEAD
Updating abc1234..def5678
Fast-forward
 file1.txt | 10 ++++++++--
 file2.txt |  5 +++--
 2 files changed, 11 insertions(+), 4 deletions(-)
```

**What it does:**
- Fetches latest master commits
- Merges them into local master
- Ensures master is up to date

**Why important:**
- Rebase needs latest master state
- Prevents outdated base
- Ensures all changes included

---

### Step 7: Switch Back to Feature Branch

```bash
sudo git checkout feature
```

**Expected:**
```
Switched to branch 'feature'
Your branch is up to date with 'origin/feature'.
```

**Current state:**
```
master:  C1 ← C2 ← C3 ← C7 ← C8 (updated)
feature: C1 ← C2 ← C3 ← C4 ← C5 ← C6 (our work)
```

---

### Step 8: Perform Rebase

```bash
git rebase master
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `git rebase` | Rebase operation |
| `master` | New base branch |

**What it does:**
1. Finds common ancestor (C3)
2. Takes feature commits (C4, C5, C6)
3. Temporarily removes them
4. Updates feature to master tip (C8)
5. Replays feature commits on top (C4', C5', C6')

**Expected output (success):**
```
Successfully rebased and updated refs/heads/feature.
```

---

### Understanding Rebase Process

**Step-by-step visualization:**

**1. Before rebase:**
```
master:  C1 ← C2 ← C3 ← C7 ← C8
feature: C1 ← C2 ← C3 ← C4 ← C5 ← C6
                    ↑
                  Common
                  ancestor
```

**2. During rebase:**
```
master:  C1 ← C2 ← C3 ← C7 ← C8
                             ↓
                          Applying C4'
                             ↓
                          Applying C5'
                             ↓
                          Applying C6'
```

**3. After rebase:**
```
         C1 ← C2 ← C3 ← C7 ← C8 ← C4' ← C5' ← C6' (feature)
                        ↑
                    (master)
```

**Note:** C4', C5', C6' are new commits (different hashes) with same changes

---

### Handling Conflicts During Rebase

**If conflicts occur:**

```
CONFLICT (content): Merge conflict in file.txt
error: could not apply abc1234... Feature commit
Resolve all conflicts manually, mark them as resolved with
"git add/rm <conflicted_files>", then run "git rebase --continue".
You can instead skip this commit: run "git rebase --skip".
To abort and get back to the state before "git rebase", run "git rebase --abort".
Could not apply abc1234... Feature commit message
```

---

#### Conflict Resolution Steps

**1. Check conflicted files:**
```bash
git status
```

**Output:**
```
rebase in progress; onto def5678
You are currently rebasing branch 'feature' on 'def5678'.
  (fix conflicts and then run "git rebase --continue")

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   file.txt
```

---

**2. Edit conflicted files:**
```bash
vi file.txt
```

**Conflict markers:**
```
Normal content here
<<<<<<< HEAD
Content from master branch
=======
Content from feature branch
>>>>>>> abc1234 (Feature commit message)
More content
```

**Resolve by:**
- Keeping one version
- Combining both
- Writing new solution
- **Remove markers:** `<<<<<<<`, `=======`, `>>>>>>>`

---

**3. Stage resolved files:**
```bash
git add file.txt
```

---

**4. Continue rebase:**
```bash
git rebase --continue
```

**Expected:**
```
[detached HEAD abc9012] Feature commit message
 1 file changed, 5 insertions(+), 2 deletions(-)
Successfully rebased and updated refs/heads/feature.
```

---

**5. If multiple conflicts:**
- Repeat steps 2-4 for each conflicted commit
- Rebase progresses commit by commit
- May need multiple resolution cycles

---

#### Abort Rebase (If Needed)

**If things go wrong:**
```bash
git rebase --abort
```

**What it does:**
- Cancels rebase operation
- Returns to state before rebase
- Safe escape route

---

### Step 9: Verify Rebase Success

```bash
sudo git log --oneline --graph
```

**Expected output (linear history):**
```
* f9e8d7c (HEAD -> feature) Feature commit 3
* e8d7c6b Feature commit 2
* d7c6b5a Feature commit 1
* def5678 (origin/master, master) Master commit 2
* abc1234 Master commit 1
* 1234567 Initial commit
```

**Verify:**
- Linear history (no branching)
- Feature commits after master commits
- No merge commits
- All commits present

---

```bash
# Detailed log
git log --oneline --all --decorate --graph -10
```

---

### Step 10: Force Push Rebased Branch

**⚠️ WARNING: Force push rewrites remote history!**

```bash
sudo git push origin feature --force
```

**Or safer alternative:**
```bash
sudo git push origin feature --force-with-lease
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `git push` | Upload commits |
| `origin` | Remote name |
| `feature` | Branch name |
| `--force` | Overwrite remote |
| `--force-with-lease` | Safer force (checks for changes) |

**Expected output:**
```
Counting objects: 6, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 580 bytes | 580.00 KiB/s, done.
Total 6 (delta 2), reused 0 (delta 0)
To /opt/ecommerce.git
 + abc1234...f9e8d7c feature -> feature (forced update)
```

---

### Why Force Push is Required

**Problem:**
```
Remote feature: C3 ← C4 ← C5 ← C6
Local feature:  C3 ← C7 ← C8 ← C4' ← C5' ← C6'
```

**Issue:**
- Commit hashes changed (C4 → C4')
- Histories diverged
- Normal push rejected

**Solution:**
- Force push overwrites remote
- Remote matches local
- History rewritten

---

### --force vs --force-with-lease

| Flag | Behavior | Safety |
|------|----------|--------|
| `--force` | Always overwrites | Can lose others' work |
| `--force-with-lease` | Checks remote first | Fails if remote changed |

**Recommendation:** Use `--force-with-lease` when possible

---

### Step 11: Verify Final State

```bash
git status
```

**Expected:**
```
On branch feature
Your branch is up to date with 'origin/feature'.

nothing to commit, working tree clean
```

---

```bash
# Verify remote sync
git log origin/feature --oneline -5
```

**Should match local:**
```
f9e8d7c Feature commit 3
e8d7c6b Feature commit 2
d7c6b5a Feature commit 1
def5678 Master commit 2
abc1234 Master commit 1
```

**Rebase complete and pushed!**

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Navigate to repository
   ↓
3. Check current branch and status
   ↓
4. Fetch latest from remote (all branches)
   ↓
5. Checkout feature branch (if needed)
   ↓
6. Switch to master
   ↓
7. Pull latest master changes
   ↓
8. Switch back to feature
   ↓
9. Rebase feature onto master
   ↓
10. Resolve conflicts (if any)
   ↓
11. Verify linear history
   ↓
12. Force push to remote
   ↓
13. Verify synchronization
   ↓
Clean linear history achieved
```

---

## Verification Checklist

- [ ] SSH access successful
- [ ] Located in repository
- [ ] Checked current branch
- [ ] Fetched remote changes
- [ ] On feature branch
- [ ] Master updated to latest
- [ ] Switched to feature
- [ ] Rebase executed
- [ ] Conflicts resolved (if any)
- [ ] Linear history verified
- [ ] No merge commits
- [ ] All commits present
- [ ] Force pushed successfully
- [ ] Remote synchronized

---

## 🔗 Related Commands

```bash
# Rebase operations
git rebase master                  # Rebase onto master
git rebase -i master              # Interactive rebase
git rebase --continue             # Continue after conflict
git rebase --skip                 # Skip current commit
git rebase --abort                # Cancel rebase
git rebase --onto new old branch  # Advanced rebase

# Checking state
git branch                        # List branches
git status                        # Check status
git log --oneline --graph         # Visual history
git log --all --decorate --graph  # All branches visual

# Fetching and pulling
git fetch origin                  # Fetch all branches
git fetch origin master           # Fetch specific branch
git pull origin master            # Fetch and merge

# Force pushing
git push --force origin feature          # Force push
git push --force-with-lease origin feature  # Safer force
git push -f origin feature        # Short form

# Conflict resolution
git diff                          # See conflicts
git add <file>                    # Mark resolved
git rm <file>                     # Remove file
```

---

## 🛠️ Troubleshooting

### Issue: Rebase conflicts

**Already covered in Step 8 - see "Handling Conflicts During Rebase" section**

---

### Issue: Lost commits after rebase

**Don't panic!** Use reflog:

```bash
# Find lost commits
git reflog
```

**Output:**
```
f9e8d7c HEAD@{0}: rebase finished
abc1234 HEAD@{1}: rebase: Feature commit 1
def5678 HEAD@{2}: checkout: moving from feature to master
...
```

**Restore:**
```bash
# Go back to before rebase
git reset --hard HEAD@{2}

# Or cherry-pick lost commits
git cherry-pick <lost-commit-hash>
```

---

### Issue: Force push rejected

**Error:**
```
! [rejected]        feature -> feature (fetch first)
error: failed to push some refs
```

**Cause:**
- Someone else pushed to feature
- Remote has commits you don't have

**Solution:**
```bash
# Fetch and check
git fetch origin
git log origin/feature --oneline

# If you're sure, force push
git push --force origin feature

# Or safer
git push --force-with-lease origin feature
```

---

### Issue: Rebased wrong branch

**Solution:**
```bash
# Check reflog
git reflog

# Reset to before rebase
git reset --hard HEAD@{before-rebase-number}

# Start over on correct branch
git checkout correct-branch
git rebase master
```

---

## 💡 Best Practices

### 1. Never Rebase Public/Shared Branches

```
❌ Don't rebase:
- master
- main
- develop
- Any branch others are using

✅ Safe to rebase:
- Personal feature branches
- Local-only branches
- Branches you own
```

---

### 2. Rebase Before Merging

```bash
# Before creating PR
git checkout feature
git rebase master
git push --force-with-lease origin feature

# Then create PR with clean history
```

---

### 3. Interactive Rebase for Cleanup

```bash
git rebase -i master
```

**Options in interactive mode:**
- `pick` - Keep commit
- `squash` - Combine with previous
- `reword` - Change commit message
- `edit` - Modify commit
- `drop` - Remove commit

---

### 4. Communicate Force Pushes

**Before force pushing:**
```
🚨 TEAM ALERT:
About to force push feature branch
Reason: Rebasing onto latest master
Action: Please don't push to feature for 5 minutes
```

---

### 5. Use --force-with-lease

```bash
# Safer than --force
git push --force-with-lease origin feature

# Fails if remote changed
# Prevents overwriting others' work
```

---

## 📚 Rebase Scenarios

### Scenario 1: Feature Branch Rebase (This Task)

```bash
# Keep feature up to date with master
git checkout feature
git rebase master
git push --force-with-lease origin feature
```

---

### Scenario 2: Interactive Cleanup

```bash
# Clean up commits before PR
git rebase -i HEAD~5

# Squash, reorder, edit commits
# Create clean history
```

---

### Scenario 3: Sync Fork

```bash
# Update fork with upstream
git fetch upstream
git rebase upstream/master
git push --force-with-lease origin master
```

---

## 🎯 Rebase vs Merge Decision Guide

### Use Rebase When:

✅ Feature branch (personal)  
✅ Want clean linear history  
✅ Before creating PR  
✅ Local commits not pushed  
✅ Cleaning up history  

### Use Merge When:

✅ Shared/public branch  
✅ Want to preserve history  
✅ Multiple collaborators  
✅ Release branches  
✅ Need audit trail  

---

## 🔍 Advanced Rebase Techniques

### Rebase Onto Specific Commit

```bash
git rebase --onto new-base old-base branch
```

**Example:**
```bash
# Move feature from old-master to new-master
git rebase --onto new-master old-master feature
```

---

### Skip Commits During Rebase

```bash
# During rebase, if commit no longer needed
git rebase --skip
```

---

### Edit Commits During Rebase

```bash
git rebase -i master

# Mark commit as 'edit'
# Amend the commit
git commit --amend
# Continue
git rebase --continue
```

---

## 🎯 Key Takeaways

1. **Rebase = Linear history** without merge commits
2. **Never rebase public branches** - only personal feature branches
3. **Force push required** after rebase (history rewritten)
4. **Conflicts handled** commit-by-commit during rebase
5. **Use --force-with-lease** for safer force push
6. **Communicate with team** before force pushing
7. **Reflog is your friend** - can recover from mistakes
8. **Rebase before PR** - clean history for review

---

**Day 32 Complete!** 🔄✨

**Remember:** Rebase is powerful for clean history, but use it carefully on shared branches!