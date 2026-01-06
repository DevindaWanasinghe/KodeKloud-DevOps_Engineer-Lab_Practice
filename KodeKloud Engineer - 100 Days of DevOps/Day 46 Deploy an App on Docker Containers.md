# Day 46: Deploy an App on Docker Containers

## Task Overview
Deploy a complete containerized stack with web and database services using Docker Compose.

**Requirements:**
- File: `/opt/sysops/docker-compose.yml` (exact name!)
- Two services: web (PHP-Apache) and DB (MariaDB)
- Specific port mappings and volume mounts
- Custom database user and password
- Server: App Server 1

**⚠️ Common Error:**
```
website is not working on 'http://stapp01:3002' url on App Server 1
```

---

## 🐳 Understanding the Stack

### Architecture

```
Host (App Server 1)
    ↓
Port 3002 → PHP-Apache Container (php_web)
    ↓           - Port 80 (internal)
    ↓           - /var/www/html
    ↓
Port 3306 → MariaDB Container (mysql_web)
                - Port 3306 (internal)
                - /var/lib/mysql
```

### Services Overview

| Service | Container | Image | Host Port | Container Port |
|---------|-----------|-------|-----------|----------------|
| **web** | php_web | php:apache | 3002 | 80 |
| **db** | mysql_web | mariadb:latest | 3306 | 3306 |

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 1 | stapp01 | 172.16.238.10 | tony | Ir0nM@n |

**File Requirements:**
- Location: `/opt/sysops/docker-compose.yml`
- Must be exact filename!
- Access URL: `http://stapp01:3002/`

---

## 📝 Implementation Steps

### Step 1: SSH to App Server 1

```bash
ssh tony@stapp01
# Password: Ir0nM@n
```

**Or using IP:**
```bash
ssh tony@172.16.238.10
# Password: Ir0nM@n
```

**Expected prompt:**
```
[tony@stapp01 ~]$
```

---

### Step 2: Switch to Root

```bash
sudo su -
# Password: Ir0nM@n
```

**Expected prompt:**
```
[root@stapp01 ~]#
```

---

### Step 3: Verify Docker Running

```bash
systemctl status docker
```

**If not running:**
```bash
systemctl start docker
systemctl enable docker
```

---

### Step 4: Create Directory

```bash
mkdir -p /opt/sysops
```

**Verify:**
```bash
ls -ld /opt/sysops
```

**Expected:**
```
drwxr-xr-x 2 root root 4096 Dec 26 12:00 /opt/sysops
```

---

### Step 5: Navigate to Directory

```bash
cd /opt/sysops
```

**Verify:**
```bash
pwd
```

**Expected:**
```
/opt/sysops
```

---

### Step 6: Create Host Volumes

**CRITICAL: Create host directories first!**

```bash
# Create web content directory
mkdir -p /var/www/html

# Set proper permissions
chmod 755 /var/www/html

# Create database directory
mkdir -p /var/lib/mysql

# Set proper permissions
chmod 755 /var/lib/mysql
```

**Why important:**
- Docker needs these directories to exist
- Prevents permission issues
- Ensures proper volume mounting

---

### Step 7: Create Test Index File

```bash
# Create a simple test page
cat > /var/www/html/index.php <<'EOF'
<?php
echo "<h1>Welcome to PHP Container!</h1>";
echo "<p>Server: " . gethostname() . "</p>";
echo "<p>PHP Version: " . phpversion() . "</p>";

// Database connection test
$servername = "mysql_web";
$username = "webuser";
$password = "WebUser@123";
$dbname = "database_web";

try {
    $conn = new mysqli($servername, $username, $password, $dbname);
    if ($conn->connect_error) {
        echo "<p style='color:red;'>Database Connection Failed: " . $conn->connect_error . "</p>";
    } else {
        echo "<p style='color:green;'>Database Connected Successfully!</p>";
    }
    $conn->close();
} catch (Exception $e) {
    echo "<p style='color:red;'>Database Error: " . $e->getMessage() . "</p>";
}
?>
EOF
```

---

### Step 8: Create Docker Compose File

```bash
vi /opt/sysops/docker-compose.yml
```

**Press `i` to enter insert mode, then type:**

```yaml
version: '3.8'

services:
  web:
    container_name: php_web
    image: php:8.0-apache
    ports:
      - "3002:80"
    volumes:
      - /var/www/html:/var/www/html
    depends_on:
      - db
    networks:
      - app-network

  db:
    container_name: mysql_web
    image: mariadb:latest
    ports:
      - "3306:3306"
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: RootPass@123
      MYSQL_DATABASE: database_web
      MYSQL_USER: webuser
      MYSQL_PASSWORD: WebUser@123
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

## Understanding the Docker Compose File

### Line-by-Line Breakdown

#### Version

```yaml
version: '3.8'
```

**Purpose:** Compose file format version

**Options:**
- `'3.8'` - Modern, full-featured
- `'3.7'` - Also acceptable
- `'3'` - Basic version 3

---

#### Web Service

```yaml
services:
  web:
    container_name: php_web
    image: php:8.0-apache
    ports:
      - "3002:80"
    volumes:
      - /var/www/html:/var/www/html
    depends_on:
      - db
    networks:
      - app-network
```

---

##### container_name

```yaml
container_name: php_web
```

**Must be exactly:** `php_web`

**Why important:** Task requires specific name

---

##### image

```yaml
image: php:8.0-apache
```

**Options:**

| Tag | Version | Use |
|-----|---------|-----|
| `php:8.0-apache` | PHP 8.0 with Apache | Recommended |
| `php:8.1-apache` | PHP 8.1 with Apache | Also good |
| `php:7.4-apache` | PHP 7.4 with Apache | Works |
| `php:apache` | Latest with Apache |  Version may change |

**Why apache tag:** Includes Apache web server

---

##### ports

```yaml
ports:
  - "3002:80"
```

**Breakdown:**
```
"3002:80"
  │    │
  │    └─ Container port (Apache listens on 80)
  └─ Host port (access via 3002)
```

**Critical:** Must be exactly `3002:80`!

**Common mistake:** `8080:80` or `3000:80` ❌

---

##### volumes

```yaml
volumes:
  - /var/www/html:/var/www/html
```

**Breakdown:**
```
/var/www/html:/var/www/html
│             │
│             └─ Container path (Apache document root)
└─ Host path (web content location)
```

**Both paths are the same here!**

---

##### depends_on

```yaml
depends_on:
  - db
```

**Purpose:**
- Starts `db` before `web`
- Ensures database ready
- Prevents connection errors

**Why needed:** Web app needs database

---

##### networks

```yaml
networks:
  - app-network
```

**Purpose:**
- Connect containers
- Enable name resolution
- `php_web` can reach `mysql_web` by name

---

#### Database Service

```yaml
  db:
    container_name: mysql_web
    image: mariadb:latest
    ports:
      - "3306:3306"
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: RootPass@123
      MYSQL_DATABASE: database_web
      MYSQL_USER: webuser
      MYSQL_PASSWORD: WebUser@123
    networks:
      - app-network
```

---

##### container_name

```yaml
container_name: mysql_web
```

**Must be exactly:** `mysql_web`

---

##### image

```yaml
image: mariadb:latest
```

**Options:**

| Tag | Version | Use |
|-----|---------|-----|
| `mariadb:latest` | Latest stable | Recommended |
| `mariadb:10.11` | Specific version | Also good |
| `mariadb:10.6` | Older stable | Works |

---

##### ports

```yaml
ports:
  - "3306:3306"
```

**Must be exactly:** `3306:3306`

**Why:** Standard MySQL/MariaDB port

---

##### volumes

```yaml
volumes:
  - /var/lib/mysql:/var/lib/mysql
```

**Purpose:**
- Persist database data
- Survives container restarts
- Same path on host and container

---

##### environment

```yaml
environment:
  MYSQL_ROOT_PASSWORD: RootPass@123
  MYSQL_DATABASE: database_web
  MYSQL_USER: webuser
  MYSQL_PASSWORD: WebUser@123
```

---

###### MYSQL_ROOT_PASSWORD

```yaml
MYSQL_ROOT_PASSWORD: RootPass@123
```

**Purpose:** Root user password

**Required:** Yes (MariaDB won't start without it)

**Note:** Can be any complex password

---

###### MYSQL_DATABASE

```yaml
MYSQL_DATABASE: database_web
```

**Must be exactly:** `database_web` (per requirements)

**Purpose:** Creates this database on startup

---

###### MYSQL_USER

```yaml
MYSQL_USER: webuser
```

**Requirements:**
- ✅ Custom user (not root)
- ✅ Any name you choose

**Examples:** `webuser`, `app_user`, `dbadmin`

---

###### MYSQL_PASSWORD

```yaml
MYSQL_PASSWORD: WebUser@123
```

**Requirements:**
- ✅ Complex password
- ✅ Include special characters

**Examples:** `WebUser@123`, `SecureP@ss123`, `C0mpl3x!Pass`

---

#### Networks

```yaml
networks:
  app-network:
    driver: bridge
```

**Purpose:**
- Creates isolated network
- Connects web and db containers
- Enables communication

---

### Step 9: Verify File Created

```bash
cat /opt/sysops/docker-compose.yml
```

**Check for:**
- ✅ Correct indentation (spaces, not tabs!)
- ✅ All required fields present
- ✅ Container names exact: `php_web`, `mysql_web`
- ✅ Ports correct: `3002:80`, `3306:3306`
- ✅ Database name: `database_web`

---

### Step 10: Validate Compose File

```bash
docker compose -f /opt/sysops/docker-compose.yml config
```

**Or:**
```bash
cd /opt/sysops
docker compose config
```

**Should show parsed configuration without errors**

---

### Step 11: Pull Images First (Optional)

```bash
docker pull php:8.0-apache
docker pull mariadb:latest
```

**Why:**
- Faster deployment
- See if images exist
- Check for network issues

---

### Step 12: Deploy the Stack

```bash
cd /opt/sysops
docker compose up -d
```

**Command breakdown:**

| Flag | Purpose |
|------|---------|
| `up` | Create and start containers |
| `-d` | Detached mode (background) |

**Expected output:**
```
[+] Running 3/3
 ✔ Network sysops_app-network  Created
 ✔ Container mysql_web         Started
 ✔ Container php_web           Started
```

---

### Step 13: Verify Containers Running

```bash
docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE            COMMAND                  PORTS                    NAMES
abc123def456   php:8.0-apache   "docker-php-entryp…"     0.0.0.0:3002->80/tcp     php_web
def456ghi789   mariadb:latest   "docker-entrypoint…"     0.0.0.0:3306->3306/tcp   mysql_web
```

**Verify:**
- ✅ Both containers running
- ✅ Names: `php_web`, `mysql_web`
- ✅ Ports: `3002->80`, `3306->3306`
- ✅ Status: `Up`

---

### Step 14: Check Container Logs

```bash
# Check web container
docker logs php_web

# Check database container
docker logs mysql_web
```

**Web logs should show:**
```
Apache/2.4.x (Unix) configured -- resuming normal operations
```

**DB logs should show:**
```
MariaDB init process done. Ready for start up.
mysqld: ready for connections
```

---

### Step 15: Test Web Service

```bash
curl http://localhost:3002/
```

**Expected:** HTML content from `/var/www/html/index.php`

**Or test with IP:**
```bash
curl http://172.16.238.10:3002/
```

**Or test with hostname:**
```bash
curl http://stapp01:3002/
```

---

### Step 16: Test from Host Browser

**If you have browser access:**
```
http://stapp01:3002/
```

**Should show:**
- PHP version
- Server hostname
- Database connection status

---

### Step 17: Check Volumes Mounted

```bash
docker inspect php_web | grep -A 10 Mounts
docker inspect mysql_web | grep -A 10 Mounts
```

**Verify:**
- ✅ `/var/www/html` mounted in php_web
- ✅ `/var/lib/mysql` mounted in mysql_web

---

## 📊 Complete Workflow

```
1. SSH to App Server 1
   ↓
2. Switch to root
   ↓
3. Verify Docker running
   ↓
4. Create /opt/sysops directory
   ↓
5. Create host volume directories
   ↓
6. Create test index.php file
   ↓
7. Create docker-compose.yml
   ↓
8. Add web service configuration
   ↓
9. Add db service configuration
   ↓
10. Add networks configuration
   ↓
11. Save file
   ↓
12. Validate compose file
   ↓
13. Pull images (optional)
   ↓
14. Deploy stack (compose up -d)
   ↓
15. Verify containers running
   ↓
16. Check logs
   ↓
17. Test with curl
   ↓
✅ App accessible on port 3002
```

---

## ✅ Verification Checklist

- [ ] SSH access to App Server 1
- [ ] Docker service running
- [ ] Directory /opt/sysops created
- [ ] Host volumes /var/www/html created
- [ ] Host volumes /var/lib/mysql created
- [ ] File docker-compose.yml created
- [ ] File location exactly /opt/sysops/docker-compose.yml
- [ ] Web service: container_name is php_web
- [ ] Web service: image php:apache
- [ ] Web service: ports 3002:80
- [ ] DB service: container_name is mysql_web
- [ ] DB service: image mariadb:latest
- [ ] DB service: ports 3306:3306
- [ ] DB service: MYSQL_DATABASE is database_web
- [ ] DB service: custom user (not root)
- [ ] DB service: complex password
- [ ] Compose file validated
- [ ] Stack deployed successfully
- [ ] Both containers running
- [ ] curl localhost:3002 works
- [ ] curl stapp01:3002 works

---

## 🛠️ Troubleshooting Common Errors

### Error: "website is not working on http://stapp01:3002"

**Causes:**

1. **Wrong port mapping**
```yaml
# ❌ Wrong
ports:
  - "8080:80"

# ✅ Correct
ports:
  - "3002:80"
```

---

2. **Container not running**
```bash
# Check status
docker ps

# If not running, check logs
docker logs php_web
```

---

3. **No content in /var/www/html**
```bash
# Check if directory exists
ls -la /var/www/html/

# Create test file
echo "<?php phpinfo(); ?>" > /var/www/html/index.php
```

---

4. **Wrong container name**
```yaml
# ❌ Wrong
container_name: phpweb

# ✅ Correct
container_name: php_web
```

---

5. **File location wrong**
```bash
# ❌ Wrong
/opt/docker-compose.yml

# ✅ Correct
/opt/sysops/docker-compose.yml
```

---

### Error: Container exits immediately

**Check logs:**
```bash
docker logs php_web
docker logs mysql_web
```

**Common causes:**

1. **Missing MYSQL_ROOT_PASSWORD**
```yaml
# ❌ Missing
environment:
  MYSQL_DATABASE: database_web

# ✅ Correct
environment:
  MYSQL_ROOT_PASSWORD: RootPass@123
  MYSQL_DATABASE: database_web
```

---

2. **Port conflict**
```bash
# Check if port in use
netstat -tulpn | grep 3002
netstat -tulpn | grep 3306

# Kill conflicting process or use different port
```

---

### Error: Database connection failed

**Reasons:**

1. **Wrong hostname**
```php
// ❌ Wrong
$servername = "localhost";

// ✅ Correct
$servername = "mysql_web";
```

---

2. **Database not ready**
```bash
# Wait for database to initialize
docker logs mysql_web | grep "ready for connections"

# May take 30-60 seconds first time
```

---

3. **Wrong credentials**
```php
// Must match docker-compose.yml
$username = "webuser";
$password = "WebUser@123";
$dbname = "database_web";
```

---

### Error: Volume permission denied

```bash
# Fix permissions
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---

## 💡 Best Practices

### 1. Always Create Host Directories First

```bash
# ✅ Good
mkdir -p /var/www/html
mkdir -p /var/lib/mysql
docker compose up -d

# ❌ Bad
docker compose up -d
# Directories auto-created with wrong permissions
```

---

### 2. Use Specific Image Tags

```yaml
# ✅ Good
image: php:8.0-apache
image: mariadb:10.11

# ⚠️ Acceptable
image: php:apache
image: mariadb:latest
```

---

### 3. Always Set depends_on

```yaml
# ✅ Good
web:
  depends_on:
    - db

# ❌ Bad
web:
  # No depends_on
  # Web may start before DB ready
```

---

### 4. Use Networks

```yaml
# ✅ Good
networks:
  - app-network

# ⚠️ Works but not ideal
# No explicit network
```

---

### 5. Test Incrementally

```bash
# 1. Validate file
docker compose config

# 2. Start services
docker compose up -d

# 3. Check containers
docker ps

# 4. Check logs
docker logs php_web

# 5. Test connectivity
curl localhost:3002
```

---

## 🎯 Key Takeaways

1. **Exact filename:** `/opt/sysops/docker-compose.yml`
2. **Exact container names:** `php_web`, `mysql_web`
3. **Exact port for web:** `3002:80`
4. **Create host directories** before deploying
5. **Use depends_on** for service order
6. **Test with curl** before finishing
7. **Check logs** if issues occur
8. **MYSQL_ROOT_PASSWORD** is required
9. **Custom user** (not root) for database
10. **Access via:** `http://stapp01:3002/`

---

**Day 46 Complete!** 🚀✨

**Remember:** Create host directories first, use exact names and ports, and always test with curl before clicking FINISH!