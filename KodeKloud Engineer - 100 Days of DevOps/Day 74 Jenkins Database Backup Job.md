# Day 74: Jenkins Database Backup Job 🤖

## Task Overview

Create an automated Jenkins job that backs up a MySQL database from the Database Server and transfers the backup file to the Backup Server. The job should run automatically every 10 minutes.

## Objectives

- Create a Jenkins job named `database-backup`
- Take a database dump from Database Server
- Name the backup file with current date format
- Transfer backup to Backup Server
- Schedule the job to run every 10 minutes

## What You'll Learn

- Creating Jenkins freestyle projects
- Scheduling Jenkins jobs with cron syntax
- Using SSH to execute remote commands
- Creating MySQL database backups with mysqldump
- Transferring files securely with SCP
- Troubleshooting Jenkins build failures
- Working with multiple servers in automation

## What Are We Doing and Why?

**The Task**: Building a "Robot" 🤖 (a Jenkins Job) that automatically:
1. Logs into the Database Server
2. Creates a copy of all the data (a "dump")
3. Moves it to a safe "Storage Closet" (the Backup Server)
4. Repeats this every 10 minutes

**Why Automate Database Backups?**

- **Safety** - If the database crashes, you have a recent copy
- **Automation** - No need to manually type backup commands every 10 minutes
- **Consistency** - The robot never forgets and always names files correctly with dates
- **Compliance** - Many industries require regular automated backups
- **Disaster Recovery** - Quick restoration in case of data loss

## Prerequisites

- Access to Jenkins UI
- Jenkins server credentials (jenkins/j@rv!s)
- Database server access (peter/Sp!dy)
- Backup server access (clint/H@wk3y3)
- Basic understanding of Jenkins and SSH

## Infrastructure Overview

| Server | IP | User | Password | Purpose |
|--------|----|----|----------|---------|
| Jenkins | 172.16.238.19 | jenkins | j@rv!s | CI/CD Server |
| Database (stdb01) | 172.16.239.10 | peter | Sp!dy | MySQL Database |
| Backup (stbkp01) | 172.16.238.16 | clint | H@wk3y3 | Backup Storage |

**Database Details**:
- Database Name: `kodekloud_db01`
- Database User: `kodekloud_roy`
- Database Password: `asdfgdsd`

## 📝 Step-by-Step Implementation

### Step 1: Access Jenkins UI 

**How to access**:
1. Click on the Jenkins button in the top bar (or navigate to Jenkins URL)
2. Login credentials:
   - **Username**: `admin`
   - **Password**: `Adm!n321`

### Step 2: Install Required Plugins (If Needed) 🔌

Jenkins may need the SSH Agent plugin to communicate with remote servers.

**Installation steps**:
1. Click **Manage Jenkins** (left sidebar)
2. Click **Manage Plugins** (or **Plugins**)
3. Click **Available plugins** tab
4. Search for: `SSH Agent`
5. Check the box next to **SSH Agent**
6. Click **Install without restart**
7. **Important**: If prompted, check "Restart Jenkins when installation is complete and no jobs are running"

**Note**: Jenkins UI may appear stuck during restart. Simply refresh the page (F5) after 30-60 seconds.

### Step 3: Create the Jenkins Job ✨

**Creating the job**:
1. On the Jenkins Dashboard, click **New Item** (top left)
2. Enter job name: `database-backup`
3. Select **Freestyle project**
4. Click **OK**

**What is a Freestyle Project?**
- A flexible Jenkins job type
- Allows custom build steps
- Can run shell scripts
- Easy to configure for beginners

### Step 4: Configure Build Schedule ⏰

Set up the job to run automatically every 10 minutes.

**Configuration steps**:
1. In the job configuration page, scroll to **Build Triggers** section
2. Check the box: **Build periodically**
3. In the **Schedule** field, enter: `*/10 * * * *`

**Understanding Cron Syntax**:
```
*/10 * * * *
 │   │ │ │ │
 │   │ │ │ └─── Day of week (0-7, Sunday = 0 or 7)
 │   │ │ └───── Month (1-12)
 │   │ └─────── Day of month (1-31)
 │   └───────── Hour (0-23)
 └───────────── Minute (*/10 = every 10 minutes)
```

**Common Cron Examples**:
- `0 0 * * *` - Daily at midnight
- `0 */6 * * *` - Every 6 hours
- `*/30 * * * *` - Every 30 minutes
- `0 2 * * 1` - Every Monday at 2 AM

### Step 5: Configure Build Steps 

Add the shell commands that will perform the backup.

**Configuration steps**:
1. Scroll down to the **Build** section
2. Click **Add build step** dropdown
3. Select **Execute shell**
4. In the command box, paste the following script:

```bash
# 1. Create database backup from Database Server
# Login as 'peter' to Database Server and run mysqldump
sshpass -p 'Sp!dy' ssh -o StrictHostKeyChecking=no peter@stdb01 "mysqldump -u kodekloud_roy -pasdfgdsd kodekloud_db01" > db_$(date +%F).sql

# 2. Transfer backup file to Backup Server
# Login as 'clint' to Backup Server and copy the file
sshpass -p 'H@wk3y3' scp -o StrictHostKeyChecking=no db_$(date +%F).sql clint@stbkp01:/home/clint/db_backups/
```

### Breaking Down the Script 

**Command 1: Database Dump**
```bash
sshpass -p 'Sp!dy' ssh -o StrictHostKeyChecking=no peter@stdb01 "mysqldump -u kodekloud_roy -pasdfgdsd kodekloud_db01" > db_$(date +%F).sql
```

**What each part does**:
- `sshpass -p 'Sp!dy'` - Provides SSH password automatically
- `ssh -o StrictHostKeyChecking=no` - Connects via SSH without host key verification
- `peter@stdb01` - Connects as user 'peter' to Database Server
- `mysqldump -u kodekloud_roy -pasdfgdsd kodekloud_db01` - Creates database dump
  - `-u kodekloud_roy` - Database username
  - `-pasdfgdsd` - Database password (no space after -p)
  - `kodekloud_db01` - Database name
- `> db_$(date +%F).sql` - Saves output to file with current date

**File naming example**:
- `$(date +%F)` produces: `2025-12-19`
- Final filename: `db_2025-12-19.sql`

**Command 2: File Transfer**
```bash
sshpass -p 'H@wk3y3' scp -o StrictHostKeyChecking=no db_$(date +%F).sql clint@stbkp01:/home/clint/db_backups/
```

**What each part does**:
- `sshpass -p 'H@wk3y3'` - Provides SSH password for backup server
- `scp` - Secure Copy Protocol (file transfer)
- `db_$(date +%F).sql` - Source file (on Jenkins server)
- `clint@stbkp01:/home/clint/db_backups/` - Destination (Backup Server path)

### Step 6: Save and Test 

**Save the configuration**:
1. Scroll to bottom of page
2. Click **Save**

**Test the job**:
1. You'll be redirected to the job's main page
2. Click **Build Now** (left sidebar)
3. Wait for the build to appear in **Build History** (bottom left)
4. Click on the build number (e.g., #1)
5. Click **Console Output** to view execution details

**Expected successful output**:
```
Started by user admin
Running as SYSTEM
Building in workspace /var/lib/jenkins/workspace/database-backup
+ date +%F
+ sshpass -p Sp!dy ssh -o StrictHostKeyChecking=no peter@stdb01 mysqldump -u kodekloud_roy -pasdfgdsd kodekloud_db01
+ date +%F
+ sshpass -p H@wk3y3 scp -o StrictHostKeyChecking=no db_2025-12-19.sql clint@stbkp01:/home/clint/db_backups/
Finished: SUCCESS
```

## Understanding the Workflow

```
Jenkins Job Triggers (Every 10 minutes)
        ↓
Step 1: SSH to Database Server (as peter)
        ↓
Step 2: Run mysqldump (as kodekloud_roy in MySQL)
        ↓
Step 3: Save dump to Jenkins workspace
        File: db_2025-12-19.sql
        ↓
Step 4: SCP file to Backup Server (as clint)
        ↓
Step 5: File stored in /home/clint/db_backups/
        ↓
Job Complete ✅
        ↓
Wait 10 minutes and repeat
```

## Common Errors and Solutions

### Error 1: mysqldump: not found ❌

**Error message**:
```
/tmp/jenkins....sh: 3: mysqldump: not found
Build step 'Execute shell' marked build as failure
```

**Cause**: The `mysqldump` tool is not installed on the Jenkins server.

**Why this happens**: Jenkins tried to run `mysqldump` locally, but the command doesn't exist on the Jenkins machine.

**Solution**: Use SSH to run `mysqldump` on the Database Server (which has the tool installed):
```bash
# Run mysqldump on remote server, not locally
sshpass -p 'Sp!dy' ssh peter@stdb01 "mysqldump -u kodekloud_roy -pasdfgdsd kodekloud_db01" > db_$(date +%F).sql
```

### Error 2: Permission denied ❌

**Error message**:
```
Permission denied, please try again.
Build step 'Execute shell' marked build as failure
```

**Causes**:
1. Wrong password
2. Wrong username
3. User doesn't have SSH access

**Solution**: Use the correct system user (not the database user):
- ❌ Wrong: `kodekloud_roy@stdb01` (database user, no SSH access)
- ✅ Correct: `peter@stdb01` (system user, has SSH access)

### Error 3: jenkins is not in the sudoers file ❌

**Scenario**: Trying to install packages on Jenkins server

**Error message**:
```
jenkins is not in the sudoers file.
```

**Cause**: The `jenkins` user doesn't have admin (sudo) privileges.

**Solution**: Don't install packages on Jenkins server. Instead, use remote execution:
- Run commands on remote servers that already have the tools
- Use `ssh` to execute commands remotely

### Error 4: Host key verification failed ❌

**Error message**:
```
Host key verification failed.
```

**Cause**: SSH requires host key confirmation for new connections.

**Solution**: Add `-o StrictHostKeyChecking=no` to SSH command:
```bash
ssh -o StrictHostKeyChecking=no peter@stdb01 "command"
```

### Error 5: No such file or directory ❌

**Error message**:
```
scp: /home/clint/db_backups/: No such file or directory
```

**Cause**: The destination directory doesn't exist.

**Solution**: Create the directory on the Backup Server:
```bash
ssh clint@stbkp01 "mkdir -p /home/clint/db_backups"
```

## 🧪 Verification Steps

### Verify Job is Scheduled ✅

1. Go to Jenkins job page
2. Check **Build Triggers** section shows: `Build periodically: */10 * * * *`
3. Wait 10 minutes and verify a new build starts automatically

### Verify Backup File Exists ✅

**From Jump Host**:
```bash
# SSH to Backup Server
ssh clint@172.16.238.16
# Password: H@wk3y3

# List backup files
ls -lh /home/clint/db_backups/

# Check file content
head /home/clint/db_backups/db_$(date +%F).sql
```

**Expected output**:
```
-rw-r--r-- 1 clint clint 1.2M Dec 19 10:30 db_2025-12-19.sql
```

### Verify Database Dump Content ✅

```bash
# View first 10 lines of backup file
head /home/clint/db_backups/db_2025-12-19.sql

# Should show SQL statements like:
# -- MySQL dump 10.13
# -- Host: localhost    Database: kodekloud_db01
# CREATE TABLE ...
```

## 🎓 Key Concepts Learned

1. **Jenkins Freestyle Jobs** - Flexible job type for custom automation
2. **Cron Scheduling** - Time-based job execution
3. **Remote Command Execution** - Using SSH to run commands on remote servers
4. **MySQL Backup** - Using mysqldump for database backups
5. **Secure File Transfer** - Using SCP for copying files between servers
6. **Password Management** - Using sshpass for automated authentication
7. **Date Formatting** - Using `date` command for dynamic filenames

## 💡 Why We Use This Approach

### The "Remote Control" Strategy 

**Why not install mysqldump on Jenkins?**
- Requires admin (sudo) privileges
- Jenkins user typically doesn't have sudo access
- Additional maintenance burden

**Why SSH to Database Server?**
- ✅ Database Server already has mysqldump installed
- ✅ No permission issues
- ✅ Direct access to database
- ✅ More secure (credentials stay on one server)

**The Analogy**: Instead of bringing the printer to your desk, you send a print job to the printer's location. Similarly, we send backup commands to the Database Server where the tools already exist.

## 🔒 Security Considerations

### In Production Environments 

**Current Lab Approach** (for learning):
- ❌ Passwords in plain text in scripts
- ❌ StrictHostKeyChecking disabled

**Production Best Practices**:
- ✅ Use Jenkins Credentials Store
- ✅ Use SSH keys instead of passwords
- ✅ Enable host key verification
- ✅ Encrypt backup files
- ✅ Rotate credentials regularly
- ✅ Use vault systems (HashiCorp Vault, AWS Secrets Manager)

### How to Use Jenkins Credentials (Advanced)

```bash
# Instead of: sshpass -p 'password'
# Use Jenkins credentials binding:

withCredentials([usernamePassword(
    credentialsId: 'db-creds',
    usernameVariable: 'USER',
    passwordVariable: 'PASS'
)]) {
    sh "mysqldump -u $USER -p$PASS database > backup.sql"
}
```

## Cleanup and Maintenance

### Backup Retention Strategy 

**Problem**: Backups accumulate and fill disk space

**Solution**: Add cleanup to Jenkins job:
```bash
# Keep only last 7 days of backups
ssh clint@stbkp01 "find /home/clint/db_backups/ -name 'db_*.sql' -mtime +7 -delete"
```

### Disk Space Monitoring 

```bash
# Check available space on Backup Server
ssh clint@stbkp01 "df -h /home/clint/db_backups/"
```

## Build Success Indicators

**Green Light** ✅:
- Build status shows "SUCCESS"
- Console output shows no errors
- File appears in `/home/clint/db_backups/`
- File size is reasonable (not 0 bytes)
- SQL content is valid

**Red Light** ❌:
- Build status shows "FAILURE"
- Error messages in console output
- File missing from backup directory
- File is 0 bytes or corrupted

## Useful Commands Reference

```bash
# Test SSH connection
ssh -o StrictHostKeyChecking=no peter@stdb01 "echo Connected"

# Test database access
ssh peter@stdb01 "mysql -u kodekloud_roy -pasdfgdsd -e 'SHOW DATABASES;'"

# Manual database dump
mysqldump -u kodekloud_roy -pasdfgdsd kodekloud_db01 > test_backup.sql

# Check file size
ls -lh db_*.sql

# View Jenkins workspace
ls -la /var/lib/jenkins/workspace/database-backup/

# View Jenkins logs
tail -f /var/log/jenkins/jenkins.log
```

## Validation Checklist

- [ ] Logged into Jenkins UI successfully
- [ ] SSH Agent plugin installed (if needed)
- [ ] Jenkins service restarted (if needed)
- [ ] Job created with name `database-backup`
- [ ] Job type is Freestyle project
- [ ] Build trigger set to `*/10 * * * *`
- [ ] Execute shell script added with correct commands
- [ ] Database credentials correct
- [ ] Server hostnames correct (stdb01, stbkp01)
- [ ] Job saved successfully
- [ ] Manual build completed successfully
- [ ] Backup file exists on Backup Server
- [ ] File named correctly: `db_YYYY-MM-DD.sql`
- [ ] File contains valid SQL dump
- [ ] Job runs automatically every 10 minutes

## 🎉 Success Criteria

- Jenkins job `database-backup` created
- Job runs every 10 minutes automatically
- Database dump created successfully
- File named in format: `db_2025-12-19.sql`
- Backup transferred to `/home/clint/db_backups/`
- Console output shows "Finished: SUCCESS"
- No errors in build logs

## 📌 Important Notes

- **Password format**: No space between `-p` and password (e.g., `-pasdfgdsd`)
- **Cron syntax**: Use exact format `*/10 * * * *` (include spaces)
- **Host checking**: `-o StrictHostKeyChecking=no` disables host key verification
- **Date format**: `$(date +%F)` produces `YYYY-MM-DD` format
- **File location**: Backup directory must exist on backup server
- **Screenshots**: Take screenshots for proof of completion
- **Refresh**: Jenkins UI may need refresh after restart

## 🔗 Additional Resources

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Cron Syntax Generator](https://crontab.guru/)
- [MySQL mysqldump Reference](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)
- [SSH Command Guide](https://www.ssh.com/academy/ssh/command)
- [Jenkins Credentials Plugin](https://plugins.jenkins.io/credentials/)

---

**Day 74 Complete! You've successfully automated database backups with Jenkins! 🎊**