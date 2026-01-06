# Day 6: Cron Job Deployment Checklist

## Task Overview
Install cron service on all app servers and create a test cron job that runs every 5 minutes, writing "hello" to a file.

**Tasks:**
- Install cron service (cronie package)
- Start and enable crond service
- Create cron job running every 5 minutes
- Write output to `/tmp/cron_text`

---

## ⏰ What is Cron?

**Cron is like an alarm clock for Linux** ⏰

**Use cases:**
- Scheduled backups
- Automated scripts
- System cleanup tasks
- Periodic health checks
- Log rotation
- Database maintenance

**Example:** "Run this command every 5 minutes"

**Components:**
- `cronie` - Package that provides cron service
- `crond` - Daemon (background service) that runs cron jobs
- `crontab` - Command to manage scheduled tasks

---

## Server Information

| Server | IP Address | Username | Password |
|--------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | thor | mjolnir123 |
| stapp01 | 172.16.238.10 | tony | Ir0nM@n |
| stapp02 | 172.16.238.11 | steve | Am3ric@ |
| stapp03 | 172.16.238.12 | banner | BigGr33n |

---

## Why Use Jump Host?

### 1. Network Isolation in Data Centers
- App servers are **NOT** directly exposed to the internet
- Located in private/internal network for security
- Only jump host has public access
- Cannot directly SSH to app servers from outside

**Think of it like:**
```
Your PC → ❌ Cannot reach stapp01 directly
Your PC → ✅ Jump Host → ✅ stapp01
```

### 2. Jump Host = Secure Gateway
**Campus Analogy:**
- Jump host = Main gate of university campus
- App servers = Labs inside campus (not reachable from outside)
- You must enter through gate first, then access labs

### 3. Auditing and Security
- All engineers log into jump host first
- Admins can monitor and log every action
- Track: who logged in, when, what commands they ran
- Direct login to app servers is blocked to reduce hacking risk

**Connection Flow:**
```
1. Login to jump host (publicly accessible)
2. From jump host, SSH into private servers
```

---

## 📝 Step-by-Step Instructions

### Part A: Install and Start Cron Service

Repeat these steps for **all three app servers** (stapp01, stapp02, stapp03)

#### Step 1: Login to Jump Host

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
```

**Credentials:**
- Username: `thor`
- Password: `mjolnir123`

---

#### Step 2: SSH to App Server

**For stapp01:**
```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n
```

**For stapp02:**
```bash
ssh steve@172.16.238.11
# Password: Am3ric@
```

**For stapp03:**
```bash
ssh banner@172.16.238.12
# Password: BigGr33n
```

---

#### Step 3: Install Cronie Package

```bash
sudo yum install -y cronie
```

**What it does:**
- Installs the cron service package
- Provides `crond` daemon
- Includes `crontab` command for managing jobs

---

#### Step 4: Start and Enable Crond Service

```bash
sudo systemctl start crond
sudo systemctl enable crond
```

**Command breakdown:**
- `start crond` - Starts the cron service immediately
- `enable crond` - Ensures service starts automatically on reboot

---

#### Step 5: Verify Service Status

```bash
systemctl status crond
```

**Expected output:**
```
● crond.service - Command Scheduler
   Loaded: loaded (/usr/lib/systemd/system/crond.service; enabled)
   Active: active (running) since...
```

**Look for:**
- ✅ `active (running)` - Service is running
- ✅ `enabled` - Will start on boot

---

### Part B: Add the Cron Job

#### Step 1: Switch to Root User

```bash
sudo su -
```

**What it does:**
- Switches to root user
- Cron job will run as root
- Root has necessary permissions

---

#### Step 2: Edit Root's Crontab

```bash
crontab -e
```

**What it does:**
- Opens root user's cron job list for editing
- Uses default text editor (usually vi)

---

#### Step 3: Add Cron Job Entry

Add this line at the bottom:

```bash
*/5 * * * * echo hello > /tmp/cron_text
```

**Cron Syntax Breakdown:**

```
*/5  *  *  *  *  echo hello > /tmp/cron_text
 │   │  │  │  │   │
 │   │  │  │  │   └─ Command to execute
 │   │  │  │  └─ Day of week (0-7, 0 or 7 = Sunday)
 │   │  │  └─ Month (1-12)
 │   │  └─ Day of month (1-31)
 │   └─ Hour (0-23)
 └─ Minute (0-59)
```

**Our job explained:**
- `*/5` - Every 5 minutes
- `*` - Every hour
- `*` - Every day of month
- `*` - Every month
- `*` - Every day of week
- `echo hello` - Print "hello"
- `>` - Redirect output to file (overwrites)
- `/tmp/cron_text` - Destination file

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

#### Step 4: Verify Cron Job Added

```bash
crontab -l
```

**Expected output:**
```bash
*/5 * * * * echo hello > /tmp/cron_text
```

**What it shows:**
- Lists all cron jobs for current user (root)
- Confirms job was saved correctly

---

#### Step 5: Exit Root User

```bash
exit
```

Returns to regular user (tony/steve/banner)

---

## 🔄 Complete Process for All Servers

### Server 1: stapp01

```bash
# From jump host
ssh tony@172.16.238.10

# Install and configure
sudo yum install -y cronie
sudo systemctl start crond
sudo systemctl enable crond
systemctl status crond

# Add cron job
sudo su -
crontab -e
# Add: */5 * * * * echo hello > /tmp/cron_text
crontab -l
exit
```

### Server 2: stapp02

```bash
# From jump host
ssh steve@172.16.238.11

# Install and configure
sudo yum install -y cronie
sudo systemctl start crond
sudo systemctl enable crond
systemctl status crond

# Add cron job
sudo su -
crontab -e
# Add: */5 * * * * echo hello > /tmp/cron_text
crontab -l
exit
```

### Server 3: stapp03

```bash
# From jump host
ssh banner@172.16.238.12

# Install and configure
sudo yum install -y cronie
sudo systemctl start crond
sudo systemctl enable crond
systemctl status crond

# Add cron job
sudo su -
crontab -e
# Add: */5 * * * * echo hello > /tmp/cron_text
crontab -l
exit
```

---

## ✅ Testing the Cron Job

### Wait for Execution
⏳ Wait at least 5 minutes for the cron job to run

### Check the Output File

```bash
cat /tmp/cron_text
```

**Expected output:**
```
hello
```

### Verify File Creation

```bash
ls -l /tmp/cron_text
```

**Sample output:**
```
-rw-r--r-- 1 root root 6 Dec 26 10:15 /tmp/cron_text
```

### Watch File Updates in Real-Time

```bash
watch -n 60 cat /tmp/cron_text
```

**What it does:**
- Refreshes every 60 seconds
- Shows file content
- Exit with `Ctrl+C`

---

## 📊 Cron Time Syntax Examples

### Common Patterns

| Expression | Meaning |
|------------|---------|
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour (at minute 0) |
| `0 0 * * *` | Every day at midnight |
| `0 9 * * *` | Every day at 9:00 AM |
| `0 9 * * 1` | Every Monday at 9:00 AM |
| `0 0 1 * *` | First day of every month at midnight |
| `*/10 * * * *` | Every 10 minutes |
| `0 */2 * * *` | Every 2 hours |
| `30 8 * * 1-5` | 8:30 AM, Monday through Friday |

### Special Strings

| String | Meaning | Equivalent |
|--------|---------|------------|
| `@reboot` | Run once at startup | - |
| `@yearly` | Run once a year | `0 0 1 1 *` |
| `@monthly` | Run once a month | `0 0 1 * *` |
| `@weekly` | Run once a week | `0 0 * * 0` |
| `@daily` | Run once a day | `0 0 * * *` |
| `@hourly` | Run once an hour | `0 * * * *` |

---

## 🎯 Key Takeaways

1. **Jump host** is required to access internal app servers
2. **cronie** package provides cron functionality
3. **crond** must be started and enabled
4. **crontab -e** edits cron jobs for current user
5. **crontab -l** lists all cron jobs
6. **Cron syntax** follows: minute hour day month weekday command
7. **`*/5`** means "every 5 minutes"
8. **Test** by waiting and checking output file

---

## 🔗 Related Commands

```bash
# Install cronie
sudo yum install -y cronie

# Start cron service
sudo systemctl start crond

# Enable cron service (start on boot)
sudo systemctl enable crond

# Check cron service status
systemctl status crond

# Edit crontab for current user
crontab -e

# List crontab entries
crontab -l

# Remove all crontab entries
crontab -r

# Edit crontab for specific user
sudo crontab -e -u username

# List crontab for specific user
sudo crontab -l -u username

# View cron logs
sudo tail -f /var/log/cron

# Test cron expression (online tools)
# Visit: crontab.guru
```

---

## 🔧 Troubleshooting

### Issue: Cron job not running

**Check 1: Is crond running?**
```bash
systemctl status crond
```

**Check 2: Is job listed?**
```bash
crontab -l
```

**Check 3: Check cron logs**
```bash
sudo tail -f /var/log/cron
```

**Check 4: File permissions**
```bash
ls -l /tmp/cron_text
```

### Issue: Command not found in cron

**Reason:** Cron runs with limited PATH  
**Solution:** Use full paths in commands
```bash
*/5 * * * * /bin/echo hello > /tmp/cron_text
```

### Issue: Output not visible

**Reason:** Using `>` overwrites file each time  
**Solution:** Use `>>` to append
```bash
*/5 * * * * echo hello >> /tmp/cron_text
```

---

## 💡 Best Practices

1. **Use absolute paths** in cron commands
2. **Redirect output** to files or email for logging
3. **Test commands manually** before adding to cron
4. **Use comments** in crontab for clarity
5. **Monitor cron logs** regularly
6. **Set proper permissions** on scripts
7. **Use `>>` to append** instead of `>` to overwrite

### Example with Comments:

```bash
# Backup database every day at 2 AM
0 2 * * * /usr/local/bin/backup.sh

# Clean temp files every hour
0 * * * * /usr/bin/find /tmp -type f -mtime +7 -delete

# Send status report every Monday at 9 AM
0 9 * * 1 /home/scripts/weekly_report.sh
```

---

## 📚 Additional Examples

### Append to File (Don't Overwrite)

```bash
*/5 * * * * echo hello >> /tmp/cron_text
```

### Run Script with Timestamp

```bash
*/5 * * * * date >> /tmp/cron_log.txt
```

### Multiple Commands

```bash
*/5 * * * * echo hello > /tmp/cron_text && date >> /tmp/cron_text
```

### Run with Environment Variables

```bash
*/5 * * * * export PATH=/usr/bin:$PATH && /home/user/script.sh
```

---

**Day 6 Complete!** ⏰✨