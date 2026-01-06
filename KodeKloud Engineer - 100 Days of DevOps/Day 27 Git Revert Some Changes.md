# Day 27: Git Revert Some Changes

## Task Overview
Revert the latest commit in a Git repository to undo changes that caused issues, using Git's revert functionality.

**Requirements:**
- Revert HEAD (latest commit) to previous commit
- Use commit message: `"revert games"` (lowercase)
- Repository: `/usr/src/kodekloudrepos/games`
- Previous commit should be "initial commit"

---

## ⏮️ What is Git Revert?

**Revert = Create new commit that undoes previous commit**

**Key Differences:**

| Command | What It Does | History |
|---------|--------------|---------|
| `git revert` | Creates new commit undoing changes | Preserves history  |
| `git reset` | Moves HEAD pointer backward | Rewrites history  |
| `git checkout` | Switches branches/commits | Temporary |

**Why Revert vs Reset:**
```
Revert (Safe):
A → B → C → D (reverts C)
History intact, new commit undoes changes

Reset (Dangerous):
A → B → C
History rewritten, commits lost
```

**When to use Revert:**
- Commits already pushed to remote
- Shared repository
- Need to preserve history
- Production environments

**When to use Reset:**
- Local-only commits
- Private branch
- Want to rewrite history

---

## Server Information

| Server | Hostname | Username | Password |
|--------|----------|----------|----------|
| Storage Server | ststor01 | natasha | Bl@kW |

**Repository Details:**
- Location: `/usr/src/kodekloudrepos/games`
- Current state: Latest commit has issues
- Target: Revert to previous commit
- Commit message: `"revert games"`

---

## 📝 Implementation Steps

### Step 0: SSH to Storage Server

```bash
ssh natasha@ststor01
# Password: Bl@kW
```

---

### Step 1: Navigate to Repository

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

### Step 2: Configure Safe Directory

```bash
git config --global --add safe.directory /usr/src/kodekloudrepos/games
```

**Why needed:**
- Repository owned by root
- Git security blocks operations
- Must explicitly trust directory

---

### Step 3: Check Commit History

```bash
sudo git log --oneline -3
```

**Command breakdown:**
- `sudo` - Root privileges
- `git log` - Show commit history
- `--oneline` - Compact one-line format
- `-3` - Last 3 commits only

**Example output:**
```
49db17f add data.txt file        ← HEAD (latest, has issues)
d28b2bf initial commit           ← Previous (good state)
```

**Understanding output:**

| Column | Meaning |
|--------|---------|
| `49db17f` | Commit hash (short) |
| `add data.txt file` | Commit message |
| First line | Current HEAD |
| Second line | Previous commit |

---

### Step 4: Revert Latest Commit

```bash
sudo git revert HEAD --no-edit
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `sudo` | Root privileges |
| `git revert` | Undo commit |
| `HEAD` | Latest commit |
| `--no-edit` | Use default message |

**What it does:**
1. Creates new commit
2. Undoes changes from HEAD
3. Keeps history intact
4. Uses default revert message

**Expected output:**
```
[master 2519f54] Revert "add data.txt file"
 1 file changed, 10 deletions(-)
 delete mode 100644 data.txt
```

---

### Understanding Git Revert

**Before revert:**
```
A (initial) → B (add data.txt) ← HEAD
```

**After revert:**
```
A (initial) → B (add data.txt) → C (revert B) ← HEAD
```

**File state:**
- Commit B added data.txt
- Commit C removes data.txt
- Result: Same as commit A

---

### Step 5: Check for Untracked Files

```bash
git status
```

**Possible output:**
```
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        games.txt

nothing added to commit but untracked files present
```

**If untracked files exist, add them:**
```bash
sudo git add games.txt
```

---

### Step 6: Commit with Required Message

```bash
sudo git commit -m "revert games"
```

**Command breakdown:**
- `sudo` - Root privileges
- `git commit` - Create commit
- `-m` - Message flag
- `"revert games"` - Exact message (lowercase)

**Expected output:**
```
[master fb7fc1a] revert games
 1 file changed, 10 insertions(+)
 create mode 100644 games.txt
```

---

### Step 7: Verify Changes

#### Check Commit History

```bash
sudo git log --oneline -4
```

**Expected output:**
```
fb7fc1a revert games             ← New commit
2519f54 Revert "add data.txt file"  ← Automatic revert
49db17f add data.txt file        ← Problem commit
d28b2bf initial commit           ← Good state
```

**Verification points:**
- ✅ "revert games" message appears
- ✅ Revert commit exists
- ✅ HEAD points to new commit
- ✅ History preserved

---

#### Check Working Directory Status

```bash
sudo git status
```

**Expected output:**
```
On branch master
nothing to commit, working tree clean
```

---

### Step 8: Verify Repository Contents

```bash
ls -la
```

**Expected files:**
```
drwxr-xr-x  3 root root 4096 Dec 26 12:00 .
drwxr-xr-x  5 root root 4096 Dec 26 12:00 ..
drwxr-xr-x  8 root root 4096 Dec 26 12:00 .git
-rw-r--r--  1 root root  123 Dec 26 12:00 games.txt
-rw-r--r--  1 root root  456 Dec 26 12:00 info.txt
```

**Verify:**
- ✅ Required files present
- ✅ Problem files removed
- ✅ Repository in good state

---

## 📊 Complete Workflow

```
1. SSH to storage server
   ↓
2. Navigate to repository
   ↓
3. Configure safe directory
   ↓
4. Check commit history (git log)
   ↓
5. Identify problem commit (HEAD)
   ↓
6. Revert HEAD commit
   ↓
7. Check for untracked files
   ↓
8. Stage untracked files (if any)
   ↓
9. Commit with "revert games" message
   ↓
10. Verify commit history
   ↓
11. Verify working directory
   ↓
12. Check repository contents
   ↓
✅ Revert complete, history preserved
```

---

## 🔍 Understanding Revert vs Reset vs Checkout

### Git Revert (Safe)

```bash
git revert HEAD
```

**Result:**
```
A → B → C → D (undoes C)
```

**Characteristics:**
- ✅ Creates new commit
- ✅ Preserves history
- ✅ Safe for shared repos
- ✅ Can be pushed

---

### Git Reset (Dangerous)

```bash
git reset --hard HEAD~1
```

**Result:**
```
A → B
(C is gone)
```

**Characteristics:**
- ⚠️ Rewrites history
- ⚠️ Loses commits
- ⚠️ Not for pushed commits
- ⚠️ Can lose work

---

### Git Checkout (Temporary)

```bash
git checkout HEAD~1
```

**Result:**
```
A → B ← HEAD (detached)
     ↓
     C
```

**Characteristics:**
- ℹ️ Detached HEAD
- ℹ️ No permanent change
- ℹ️ For inspection only
- ℹ️ Switch back with checkout

---

## ✅ Verification Checklist

- [ ] SSH access to storage server
- [ ] Located in correct repository
- [ ] Safe directory configured
- [ ] Commit history checked
- [ ] Problem commit identified
- [ ] Revert command executed
- [ ] Untracked files checked
- [ ] Files staged (if needed)
- [ ] Committed with "revert games" message
- [ ] Commit appears in log
- [ ] Working directory clean
- [ ] Repository contents verified

---

## 🔗 Related Commands

```bash
# Revert operations
git revert HEAD                     # Revert latest commit
git revert HEAD~1                   # Revert second-to-last
git revert abc1234                  # Revert specific commit
git revert HEAD --no-edit           # Keep default message
git revert -m "message" HEAD        # Custom message
git revert --no-commit HEAD         # Don't commit yet
git revert --abort                  # Cancel revert

# View history
git log                             # Full history
git log --oneline                   # Compact view
git log --oneline -n 5              # Last 5 commits
git log --graph --oneline           # Visual graph
git show HEAD                       # Show latest commit

# Check status
git status                          # Working directory status
git diff HEAD~1                     # Compare with previous
git show abc1234                    # Show specific commit

# Reset (use carefully)
git reset --soft HEAD~1             # Undo commit, keep changes
git reset --hard HEAD~1             # Undo commit, discard changes
git reset --mixed HEAD~1            # Undo commit, unstage changes
```

---

## 🛠️ Troubleshooting

### Issue: Merge conflicts during revert

**Error:**
```
error: could not revert abc1234... add data.txt file
hint: after resolving the conflicts, mark the corrected paths
hint: with 'git add <paths>' or 'git rm <paths>'
```

**Solution:**
```bash
# 1. Check conflicted files
git status

# 2. Edit files to resolve conflicts
vi conflicted-file.txt
# Remove <<<<<<, ======, >>>>>> markers

# 3. Stage resolved files
git add conflicted-file.txt

# 4. Complete revert
git revert --continue
```

---

### Issue: Wrong commit reverted

**Check what was reverted:**
```bash
git show HEAD
```

**Undo the revert:**
```bash
# Revert the revert (restores original)
git revert HEAD
```

---

### Issue: Need to revert multiple commits

**Revert range:**
```bash
# Revert commits from HEAD to HEAD~3
git revert HEAD~3..HEAD

# Or one by one
git revert HEAD
git revert HEAD~1
git revert HEAD~2
```

---

### Issue: Revert without commit

**Stage revert without committing:**
```bash
git revert --no-commit HEAD

# Make additional changes
echo "extra" >> file.txt
git add file.txt

# Commit all together
git commit -m "revert games"
```

---

## 💡 Best Practices

### 1. Always Check Before Reverting

```bash
# Review what will be undone
git show HEAD

# Check affected files
git diff HEAD~1 HEAD
```

---

### 2. Use Descriptive Messages

```bash
# Good
git revert HEAD -m "Revert feature X - causes bug Y"

# Acceptable (task requirement)
git revert HEAD -m "revert games"

# Bad
git revert HEAD -m "undo"
```

---

### 3. Test After Revert

```bash
# After revert, test application
git revert HEAD
make test
./run-tests.sh
```

---

### 4. Communicate with Team

**Before reverting:**
- Notify team of revert
- Explain reason
- Coordinate timing

**After reverting:**
- Confirm revert successful
- Update issue tracker
- Document in commit message

---

### 5. Keep History Clean

```bash
# Instead of multiple reverts
git revert HEAD
git revert HEAD~1
git revert HEAD~2

# Consider squashing
git revert HEAD~2..HEAD
git commit --amend
```

---

## 📚 Revert Scenarios

### Scenario 1: Revert Last Commit

```bash
# Simple revert
git revert HEAD
```

**Use case:**
- Latest commit has bug
- Need to undo immediately
- Preserve history

---

### Scenario 2: Revert Specific Commit

```bash
# Find commit hash
git log --oneline

# Revert specific commit
git revert abc1234
```

**Use case:**
- Bug in older commit
- Later commits are good
- Selective undo

---

### Scenario 3: Revert Multiple Commits

```bash
# Revert range
git revert HEAD~3..HEAD

# Or individually
git revert HEAD
git revert HEAD~1
git revert HEAD~2
```

**Use case:**
- Multiple bad commits
- Feature removal
- Rollback entire change set

---

### Scenario 4: Revert Merge Commit

```bash
# Specify parent (-m 1 = first parent)
git revert -m 1 abc1234
```

**Use case:**
- Merged feature causes issues
- Keep merge in history
- Undo merge effects

---

## 🔍 Advanced Revert Options

### Interactive Revert

```bash
# Revert without automatic commit
git revert -n HEAD

# Make additional changes
vi file.txt
git add file.txt

# Commit when ready
git commit
```

---

### Revert with Edit

```bash
# Edit commit message
git revert HEAD
# Editor opens for message
```

---

### Revert Mainline

```bash
# For merge commits
git revert -m 1 merge-commit-hash
```

---

## 📖 Revert vs Alternatives

### When to Revert

✅ Commit already pushed  
✅ Shared repository  
✅ Need audit trail  
✅ Production environment  

### When to Reset

✅ Local only commits  
✅ Private branch  
✅ Want clean history  
✅ Development environment  

### When to Checkout

✅ Temporary inspection  
✅ Testing old code  
✅ No permanent change  
✅ Exploring history  

---

## 🎯 Key Takeaways

1. **Revert creates new commit** - History preserved
2. **Safe for shared repos** - Can push without issues
3. **`--no-edit` flag** - Uses default message
4. **Check history first** - Verify target commit
5. **Test after revert** - Ensure stability
6. **Communicate changes** - Team coordination
7. **Use sudo** - When repo owned by root
8. **Lowercase message** - Follow task requirements exactly

---

**Day 27 Complete!** ⏮️✨