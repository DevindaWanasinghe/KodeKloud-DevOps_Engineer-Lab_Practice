# Day 9: MariaDB Troubleshooting

## Task Overview
Troubleshoot and fix a non-running MariaDB database service on the database server.

**Problem:** MariaDB service is installed but not running  
**Goal:** Identify the root cause and restore database functionality

---

## 🗄️ What is MariaDB?

**MariaDB = Open-source relational database management system**

- Fork of MySQL (created by original MySQL developers)
- Drop-in replacement for MySQL
- Stores and manages application data
- Used by web applications, CMS, analytics platforms

**Common use cases:**
- WordPress databases
- E-commerce applications
- User authentication systems
- Content management systems
- Analytics and reporting

---

## Server Information

| Server | IP Address | Username | Password |
|--------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | thor | mjolnir123 |
| DB Server | 172.16.239.10 | peter | Sp!dy |

---

## 🔍 Troubleshooting Process

### Step 1: Access the Database Server

```bash
# From your machine -> jump host
ssh thor@jump_host.stratos.xfusioncorp.com
# Password: mjolnir123

# From jump host -> DB server
ssh peter@172.16.239.10
# Password: Sp!dy

# Switch to root user (full admin rights)
sudo su -
```

**Important terms:**
- `ssh` - Connect to server over network
- `sudo su -` - Switch to root user (full administrator privileges)

---

### Step 2: Check MariaDB Service Status

```bash
systemctl status mariadb
```

**Example output (Problem State):**
```
● mariadb.service - MariaDB database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; vendor preset: disabled)
   Active: inactive (dead)
   Duration: 5s
   Process: 2620 ExecStart=/usr/libexec/mysqld --basedir=/usr (code=exited, status=0/SUCCESS)
   Main PID: 2621 (code=exited, status=0/SUCCESS)

Dec 26 10:15:42 stdb01 systemd[1]: Starting MariaDB database server...
Dec 26 10:15:47 stdb01 systemd[1]: mariadb.service: Main process exited, code=exited, status=0/SUCCESS
Dec 26 10:15:47 stdb01 systemd[1]: MariaDB server is down
Dec 26 10:15:47 stdb01 systemd[1]: Service restart not allowed
```

**What this tells us:**

| Field | Status | Meaning |
|-------|--------|---------|
| **Active** | inactive (dead) | Database is NOT running |
| **Duration** | 5s | Ran only 5 seconds, then stopped |
| **Main PID** | exited, status=0 | Process exited "successfully" (confusing!) |
| **Logs** | "MariaDB server is down" | Service stopped |
| | "Service restart not allowed" | systemd won't auto-restart |

**Problem identified:**
- MariaDB tried to start but immediately shut down
- Despite exit status=0 (success), service is down
- Need to check logs for real error

---

### Step 3: Check Detailed Logs

```bash
journalctl -u mariadb --no-pager -n 50
```

**Command breakdown:**
- `journalctl` - View systemd logs
- `-u mariadb` - Show logs for mariadb service only
- `--no-pager` - Display all output at once (don't use pager)
- `-n 50` - Show last 50 lines

**Example output (Key Error Found):**
```
Dec 26 10:15:42 stdb01 mariadb-prepare-db-dir[2631]: Database MariaDB is not initialized, 
but the directory /var/lib/mysql is not empty, so initialization cannot be done.
Dec 26 10:15:42 stdb01 mariadb-prepare-db-dir[2631]: If you want to initialize the database, 
remove the content of /var/lib/mysql or run mysql_install_db manually.
Dec 26 10:15:47 stdb01 systemd[1]: mariadb.service: Main process exited
```

---

### Step 4: Understanding the Error

**Error message:**
```
Database MariaDB is not initialized, but the directory /var/lib/mysql 
is not empty, so initialization cannot be done.
```

**What does this mean?**

```
Problem Flow:
1. MariaDB tries to initialize (first-time setup)
2. Checks /var/lib/mysql directory
3. Finds directory exists but is not empty
4. Refuses to continue (to avoid data corruption)
5. Service fails to start
```

**Why this happens:**
- MariaDB data directory `/var/lib/mysql` exists
- But database is not properly initialized
- MariaDB won't auto-initialize over existing files
- Safety mechanism to prevent data loss

**Common causes:**
- Incomplete previous installation
- Failed initialization attempt
- Manual file manipulation
- System crash during setup

---

## 🔧 Solution: Fix MariaDB Initialization

### Step 1: Ensure Data Directory Exists with Correct Permissions

```bash
mkdir -p /var/lib/mysql
chown -R mysql:mysql /var/lib/mysql
```

**Command breakdown:**
- `mkdir -p` - Create directory (and parents if needed)
- `chown -R` - Change ownership recursively
- `mysql:mysql` - Set owner and group to mysql user

**Why needed:**
- MariaDB runs as `mysql` user
- Data directory must be owned by mysql
- Prevents permission denied errors

---

### Step 2: Initialize MariaDB Data Directory

```bash
mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

**Command breakdown:**
- `mariadb-install-db` - Initialize MariaDB system database
- `--user=mysql` - Run as mysql user
- `--basedir=/usr` - MariaDB installation directory
- `--datadir=/var/lib/mysql` - Where database files will be stored

**What it does:**
- Creates system tables (mysql database)
- Sets up user and privilege tables
- Creates performance_schema
- Initializes internal structures

**Expected output:**
```
Installing MariaDB/MySQL system tables in '/var/lib/mysql' ...
OK
Filling help tables...
OK

To start mysqld at boot time you have to copy
support-files/mysql.server to the right place for your system

PLEASE REMEMBER TO SET A PASSWORD FOR THE MariaDB root USER !
To do so, start the server, then issue the following commands:

'/usr/bin/mysqladmin' -u root password 'new-password'
'/usr/bin/mysqladmin' -u root -h stdb01 password 'new-password'

Alternatively you can run:
'/usr/bin/mysql_secure_installation'

which will also give you the option of removing the test
databases and anonymous user created by default.
```

---

### Step 3: Start MariaDB Service

```bash
systemctl start mariadb
```

**What it does:**
- Starts the MariaDB service immediately
- Initializes the database server
- Begins listening for connections

---

### Step 4: Check Service Status

```bash
systemctl status mariadb
```

**Expected output (Success):**
```
● mariadb.service - MariaDB database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2024-12-26 10:20:15 UTC; 10s ago
   Process: 3456 ExecStart=/usr/libexec/mysqld --basedir=/usr (code=exited, status=0/SUCCESS)
   Main PID: 3457 (mysqld)
   Status: "Taking your SQL requests now..."
   
Dec 26 10:20:15 stdb01 systemd[1]: Starting MariaDB database server...
Dec 26 10:20:15 stdb01 systemd[1]: Started MariaDB database server.
```

**Look for:**
- ✅ `Active: active (running)` - Service is running
- ✅ `Status: "Taking your SQL requests now..."` - Ready for connections
- ✅ Main PID is alive

---

### Step 5: Enable Service on Boot

```bash
systemctl enable mariadb
```

**What it does:**
- Creates systemd symlink
- Ensures MariaDB starts automatically after reboot
- Prevents service from staying down after system restart

**Expected output:**
```
Created symlink from /etc/systemd/system/multi-user.target.wants/mariadb.service 
to /usr/lib/systemd/system/mariadb.service.
```

---

## 🔒 Post-Installation Security

### Step 1: Secure the Installation

```bash
mysql_secure_installation
```

**What it does:**
- Interactive security configuration script
- Hardens MariaDB installation

**Prompts you'll see:**

```bash
# 1. Enter current root password (press Enter if none)
Enter current password for root (enter for none): [Press Enter]

# 2. Set root password
Set root password? [Y/n] Y
New password: [Enter strong password]
Re-enter new password: [Confirm password]

# 3. Remove anonymous users
Remove anonymous users? [Y/n] Y

# 4. Disallow root login remotely
Disallow root login remotely? [Y/n] Y

# 5. Remove test database
Remove test database and access to it? [Y/n] Y

# 6. Reload privilege tables
Reload privilege tables now? [Y/n] Y
```

**Security improvements:**
- ✅ Root password set (prevents unauthorized access)
- ✅ Anonymous users removed (no blank usernames)
- ✅ Remote root login disabled (local access only)
- ✅ Test database removed (eliminates demo data)
- ✅ Privileges reloaded (applies changes immediately)

---

### Step 2: Test Database Connection

#### Without Password (before securing)

```bash
mysql -u root
```

#### With Password (after securing)

```bash
mysql -u root -p
```

**Command breakdown:**
- `mysql` - MariaDB client command
- `-u root` - Login as root user
- `-p` - Prompt for password

**Expected output:**
```
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 8
Server version: 10.3.39-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]>
```

---

### Step 3: Basic Database Commands

```sql
-- Show databases
SHOW DATABASES;

-- Create a test database
CREATE DATABASE testdb;

-- Select database
USE testdb;

-- Create a test table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(100)
);

-- Insert test data
INSERT INTO users (name, email) VALUES ('Thor', 'thor@asgard.com');

-- Query data
SELECT * FROM users;

-- Exit MariaDB
EXIT;
```

---

## 📊 Complete Troubleshooting Flow

```
1. Check service status
   ↓
2. Service inactive/dead?
   ↓
3. Check logs (journalctl)
   ↓
4. Identify error: Data directory not initialized
   ↓
5. Create/fix data directory permissions
   ↓
6. Initialize database (mariadb-install-db)
   ↓
7. Start service
   ↓
8. Verify running
   ↓
9. Enable on boot
   ↓
10. Secure installation
   ↓
11. Test connection
   ↓
✅ Database ready for applications
```

---

## 🎯 Key Takeaways

1. **Always check logs** when services fail (`journalctl -u service`)
2. **Data directory** must exist and have correct permissions
3. **mariadb-install-db** initializes the system database
4. **systemctl enable** ensures service starts on boot
5. **mysql_secure_installation** hardens security
6. **Test connection** to verify everything works
7. **System tables** are required for MariaDB to function

---

## 🔗 Related Commands

```bash
# Service management
systemctl start mariadb
systemctl stop mariadb
systemctl restart mariadb
systemctl status mariadb
systemctl enable mariadb
systemctl disable mariadb

# Check logs
journalctl -u mariadb
journalctl -u mariadb -f           # Follow logs in real-time
journalctl -u mariadb --since today
journalctl -u mariadb -n 100       # Last 100 lines

# Database initialization
mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql

# Security
mysql_secure_installation

# Connect to database
mysql -u root -p
mysql -u root -p -h localhost
mysql -u username -p database_name

# Check MariaDB version
mysql --version
mysqld --version

# Check running processes
ps aux | grep mysql
ps aux | grep mariadb

# Check listening ports
netstat -tlnp | grep 3306
ss -tlnp | grep 3306

# Database backup
mysqldump -u root -p --all-databases > backup.sql

# Database restore
mysql -u root -p < backup.sql
```

---

## 🛠️ Troubleshooting Common Issues

### Issue: Service fails to start after initialization

**Check 1: Permissions**
```bash
ls -la /var/lib/mysql
# Should be owned by mysql:mysql

# Fix if needed:
chown -R mysql:mysql /var/lib/mysql
chmod 755 /var/lib/mysql
```

**Check 2: Disk space**
```bash
df -h /var/lib/mysql
# Ensure sufficient space (at least 1GB free)
```

**Check 3: Port already in use**
```bash
netstat -tlnp | grep 3306
# If another process uses port 3306, stop it
```

### Issue: Cannot connect to MariaDB

**Check 1: Service running?**
```bash
systemctl status mariadb
```

**Check 2: Socket file exists?**
```bash
ls -la /var/lib/mysql/mysql.sock
```

**Check 3: Firewall blocking?**
```bash
firewall-cmd --list-ports
# Add port if needed:
firewall-cmd --add-port=3306/tcp --permanent
firewall-cmd --reload
```

### Issue: Forgotten root password

**Solution:**
```bash
# 1. Stop MariaDB
systemctl stop mariadb

# 2. Start in safe mode
mysqld_safe --skip-grant-tables &

# 3. Connect without password
mysql -u root

# 4. Reset password
USE mysql;
UPDATE user SET password=PASSWORD('new_password') WHERE User='root';
FLUSH PRIVILEGES;
EXIT;

# 5. Restart normally
systemctl restart mariadb
```

---

## 💡 Best Practices

### 1. Regular Backups
```bash
# Daily backup script
mysqldump -u root -p --all-databases > /backup/mysql-$(date +%Y%m%d).sql
```

### 2. Monitor Service Status
```bash
# Add to cron for monitoring
*/5 * * * * systemctl is-active mariadb || systemctl restart mariadb
```

### 3. Secure Configuration
- Use strong passwords
- Disable remote root access
- Use specific user accounts (not root)
- Enable SSL/TLS for connections

### 4. Resource Monitoring
```bash
# Check MariaDB memory usage
ps aux | grep mysql | awk '{sum+=$6} END {print sum/1024 " MB"}'

# Check connections
mysql -u root -p -e "SHOW PROCESSLIST;"
```

### 5. Log Rotation
```bash
# Configure logrotate for MariaDB logs
cat > /etc/logrotate.d/mariadb << EOF
/var/log/mysql/*.log {
    daily
    rotate 7
    missingok
    compress
    delaycompress
    notifempty
}
EOF
```

---

## 📚 Additional Information

### MariaDB Directory Structure

| Path | Purpose |
|------|---------|
| `/var/lib/mysql/` | Data directory (databases, tables) |
| `/etc/my.cnf` | Main configuration file |
| `/etc/my.cnf.d/` | Additional config files |
| `/var/log/mariadb/` | Log files |
| `/usr/bin/mysql` | Client binary |
| `/usr/libexec/mysqld` | Server binary |

### Important Configuration Files

```bash
# View configuration
cat /etc/my.cnf

# Common settings to check
[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
port=3306
bind-address=127.0.0.1
```

---

**Day 9 Complete!** 🗄️✨