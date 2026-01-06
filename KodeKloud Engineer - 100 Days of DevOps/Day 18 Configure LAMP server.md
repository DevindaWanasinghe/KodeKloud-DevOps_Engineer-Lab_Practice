# Day 18: Configure LAMP Server

## Task Overview
Install and configure a complete LAMP (Linux, Apache, MySQL/MariaDB, PHP) stack to host a WordPress website with shared storage across all app servers.

**Requirements:**
1. Install Apache (httpd) and PHP on all app servers
2. Configure Apache to listen on port 6200
3. Install and configure MariaDB on database server
4. Create database `kodekloud_db8` with user `kodekloud_aim`
5. Grant full permissions to user
6. Verify application can connect to database

**Infrastructure:**
- Storage: `/var/www/html` (shared across all servers)
- App Servers: stapp01, stapp02, stapp03
- Database Server: stdb01
- Load Balancer: stlb01

---

## What is LAMP Stack?

**LAMP = Linux + Apache + MySQL/MariaDB + PHP**

**Components:**

| Component | Purpose |
|-----------|---------|
| **Linux** | Operating system foundation |
| **Apache** | Web server (serves HTTP requests) |
| **MySQL/MariaDB** | Database management system |
| **PHP** | Server-side scripting language |

**Why LAMP?**
- Open source and free
- Widely supported
- Large community
- Proven stability
- Perfect for WordPress, Drupal, etc.

---

## Server Information

### App Servers

| Server | IP | Username | Password | Service |
|--------|-----|----------|----------|---------|
| stapp01 | 172.16.238.10 | tony | Ir0nM@n | Apache + PHP |
| stapp02 | 172.16.238.11 | steve | Am3ric@ | Apache + PHP |
| stapp03 | 172.16.238.12 | banner | BigGr33n | Apache + PHP |

### Database Server

| Server | IP | Username | Password | Service |
|--------|-----|----------|----------|---------|
| stdb01 | 172.16.239.10 | peter | Sp!dy | MariaDB |

**Configuration Details:**
- Apache Port: 6200
- Database: `kodekloud_db8`
- DB User: `kodekloud_aim`
- DB Password: `Rc5C9EyvbU`

---

## 📝 Part 1: Configure Apache and PHP on App Servers

**Repeat these steps on stapp01, stapp02, and stapp03**

### Step 1: SSH to App Server

```bash
# For stapp01
ssh tony@stapp01
# Password: Ir0nM@n

# For stapp02
ssh steve@stapp02
# Password: Am3ric@

# For stapp03
ssh banner@stapp03
# Password: BigGr33n
```

---

### Step 2: Install Apache and PHP

```bash
sudo yum install -y httpd php php-mysqlnd php-cli php-common
```

**Packages installed:**

| Package | Purpose |
|---------|---------|
| `httpd` | Apache web server |
| `php` | PHP core engine |
| `php-mysqlnd` | MySQL Native Driver for PHP |
| `php-cli` | PHP command-line interface |
| `php-common` | PHP common files and libraries |

**Dependencies automatically installed:**
- apr, apr-util (Apache runtime)
- mod_http2 (HTTP/2 support)
- php-fpm (FastCGI Process Manager)
- Other required libraries

---

### Step 3: Configure Apache Port

#### Edit Apache Configuration

```bash
sudo vi /etc/httpd/conf/httpd.conf
```

#### Find and Change Listen Directive

**Find this line:**
```apache
Listen 80
```

**Change to:**
```apache
Listen 6200
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

### Step 4: Test Configuration Syntax

```bash
sudo apachectl configtest
```

**Expected output:**
```
Syntax OK
```

---

### Step 5: Start and Enable Apache

```bash
sudo systemctl enable --now httpd
```

**Command breakdown:**
- `enable` - Start Apache on boot
- `--now` - Start service immediately
- Combined: Enable and start in one command

---

### Step 6: Verify Apache Status

```bash
sudo systemctl status httpd
```

**Expected output:**
```
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled)
   Active: active (running) since Thu 2024-12-26 11:00:00 UTC
```

**Look for:**
- ✅ `enabled` - Starts on boot
- ✅ `active (running)` - Currently running

---

### Step 7: Verify Port Listening

```bash
sudo ss -tulpn | grep httpd
```

**Expected output:**
```
tcp   LISTEN  0   128   *:6200   *:*   users:(("httpd",pid=1234))
```

✅ Apache is listening on port 6200

---

### Step 8: Test Apache Locally

```bash
curl http://localhost:6200
```

**Expected:**
- HTML content displayed
- Apache test page or default content

---

### Step 9: Test PHP (Optional)

```bash
# Create PHP info file
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php

# Test PHP
curl http://localhost:6200/info.php
```

**Expected:**
- PHP version and configuration displayed

---

### Step 10: Configure Firewall (If Needed)

```bash
sudo firewall-cmd --permanent --add-port=6200/tcp
sudo firewall-cmd --reload
```

---

## 📝 Part 2: Configure MariaDB on Database Server

### Step 1: SSH to Database Server

```bash
ssh peter@stdb01
# Password: Sp!dy
```

---

### Step 2: Install MariaDB Server

```bash
sudo yum install -y mariadb-server
```

**What gets installed:**
- MariaDB server daemon (mysqld)
- MariaDB client tools
- Required dependencies (~75 packages)

---

### Step 3: Start and Enable MariaDB

```bash
# Start service
sudo systemctl start mariadb

# Enable on boot
sudo systemctl enable mariadb

# Check status
sudo systemctl status mariadb
```

**Expected output:**
```
● mariadb.service - MariaDB 10.5 database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled)
   Active: active (running) since Thu 2024-12-26 11:00:00 UTC
```

---

### Step 4: Secure MariaDB Installation

```bash
sudo mysql_secure_installation
```

**Interactive prompts:**

| Prompt | Recommended Answer |
|--------|-------------------|
| Enter current root password | Press `Enter` (no password set) |
| Set root password? | `Y` |
| New password | Enter strong password |
| Re-enter new password | Confirm password |
| Remove anonymous users? | `Y` |
| Disallow root login remotely? | `Y` |
| Remove test database? | `Y` |
| Reload privilege tables? | `Y` |

**What it does:**
- ✅ Sets root password
- ✅ Removes anonymous users
- ✅ Disables remote root login
- ✅ Removes test database
- ✅ Applies security changes

---

### Step 5: Login to MariaDB

```bash
sudo mysql -u root -p
```

**Enter root password when prompted**

**Expected prompt:**
```
MariaDB [(none)]>
```

---

### Step 6: Create Database

```sql
CREATE DATABASE kodekloud_db8;
```

**Expected output:**
```
Query OK, 1 row affected (0.00 sec)
```

---

### Step 7: Create Database User

```sql
CREATE USER 'kodekloud_aim'@'%' IDENTIFIED BY 'Rc5C9EyvbU';
```

**Command breakdown:**
- `kodekloud_aim` - Username
- `@'%'` - Allow connections from any host
- `IDENTIFIED BY` - Set password
- `Rc5C9EyvbU` - User password

**Expected output:**
```
Query OK, 0 rows affected (0.00 sec)
```

---

### Step 8: Grant Permissions

```sql
GRANT ALL PRIVILEGES ON kodekloud_db8.* TO 'kodekloud_aim'@'%';
```

**What it grants:**
- SELECT, INSERT, UPDATE, DELETE
- CREATE, DROP, ALTER
- INDEX, REFERENCES
- All operations on `kodekloud_db8` database

**Expected output:**
```
Query OK, 0 rows affected (0.00 sec)
```

---

### Step 9: Flush Privileges

```sql
FLUSH PRIVILEGES;
```

**What it does:**
- Reloads grant tables
- Applies permission changes immediately

---

### Step 10: Verify Configuration

#### List Databases

```sql
SHOW DATABASES;
```

**Expected output:**
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| kodekloud_db8      |
| mysql              |
| performance_schema |
+--------------------+
```

---

#### List Users

```sql
SELECT User, Host FROM mysql.user;
```

**Look for:**
```
+----------------+------+
| User           | Host |
+----------------+------+
| kodekloud_aim  | %    |
| root           | localhost |
+----------------+------+
```

---

#### Check Permissions

```sql
SHOW GRANTS FOR 'kodekloud_aim'@'%';
```

**Expected output:**
```
GRANT ALL PRIVILEGES ON `kodekloud_db8`.* TO 'kodekloud_aim'@'%'
```

---

### Step 11: Exit MariaDB

```sql
exit;
```

---

## 🔍 Verification and Testing

### Test Database Connection from App Server

**On any app server:**

```bash
mysql -h stdb01 -u kodekloud_aim -p kodekloud_db8
# Password: Rc5C9EyvbU
```

**Expected:**
```
Welcome to the MariaDB monitor.
MariaDB [kodekloud_db8]>
```

**Test query:**
```sql
SELECT DATABASE(), USER();
```

**Expected output:**
```
+----------------+------------------------+
| DATABASE()     | USER()                 |
+----------------+------------------------+
| kodekloud_db8  | kodekloud_aim@stapp01  |
+----------------+------------------------+
```

---

### Create Test PHP File

**On app server:**

```bash
cat > /var/www/html/db_test.php << 'EOF'
<?php
$servername = "stdb01";
$username = "kodekloud_aim";
$password = "Rc5C9EyvbU";
$dbname = "kodekloud_db8";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
echo "App is able to connect to the database using user kodekloud_aim";
$conn->close();
?>
EOF
```

---

### Test via Browser or Curl

```bash
curl http://stapp01:6200/db_test.php
```

**Expected output:**
```
App is able to connect to the database using user kodekloud_aim
```

✅ **Success!** Application can connect to database

---

## 📊 Complete Workflow

```
App Servers (1-3):
1. Install Apache + PHP
   ↓
2. Configure port 6200
   ↓
3. Start and enable Apache
   ↓
4. Verify service running
   ↓

Database Server:
5. Install MariaDB
   ↓
6. Secure installation
   ↓
7. Create database
   ↓
8. Create user with password
   ↓
9. Grant all privileges
   ↓
10. Flush privileges
   ↓

Testing:
11. Test database connection
   ↓
12. Test PHP connectivity
   ↓
13. Access via load balancer
   ↓
✅ LAMP stack operational
```

---

## ✅ Verification Checklist

### App Servers (All 3)
- [ ] Apache installed
- [ ] PHP installed with MySQL support
- [ ] Apache listening on port 6200
- [ ] Apache enabled on boot
- [ ] Apache service running
- [ ] PHP working (phpinfo test)
- [ ] Firewall configured (if needed)

### Database Server
- [ ] MariaDB installed
- [ ] MariaDB service running
- [ ] MariaDB enabled on boot
- [ ] Root password set
- [ ] Security configuration completed
- [ ] Database `kodekloud_db8` created
- [ ] User `kodekloud_aim` created
- [ ] All privileges granted
- [ ] Privileges flushed

### Integration Testing
- [ ] PHP can connect to MySQL from app servers
- [ ] Test page shows success message
- [ ] Website accessible via load balancer
- [ ] No connection errors

---

## 🔗 Related Commands

```bash
# Apache
sudo systemctl status httpd
sudo systemctl restart httpd
sudo apachectl configtest
sudo apachectl -S    # Show virtual hosts

# PHP
php -v
php -m    # List modules
php -i    # PHP info

# MariaDB
sudo systemctl status mariadb
mysql -V
mysql -u root -p

# Testing
curl http://localhost:6200
mysql -h hostname -u user -p database
ss -tulpn | grep 6200

# Logs
sudo tail -f /var/log/httpd/error_log
sudo tail -f /var/log/httpd/access_log
sudo tail -f /var/log/mariadb/mariadb.log
```

---

## 🛠️ Troubleshooting

### Issue: Apache won't start

**Check logs:**
```bash
sudo journalctl -u httpd -n 50
sudo tail -f /var/log/httpd/error_log
```

**Common causes:**
- Port already in use
- Configuration syntax error
- SELinux blocking

---

### Issue: Can't connect to database

**Test from app server:**
```bash
telnet stdb01 3306
```

**Check MariaDB bind address:**
```bash
sudo grep bind-address /etc/my.cnf
```

**Should be:**
```
bind-address = 0.0.0.0
```

**Or comment out:**
```
# bind-address = 127.0.0.1
```

**Restart MariaDB:**
```bash
sudo systemctl restart mariadb
```

---

### Issue: Permission denied for user

**Re-grant permissions:**
```sql
GRANT ALL PRIVILEGES ON kodekloud_db8.* TO 'kodekloud_aim'@'%';
FLUSH PRIVILEGES;
```

---

### Issue: PHP not processing

**Check PHP module:**
```bash
sudo httpd -M | grep php
```

**Restart Apache:**
```bash
sudo systemctl restart httpd
```

---

## 💡 Best Practices

### 1. Security

```bash
# Use strong passwords
# Limit database user host
CREATE USER 'user'@'specific_ip' IDENTIFIED BY 'password';

# Regular updates
sudo yum update -y
```

### 2. Performance

```php
# Enable PHP OpCache in php.ini
opcache.enable=1
opcache.memory_consumption=128
```

### 3. Monitoring

```bash
# Monitor Apache
sudo tail -f /var/log/httpd/access_log

# Monitor MySQL
mysqladmin -u root -p processlist
```

### 4. Backups

```bash
# Backup database
mysqldump -u root -p kodekloud_db8 > backup.sql

# Restore database
mysql -u root -p kodekloud_db8 < backup.sql
```

---

**Day 18 Complete!** 🔧✨