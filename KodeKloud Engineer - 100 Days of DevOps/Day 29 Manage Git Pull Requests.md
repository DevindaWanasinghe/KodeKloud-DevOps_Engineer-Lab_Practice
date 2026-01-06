# Day 29: Manage Git Pull Requests

## Task Overview
Create and manage a Pull Request (PR) workflow using Gitea, including code review and approval process before merging into the master branch.

**Scenario:**
- Max wrote a story: "The Fox and Grapes 🦊🍇"
- Story pushed to branch: `story/fox-and-grapes`
- Need to merge to `master` through PR
- Tom will review and approve

**Why Pull Requests:**
- Prevent direct pushes to master
- Enable code review
- Maintain code quality
- Track changes and discussions
- Collaborative workflow

---

## 🔄 What is a Pull Request?

**Pull Request (PR) = Proposal to merge changes from one branch to another**

**Purpose:**
- Request code review
- Discuss changes
- Run automated tests
- Approve before merging
- Maintain quality control

**PR Workflow:**
```
Developer → Feature Branch → Create PR → Review → Approve → Merge → Master
```

**Benefits:**
- ✅ Code review before merge
- ✅ Discussion and feedback
- ✅ Quality assurance
- ✅ Knowledge sharing
- ✅ Audit trail

---

## Server and User Information

| Server | Hostname | IP Address |
|--------|----------|------------|
| Storage Server | ststor01.stratos.xfusioncorp.com | 172.16.238.15 |

| User | Password | Role |
|------|----------|------|
| max | Max_pass123 | Author (Story writer) |
| tom | Tom_pass123 | Reviewer (Code reviewer) |

**Repository Details:**
- Location: Max's home directory on storage server
- Source branch: `story/fox-and-grapes`
- Target branch: `master`
- Story: "The Fox and Grapes"

---

## 📝 Part 1: Verify Repository (CLI)

### Step 1: SSH to Storage Server

```bash
ssh max@ststor01.stratos.xfusioncorp.com
# Password: Max_pass123
```

**Or using IP:**
```bash
ssh max@172.16.238.15
# Password: Max_pass123
```

**Expected prompt:**
```
[max@ststor01 ~]$
```

---

### Step 2: Locate Repository

```bash
# Check current directory
pwd
```

**Expected:**
```
/home/max
```

```bash
# List contents
ls -la
```

**Look for:**
- Git repository directory
- `.git` folder presence
- Repository files

```bash
# Navigate to repository
cd <repository-name>
```

---

### Step 3: Verify Branches

```bash
# Show current branch
git branch
```

**Expected output:**
```
* story/fox-and-grapes
  master
```

---

```bash
# Show all branches (including remote)
git branch -a
```

**Expected output:**
```
* story/fox-and-grapes
  master
  remotes/origin/master
  remotes/origin/story/fox-and-grapes
```

---

### Step 4: Check Repository Status

```bash
git status
```

**Expected:**
```
On branch story/fox-and-grapes
Your branch is up to date with 'origin/story/fox-and-grapes'.

nothing to commit, working tree clean
```

---

### Step 5: View Commit History

```bash
# Detailed log
git log
```

**Check for:**
- ✅ Author: Max
- ✅ Commit message about fox-and-grapes story
- ✅ Date and time stamps

---

```bash
# Compact visual log
git log --oneline --graph --all --decorate
```

**Expected output:**
```
* abc1234 (HEAD -> story/fox-and-grapes, origin/story/fox-and-grapes) Add fox and grapes story
* def5678 (origin/master, master) Sarah's story
* ghi9012 Initial commit
```

---

### Step 6: Verify Story Content

```bash
# List files
ls -la
```

**Look for story files:**
```
-rw-r--r-- 1 max max 1234 Dec 26 12:00 fox-and-grapes.txt
-rw-r--r-- 1 max max 2345 Dec 25 10:00 sarah-story.txt
```

```bash
# Read Max's story
cat fox-and-grapes.txt
```

```bash
# Read Sarah's story
cat sarah-story.txt
```

**Verify:**
- ✅ Sarah's story exists
- ✅ Max's story exists
- ✅ Content is correct

![Git Branches](Images/29-1.png)

---

## 📝 Part 2: Create Pull Request (Gitea UI)

### Step 7: Access Gitea UI

**Method 1:** Click "Gitea UI" button on top bar

**Method 2:** Open URL in browser:
```
https://80-port-<your-session-id>.labs.kodekloud.com/
```

---

### Step 8: Login as Max

**Login credentials:**
- Username: `max`
- Password: `Max_pass123`

**Steps:**
1. Enter username: `max`
2. Enter password: `Max_pass123`
3. Click "Sign In"

**Screenshot placeholder:**

![alt text](Images/image-3.png)

---

### Step 9: Navigate to Repository

**Steps:**
1. Click on repository name in dashboard
2. Should see repository home page
3. View branches and recent activity

**Screenshot placeholder:**

![alt text](Images/image-4.png)

---

### Step 10: Create Pull Request

**Steps:**

1. **Click "Pull Requests" tab**
   - Located in top navigation
   - Shows existing PRs

2. **Click "New Pull Request" button**
   - Green button on right side
   - Opens PR creation form

3. **Configure Pull Request:**

   **Base Settings:**
   - **Pull from branch:** `story/fox-and-grapes` (source)
   - **Merge into branch:** `master` (destination)

   **PR Details:**
   - **Title:** `Added fox-and-grapes story`
   - **Description:** (Optional)
   ```
   This PR adds Max's story about the Fox and Grapes.
   
   Changes:
   - Added fox-and-grapes.txt
   - Story about the classic fable
   ```

4. **Click "Create Pull Request"**

**Screenshot placeholders:**

![alt text](Images/image-5.png)

---

### Step 11: Add Reviewer (Tom)

**On PR page:**

1. **Locate "Reviewers" section**
   - Right sidebar
   - Below assignees

2. **Click on "Reviewers"**
   - Opens reviewer selection

3. **Select "tom"**
   - Click on tom's name/username
   - Appears in reviewers list

4. **Confirm addition**
   - Tom appears as reviewer
   - Notification sent to Tom

**Screenshot placeholders:**

![alt text](Images/image-6.png)

---

### Step 12: Logout from Max's Account

**Steps:**
1. Click on Max's avatar (top right corner)
2. Click "Sign Out" or "Logout"
3. Return to login page


---

## 📝 Part 3: Review and Approve PR (As Tom)

### Step 13: Login as Tom

**Login credentials:**
- Username: `tom`
- Password: `Tom_pass123`

**Steps:**
1. Enter username: `tom`
2. Enter password: `Tom_pass123`
3. Click "Sign In"

**Screenshot placeholder:**

![alt text](Images/image-7.png)

---

### Step 14: Navigate to Pull Request

**Steps:**

1. **Go to "Pull Requests"**
   - Click PR tab or notification
   - See "Added fox-and-grapes story" PR

2. **Click on the PR**
   - Opens PR detail page
   - Shows description and changes

**Screenshot placeholder:**

![alt text](Images/image-8.png)

![alt text](Images/image-9.png)

---

### Step 15: Review Changes

**Review tabs:**

1. **Conversation Tab**
   - PR description
   - Comments
   - Activity timeline

2. **Files Changed Tab**
   - Click this tab
   - View file modifications
   - See additions/deletions

3. **Commits Tab**
   - List of commits in PR
   - Click to see details

**What to review:**
- ✅ Story content is appropriate
- ✅ No syntax errors
- ✅ File format correct
- ✅ Commit messages clear


---

### Step 16: Approve the Pull Request

**Steps:**

1. **Click "Review" or "Add Review" button**
   - Usually green button
   - Opens review dialog

2. **Select "Approve"**
   - Choose approval option
   - Or "Request Changes" / "Comment"

3. **Add comment (optional but recommended):**
   ```
   LGTM - Looks good to me! 👍
   Great story about the Fox and Grapes.
   ```

4. **Submit Review**
   - Click "Submit Review" button
   - Approval recorded

---

### Step 17: Merge Pull Request

**After approval:**

1. **Locate "Merge Pull Request" button**
   - Should be enabled (green)
   - Bottom of PR page

2. **Click "Merge Pull Request"**
   - May show merge options:
     - Create merge commit
     - Squash and merge
     - Rebase and merge

3. **Confirm Merge**
   - Click confirm button
   - May need second confirmation

4. **Verify Success**
   - Success message appears
   - PR marked as merged
   - Branch updated

**Screenshot placeholders:**

![alt text](Images/image-10.png)

---

## 📝 Part 4: Verify Merge (CLI)

### Step 18: Update Local Repository

**Back in SSH session:**

```bash
# Switch to master branch
git checkout master
```

**Expected:**
```
Switched to branch 'master'
Your branch is behind 'origin/master' by 1 commit.
```

---

```bash
# Pull latest changes
git pull origin master
```

**Expected output:**
```
From /opt/repository
 * branch            master     -> FETCH_HEAD
Updating def5678..abc9012
Fast-forward
 fox-and-grapes.txt | 15 +++++++++++++++
 1 file changed, 15 insertions(+)
 create mode 100644 fox-and-grapes.txt
```

---

### Step 19: Verify Story in Master

```bash
# List files
ls -la
```

**Expected:**
```
-rw-r--r-- 1 max max 1234 Dec 26 12:00 fox-and-grapes.txt
-rw-r--r-- 1 max max 2345 Dec 25 10:00 sarah-story.txt
```

✅ Both stories present!

---

```bash
# Read the story
cat fox-and-grapes.txt
```

**Verify:**
- ✅ Story content correct
- ✅ No corruption
- ✅ Complete file


![alt text](Images/image-11.png)
---

### Step 20: Check Merge Commit

```bash
# View recent commits
git log --oneline -5
```

**Expected output:**
```
abc9012 (HEAD -> master, origin/master) Merge pull request #1 from story/fox-and-grapes
abc1234 Add fox and grapes story
def5678 Sarah's story
ghi9012 Initial commit
```

**Verify:**
- ✅ Merge commit visible
- ✅ PR reference (#1)
- ✅ Both commits in history

---

```bash
# Visual graph
git log --oneline --graph --all --decorate -5
```

**Expected:**
```
*   abc9012 (HEAD -> master, origin/master) Merge pull request #1
|\
| * abc1234 (origin/story/fox-and-grapes, story/fox-and-grapes) Add fox and grapes story
|/
* def5678 Sarah's story
* ghi9012 Initial commit
```

---

## 📊 Complete Workflow Summary

```
Part 1: CLI Verification
1. SSH to storage server as max
   ↓
2. Navigate to repository
   ↓
3. Verify branches exist
   ↓
4. Check commit history
   ↓
5. Verify story content
   ↓

Part 2: Create PR (Max)
6. Access Gitea UI
   ↓
7. Login as max
   ↓
8. Navigate to repository
   ↓
9. Create Pull Request
   ↓
10. Add Tom as reviewer
   ↓
11. Logout
   ↓

Part 3: Review and Merge (Tom)
12. Login as tom
   ↓
13. Navigate to PR
   ↓
14. Review changes
   ↓
15. Approve PR
   ↓
16. Merge PR
   ↓
17. Verify success
   ↓

Part 4: CLI Verification
18. Pull latest changes
   ↓
19. Verify story in master
   ↓
20. Check merge commit
   ↓
✅ PR workflow complete!
```

---

## ✅ Verification Checklist

### CLI Verification
- [ ] SSH access as max successful
- [ ] Repository located
- [ ] Both branches visible
- [ ] Commit history shows Max's work
- [ ] Sarah's story exists
- [ ] Max's story exists on feature branch

### PR Creation (Max)
- [ ] Gitea UI accessible
- [ ] Logged in as max
- [ ] Repository opened
- [ ] PR created successfully
- [ ] Title: "Added fox-and-grapes story"
- [ ] Source: story/fox-and-grapes
- [ ] Target: master
- [ ] Tom added as reviewer

### Review and Merge (Tom)
- [ ] Logged in as tom
- [ ] PR visible in list
- [ ] Changes reviewed
- [ ] Approval submitted
- [ ] PR merged successfully
- [ ] Merge confirmation visible

### Final Verification
- [ ] Master branch updated
- [ ] Story appears in master
- [ ] Merge commit in log
- [ ] No errors in process

---

## 💡 Pull Request Best Practices

### 1. Descriptive Titles

```
Good:
- "Added fox-and-grapes story"
- "Fix: Correct typo in sarah-story.txt"
- "Feature: Add character descriptions"

Bad:
- "Update"
- "Changes"
- "Fix"
```

---

### 2. Detailed Descriptions

```markdown
## What
Added the classic fable "The Fox and Grapes"

## Why
Expanding our story collection with moral tales

## Changes
- Created fox-and-grapes.txt
- Added story content
- Included moral at the end

## Testing
- Spell-checked content
- Verified formatting
```

---

### 3. Small, Focused PRs

```
Good:
- One story per PR
- Related changes together
- Easy to review

Bad:
- 10 stories in one PR
- Unrelated changes
- Hard to review
```

---

### 4. Respond to Comments

```
Reviewer: "Can you add a title?"
Author: "Great idea! Added title in commit abc1234"

Reviewer: "Typo on line 5"
Author: "Fixed! Thanks for catching that."
```

---

### 5. Keep PR Updated

```bash
# If master changes during review
git checkout story/fox-and-grapes
git merge master
git push origin story/fox-and-grapes
```

---

## 🎯 PR Review Guidelines

### For Authors

**Before Creating PR:**
- [ ] Code/content works
- [ ] No obvious errors
- [ ] Commits are clean
- [ ] Branch is up to date

**When Creating PR:**
- [ ] Clear title
- [ ] Detailed description
- [ ] Link related issues
- [ ] Add appropriate reviewers

**During Review:**
- [ ] Respond promptly
- [ ] Address feedback
- [ ] Ask for clarification
- [ ] Update as needed

---

### For Reviewers

**Reviewing:**
- [ ] Understand the changes
- [ ] Check for errors
- [ ] Test if possible
- [ ] Verify standards followed

**Providing Feedback:**
- [ ] Be constructive
- [ ] Explain reasoning
- [ ] Suggest improvements
- [ ] Acknowledge good work

**Approving:**
- [ ] All concerns addressed
- [ ] Meets quality standards
- [ ] No breaking changes
- [ ] Documentation updated

---

## 📚 Common PR States

### Draft PR

```
Status: Draft
Purpose: Work in progress
Actions: Can't merge yet
Use: Early feedback
```

---

### Open PR

```
Status: Open
Purpose: Ready for review
Actions: Review, comment, approve
Use: Standard workflow
```

---

### Approved PR

```
Status: Approved
Purpose: Passed review
Actions: Can merge
Use: Quality approved
```

---

### Merged PR

```
Status: Merged
Purpose: Changes in master
Actions: Completed
Use: Done ✅
```

---

### Closed PR

```
Status: Closed
Purpose: Not merged
Actions: Archived
Use: Rejected or abandoned
```

---

## 🎯 Key Takeaways

1. **PRs enable code review** before merging
2. **Protect master branch** from direct pushes
3. **Reviewers ensure quality** and catch issues
4. **Discussion happens** on PR before merge
5. **Audit trail maintained** for all changes
6. **Collaboration improved** through feedback
7. **Standards enforced** consistently
8. **Knowledge shared** across team

---

## 📸 Screenshot Checklist

**Required screenshots for task completion:**

1. [ ] Gitea login page
2. [ ] Max logged in dashboard
3. [ ] Repository main page
4. [ ] New Pull Request form
5. [ ] Created PR with title
6. [ ] Tom added as reviewer
7. [ ] Max logout confirmation
8. [ ] Tom login successful
9. [ ] PR list showing Max's PR
10. [ ] Files changed tab
11. [ ] Review approval submission
12. [ ] Merge button enabled
13. [ ] Successful merge message
14. [ ] CLI showing merged content

---

**Day 29 Complete!** 🔄✨

