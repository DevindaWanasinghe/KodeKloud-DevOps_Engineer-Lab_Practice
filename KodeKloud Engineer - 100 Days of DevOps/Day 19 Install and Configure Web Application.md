# Day 19: Install and Configure Web Application

## Task Overview
Install Apache web server and configure it to host two static websites on App Server 3 with custom port and URL paths.

**Requirements:**
1. Install Apache (httpd) on App Server 3
2. Configure Apache to listen on port 3001
3. Set up two websites: `blog` and `cluster`
4. Blog accessible at: `http://localhost:3001/blog/`
5. Cluster accessible at: `http://localhost:3001/cluster/`
6. Website files located on jump host: `/home/thor/blog` and `/home/thor/cluster`

---

## What are Static Websites?

**Static Website = Pre-built HTML/CSS/JS files served directly**

**Characteristics:**
- No server-side processing
- No database queries
- Fast loading times
- Simple to host
- Low resource usage

**vs Dynamic Websites:**
- **Static:** Same content for everyone
- **Dynamic:** Content changes based on user/database

**Common Static Site Generators:**
- Jekyll, Hugo, Gatsby
- Plain HTML/CSS/JS

---

## Server Information

| Server | IP Address | Username | Password |
|--------|------------|----------|----------|
| Jump Host | - | thor | - |
| App Server 3 | 172.16.238.12 | banner | BigGr33n |

**Configuration:**
- Apache Port: **3001**
- Website 1: `/blog/` → `/var/www/html/blog/`
- Website 2: `/cluster/` → `/var/www/html/cluster/`
- Source: `/home/thor/blog` and `/home/thor/cluster` (jump host)

---

## 📝 Implementation Steps

### Step 1: Connect to App Server 3

```bash
ssh banner@stapp03
# Password: BigGr33n
```

**Or using IP:**
```bash
ssh banner@172.16.238.12
```

**First connection prompt:**
```
Are you sure you want to continue connecting (yes/no)? yes
```

---

### Step 2: Install Apache

```bash
sudo yum install -y httpd
```

**What gets installed:**
- Apache HTTP Server (httpd)
- Required dependencies
- Configuration files in `/etc/httpd/`
- Default document root: `/var/www/html/`

**Verify installation:**
```bash
httpd -v
```

**Expected output:**
```
Server version: Apache/2.4.6 (CentOS)
```

---

### Step 3: Start and Enable Apache

```bash
# Enable Apache to start on boot
sudo systemctl enable httpd

# Start Apache service
sudo systemctl start httpd

# Check status
sudo systemctl status httpd
```

**Expected output:**
```
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled)
   Active: active (running)
```

---

### Step 4: Copy Website Files from Jump Host

**On jump host (as thor):**

```bash
# Copy blog directory
scp -r /home/thor/blog banner@stapp03:~/

# Copy cluster directory
scp -r /home/thor/cluster banner@stapp03:~/
```

**Command breakdown:**
- `scp` - Secure copy (SSH-based file transfer)
- `-r` - Recursive (copy entire directory)
- `/home/thor/blog` - Source directory
- `banner@stapp03:~/` - Destination (banner's home directory)

**When prompted, enter password:** `BigGr33n`

**What happens:**
- Files copied to `/home/banner/blog/`
- Files copied to `/home/banner/cluster/`

---

### Step 5: Move Website Files to Apache Directory

**On App Server 3 (as banner):**

```bash
# Move both directories to Apache document root
sudo mv ~/blog ~/cluster /var/www/html/
```

**Command breakdown:**
- `mv` - Move command
- `~/blog ~/cluster` - Source directories (home directory)
- `/var/www/html/` - Destination (Apache document root)

**Understanding `~` (tilde):**

| User | Home Directory | `~` Expands To |
|------|----------------|----------------|
| root | /root | /root |
| banner | /home/banner | /home/banner |
| steve | /home/steve | /home/steve |

---

### Step 6: Verify Files Moved

```bash
ls -la /var/www/html/
```

**Expected output:**
```
drwxr-xr-x  2 banner banner 4096 Dec 26 11:00 blog
drwxr-xr-x  2 banner banner 4096 Dec 26 11:00 cluster
```

**Check content:**
```bash
ls /var/www/html/blog/
ls /var/www/html/cluster/
```

**Should show:**
```
index.html
```

---

### Step 7: Configure Apache Port and Aliases

#### Backup Original Configuration

```bash
sudo cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.backup
```

#### Edit Apache Configuration

```bash
sudo vi /etc/httpd/conf/httpd.conf
```

#### Change Listen Port

**Find this line:**
```apache
Listen 80
```

**Change to:**
```apache
Listen 3001
```

#### Add Website Aliases

**Add at the end of the file:**

```apache
# Blog Website Alias
Alias /blog /var/www/html/blog
<Directory /var/www/html/blog>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>

# Cluster Website Alias
Alias /cluster /var/www/html/cluster
<Directory /var/www/html/cluster>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

### Configuration Explained

#### Listen Directive

```apache
Listen 3001
```

**What it does:**
- Tells Apache to listen on port 3001
- Replaces default port 80

#### Alias Directive

```apache
Alias /blog /var/www/html/blog
```

**What it does:**
- Maps URL path `/blog/` to filesystem path `/var/www/html/blog/`
- Browser request: `http://localhost:3001/blog/`
- Apache serves: `/var/www/html/blog/index.html`

#### Directory Block

```apache
<Directory /var/www/html/blog>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

**Directive breakdown:**

| Directive | Value | Meaning |
|-----------|-------|---------|
| `Options Indexes` | | Show directory listing if no index.html |
| `Options FollowSymLinks` | | Follow symbolic links |
| `AllowOverride None` | | Don't allow .htaccess overrides |
| `Require all granted` | | Allow access from everyone |

---

### Step 8: Test Configuration Syntax

```bash
sudo apachectl configtest
```

**Expected output:**
```
Syntax OK
```

**If errors:**
- Check for typos in paths
- Verify closing tags `</Directory>`
- Ensure quotes are matched

---

### Step 9: Restart Apache

```bash
sudo systemctl restart httpd
```

**Verify restart:**
```bash
sudo systemctl status httpd
```

**Check port listening:**
```bash
sudo ss -tulpn | grep httpd
```

**Expected output:**
```
tcp   LISTEN  0   128   *:3001   *:*   users:(("httpd",pid=1234))
```

---

### Step 10: Test Websites Locally

#### Test Blog Website

```bash
curl http://localhost:3001/blog/
```

**Expected output:**
```html
<h1>KodeKloud</h1>
<p>This is a sample page for our blog website</p>
```

---

#### Test Cluster Website

```bash
curl http://localhost:3001/cluster/
```

**Expected output:**
```html
<h1>KodeKloud</h1>
<p>This is a sample page for our cluster website</p>
```

---

### Step 11: Configure Firewall (If Needed)

```bash
sudo firewall-cmd --permanent --add-port=3001/tcp
sudo firewall-cmd --reload
```

---

## 📊 Complete Workflow

```
1. SSH to App Server 3
   ↓
2. Install Apache (httpd)
   ↓
3. Start and enable Apache
   ↓
4. Copy website files from jump host (scp)
   ↓
5. Move files to /var/www/html/
   ↓
6. Backup Apache config
   ↓
7. Change Listen port to 3001
   ↓
8. Add Alias directives for both sites
   ↓
9. Add Directory permissions
   ↓
10. Test configuration syntax
   ↓
11. Restart Apache
   ↓
12. Test both websites with curl
   ↓
✅ Both websites operational
```

---

## 🎯 URL to Filesystem Mapping

### How Apache Resolves URLs

```
Browser Request: http://localhost:3001/blog/
                                      ↓
                        Apache sees: /blog/
                                      ↓
                  Alias directive maps to: /var/www/html/blog/
                                      ↓
                         Apache serves: /var/www/html/blog/index.html
```

**Visual representation:**

| URL Path | Filesystem Path |
|----------|-----------------|
| `/` | `/var/www/html/` |
| `/blog/` | `/var/www/html/blog/` |
| `/cluster/` | `/var/www/html/cluster/` |
| `/blog/index.html` | `/var/www/html/blog/index.html` |
| `/cluster/index.html` | `/var/www/html/cluster/index.html` |

---

## ✅ Verification Checklist

- [ ] Apache installed successfully
- [ ] Apache enabled on boot
- [ ] Apache service running
- [ ] Website files copied from jump host
- [ ] Files moved to `/var/www/html/`
- [ ] Blog directory exists: `/var/www/html/blog/`
- [ ] Cluster directory exists: `/var/www/html/cluster/`
- [ ] Both directories contain `index.html`
- [ ] Apache configuration backed up
- [ ] Listen port changed to 3001
- [ ] Alias for `/blog/` added
- [ ] Alias for `/cluster/` added
- [ ] Directory blocks configured
- [ ] Configuration syntax valid
- [ ] Apache restarted successfully
- [ ] Port 3001 listening
- [ ] Blog accessible via curl
- [ ] Cluster accessible via curl
- [ ] Firewall configured (if needed)

---

## 🔗 Related Commands

```bash
# Apache service
sudo systemctl status httpd
sudo systemctl start httpd
sudo systemctl stop httpd
sudo systemctl restart httpd
sudo systemctl reload httpd
sudo systemctl enable httpd

# Configuration
sudo apachectl configtest
sudo apachectl -S        # Show virtual hosts
sudo apachectl -M        # Show loaded modules

# File operations
scp -r source/ user@host:destination/
ls -la /var/www/html/
sudo mv source destination
sudo cp source destination

# Testing
curl http://localhost:3001/blog/
curl -I http://localhost:3001/blog/
wget http://localhost:3001/blog/

# Port checking
sudo ss -tulpn | grep 3001
sudo netstat -tulpn | grep 3001
sudo lsof -i :3001

# Logs
sudo tail -f /var/log/httpd/access_log
sudo tail -f /var/log/httpd/error_log
```

---

## 🛠️ Troubleshooting

### Issue: scp permission denied

**Error:**
```
Permission denied (publickey,password)
```

**Solution:**
- Verify username is correct
- Check password: `BigGr33n`
- Ensure SSH access is allowed

---

### Issue: mv permission denied

**Error:**
```
mv: cannot move 'blog': Permission denied
```

**Solution:**
```bash
sudo mv ~/blog ~/cluster /var/www/html/
```

**Or change ownership:**
```bash
sudo chown -R apache:apache /var/www/html/blog
sudo chown -R apache:apache /var/www/html/cluster
```

---

### Issue: 404 Not Found

**Possible causes:**
1. Files not in correct location
2. Missing index.html
3. Wrong Alias configuration

**Check:**
```bash
ls -la /var/www/html/blog/
ls -la /var/www/html/cluster/
```

**Verify Alias:**
```bash
sudo grep -A 3 "Alias /blog" /etc/httpd/conf/httpd.conf
```

---

### Issue: 403 Forbidden

**Cause:** Incorrect permissions

**Solution:**
```bash
# Set proper ownership
sudo chown -R apache:apache /var/www/html/blog
sudo chown -R apache:apache /var/www/html/cluster

# Set proper permissions
sudo chmod -R 755 /var/www/html/blog
sudo chmod -R 755 /var/www/html/cluster

# Ensure Require all granted in config
```

---

### Issue: Connection refused

**Check if Apache is running:**
```bash
sudo systemctl status httpd
```

**Check port listening:**
```bash
sudo ss -tulpn | grep 3001
```

**Check logs:**
```bash
sudo tail -f /var/log/httpd/error_log
```

---

## 💡 Best Practices

### 1. Always Backup Configuration

```bash
sudo cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.$(date +%Y%m%d)
```

### 2. Use Separate Config Files

```bash
# Instead of editing main config
sudo vi /etc/httpd/conf.d/websites.conf
```

**Content:**
```apache
Listen 3001

Alias /blog /var/www/html/blog
<Directory /var/www/html/blog>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>

Alias /cluster /var/www/html/cluster
<Directory /var/www/html/cluster>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

### 3. Set Proper Permissions

```bash
# Files should be 644
find /var/www/html/ -type f -exec chmod 644 {} \;

# Directories should be 755
find /var/www/html/ -type d -exec chmod 755 {} \;

# Owner should be apache
sudo chown -R apache:apache /var/www/html/
```

### 4. Test Before Restarting

```bash
sudo apachectl configtest && sudo systemctl restart httpd
```

### 5. Monitor Logs

```bash
sudo tail -f /var/log/httpd/access_log
```

---

## 📚 Apache Alias vs Virtual Host

### Alias (What we used)

```apache
Alias /blog /var/www/html/blog
```

**Use for:**
- Multiple sites under same domain
- Subdirectories
- Simple setups

**Example URLs:**
- `http://example.com/blog/`
- `http://example.com/cluster/`

---

### Virtual Host (Alternative)

```apache
<VirtualHost *:3001>
    ServerName blog.example.com
    DocumentRoot /var/www/html/blog
</VirtualHost>

<VirtualHost *:3001>
    ServerName cluster.example.com
    DocumentRoot /var/www/html/cluster
</VirtualHost>
```

**Use for:**
- Different domains
- Complete separation
- More complex setups

**Example URLs:**
- `http://blog.example.com/`
- `http://cluster.example.com/`

---

## Testing from Different Locations

### From App Server (localhost)

```bash
curl http://localhost:3001/blog/
curl http://localhost:3001/cluster/
```

### From Jump Host

```bash
curl http://stapp03:3001/blog/
curl http://172.16.238.12:3001/blog/
```

### From Browser

```
http://172.16.238.12:3001/blog/
http://172.16.238.12:3001/cluster/
```

---

**Day 19 Complete!** 🌐✨