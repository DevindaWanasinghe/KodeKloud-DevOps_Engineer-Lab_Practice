# Day 11: Install and Configure Tomcat Server

## Task Overview
Install Apache Tomcat 9 on App Server 3 and deploy a web application (ROOT.war) accessible on port 3002.

**Components:**
- Apache Tomcat 9.0.84
- Java 11 (OpenJDK)
- Custom web application (ROOT.war)
- Port: 3002

---

## What is Apache Tomcat?

**Apache Tomcat = Java web server and servlet container**

**Key Features:**
- Runs Java web applications (.war files)
- Implements Java Servlet and JSP specifications
- Lightweight and easy to configure
- Open-source Apache project

**Common Use Cases:**
- Java web applications
- REST API servers
- Enterprise applications
- Microservices

---

## Server Information

| Server | IP Address | Username | Password |
|--------|------------|----------|----------|
| Jump Host | jump_host.stratos.xfusioncorp.com | thor | mjolnir123 |
| App Server 3 | 172.16.238.12 | steve | Am3ric@ |

**File Location:**
- Source: `/tmp/ROOT.war` (on jump host)
- Destination: `/opt/tomcat/webapps/` (on App Server 3)

---

## 📝 Implementation Steps

### Step 1: Copy ROOT.war to App Server

**On jump host:**

```bash
scp /tmp/ROOT.war steve@stapp03:/tmp/
# Password: Am3ric@
```

**Command breakdown:**
- `scp` - Secure copy over SSH
- Source: `/tmp/ROOT.war` on jump host
- Destination: `/tmp/` on App Server 3

---

### Step 2: SSH to App Server 3

```bash
ssh steve@stapp03
# Password: Am3ric@
```

---

### Step 3: Install Java

```bash
sudo yum install -y java-11-openjdk-devel
```

**Verify installation:**
```bash
java -version
```

**Expected output:**
```
openjdk version "11.0.21" 2023-10-17 LTS
OpenJDK Runtime Environment (Red_Hat-11.0.21.0.9-2.el8) (build 11.0.21+9-LTS)
OpenJDK 64-Bit Server VM (Red_Hat-11.0.21.0.9-2.el8) (build 11.0.21+9-LTS, mixed mode, sharing)
```

**Why Java 11?**
- Tomcat 9 requires Java 8 or higher
- Java 11 is LTS (Long Term Support)
- Widely compatible and stable

---

### Step 4: Download and Prepare Tomcat

#### Create Installation Directory

```bash
sudo mkdir -p /opt/tomcat
cd /opt
```

#### Download Tomcat 9.0.84

```bash
sudo wget https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.84/bin/apache-tomcat-9.0.84.tar.gz
```

**Why this URL?**
- Official Apache archive
- Specific version (reproducible)
- Reliable download source

---

### Step 5: Extract Tomcat

```bash
sudo tar xzf apache-tomcat-9.0.84.tar.gz -C /opt/tomcat --strip-components=1
```

**Command breakdown:**
- `tar xzf` - Extract gzipped tarball
- `-C /opt/tomcat` - Extract to this directory
- `--strip-components=1` - Remove top-level folder (avoid nested directories)

**Result:**
```
/opt/tomcat/
├── bin/          (startup/shutdown scripts)
├── conf/         (configuration files)
├── lib/          (Java libraries)
├── logs/         (log files)
├── temp/         (temporary files)
├── webapps/      (web applications)
└── work/         (compiled JSPs)
```

---

### Step 6: Set Permissions

```bash
# Change ownership to current user (lab convenience)
sudo chown -R steve:steve /opt/tomcat

# Make bin directory accessible
sudo chmod o+rx /opt/tomcat/bin

# Make scripts executable
chmod +x /opt/tomcat/bin/*.sh
```

**Why this matters:**
- Prevents "Permission denied" errors
- Allows running startup/shutdown scripts
- Simplifies management in lab environment

**Production Note:** In production, use dedicated `tomcat` user instead

---

### Step 7: Configure Port (Edit server.xml)

```bash
sudo vi /opt/tomcat/conf/server.xml
```

**Find this line:**
```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           maxParameterCount="1000" />
```

**Change to:**
```xml
<Connector port="3002" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           maxParameterCount="1000" />
```

**Save and exit:**
- Press `Esc`, type `:wq`, press `Enter`

**What it does:**
- Changes Tomcat HTTP port from 8080 to 3002
- All web requests will use port 3002

---

### Step 8: Set Java Environment Variables (If Needed)

#### Find Java Location

```bash
readlink -f $(which java)
```

**Example output:**
```
/usr/lib/jvm/java-11-openjdk-11.0.21.0.9-2.el8.x86_64/bin/java
```

#### Set JAVA_HOME

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk
export JRE_HOME=$JAVA_HOME
```

#### Make Permanent

```bash
echo "export JAVA_HOME=/usr/lib/jvm/java-11-openjdk" >> ~/.bash_profile
echo "export JRE_HOME=$JAVA_HOME" >> ~/.bash_profile
source ~/.bash_profile
```

**What it does:**
- Points Tomcat to Java installation
- Persists across login sessions

---

### Step 9: Deploy ROOT.war

#### Stop Tomcat (if running)

```bash
sudo /opt/tomcat/bin/shutdown.sh
```

#### Remove Existing ROOT

```bash
sudo rm -rf /opt/tomcat/webapps/ROOT
```

**Why?**
- Ensures clean deployment
- Prevents conflicts with default Tomcat page
- Forces fresh extraction of ROOT.war

#### Copy WAR File

```bash
sudo cp /tmp/ROOT.war /opt/tomcat/webapps/
```

#### Set Permissions

```bash
sudo chmod 644 /opt/tomcat/webapps/ROOT.war
sudo chown steve:steve /opt/tomcat/webapps/ROOT.war
```

**What happens on startup:**
- Tomcat detects ROOT.war
- Automatically extracts to `webapps/ROOT/`
- Application becomes accessible at root URL (`/`)

---

### Step 10: Start Tomcat

```bash
sudo /opt/tomcat/bin/startup.sh
```

**Expected output:**
```
Using CATALINA_BASE:   /opt/tomcat
Using CATALINA_HOME:   /opt/tomcat
Using CATALINA_TMPDIR: /opt/tomcat/temp
Using JRE_HOME:        /usr/lib/jvm/java-11-openjdk
Using CLASSPATH:       /opt/tomcat/bin/bootstrap.jar:/opt/tomcat/bin/tomcat-juli.jar
Tomcat started.
```

---

### Step 11: Verify Deployment

#### Test Locally on App Server

```bash
curl http://localhost:3002
```

#### Test from Jump Host

```bash
curl http://stapp03:3002
```

**Expected result:**
- ✅ HTML content from your application
- ❌ NOT the default Tomcat welcome page

**Success indicators:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Your Application</title>
...
```

---

## 🔍 Verification Commands

### Check Tomcat Process

```bash
ps -ef | grep tomcat
```

**Expected output:**
```
steve     1234     1  0 10:30 ?        00:00:05 /usr/lib/jvm/java-11-openjdk/bin/java ... org.apache.catalina.startup.Bootstrap start
```

---

### Check Port 3002 Listening

```bash
sudo ss -tulnp | grep 3002
```

**Or:**
```bash
sudo netstat -tulnp | grep 3002
```

**Expected output:**
```
tcp6       0      0 :::3002                 :::*                    LISTEN      1234/java
```

---

### Check Deployment Logs

```bash
sudo tail -n 50 /opt/tomcat/logs/catalina.out
```

**Look for:**
```
INFO [main] org.apache.catalina.startup.Catalina.start Server startup in [2345] milliseconds
```

---

### Check Application Deployment

```bash
ls -l /opt/tomcat/webapps/
```

**Expected output:**
```
drwxr-xr-x 5 steve steve  4096 Dec 26 10:30 ROOT
-rw-r--r-- 1 steve steve 12345 Dec 26 10:25 ROOT.war
```

**Both files present:**
- ✅ `ROOT.war` - Compressed application
- ✅ `ROOT/` - Extracted application directory

---

## 🛠️ Troubleshooting

### Issue: Tomcat shows default page instead of application

**Cause:** Existing ROOT directory not removed

**Solution:**
```bash
sudo /opt/tomcat/bin/shutdown.sh
sudo rm -rf /opt/tomcat/webapps/ROOT
sudo /opt/tomcat/bin/startup.sh
```

---

### Issue: JAVA_HOME not set

**Error in logs:**
```
Neither the JAVA_HOME nor the JRE_HOME environment variable is defined
```

**Solution:**
```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk
export JRE_HOME=$JAVA_HOME
```

---

### Issue: Permission denied on scripts

**Solution:**
```bash
sudo chown -R steve:steve /opt/tomcat
chmod +x /opt/tomcat/bin/*.sh
```

---

### Issue: Port already in use

**Check what's using port 3002:**
```bash
sudo ss -tulnp | grep 3002
```

**Kill conflicting process:**
```bash
sudo kill -9 <PID>
```

---

### Issue: Cannot connect from outside

**Check firewall:**
```bash
sudo firewall-cmd --list-ports
```

**Add port 3002:**
```bash
sudo firewall-cmd --add-port=3002/tcp --permanent
sudo firewall-cmd --reload
```

---

## 🔄 Optional: Create systemd Service

For automatic startup on boot.

### Create Service File

```bash
sudo vi /etc/systemd/system/tomcat.service
```

**Add content:**
```ini
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking
User=steve
Group=steve

Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat
Environment=JAVA_HOME=/usr/lib/jvm/java-11-openjdk

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
```

### Enable and Start Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable tomcat
sudo systemctl start tomcat
sudo systemctl status tomcat
```

### Service Management Commands

```bash
# Start Tomcat
sudo systemctl start tomcat

# Stop Tomcat
sudo systemctl stop tomcat

# Restart Tomcat
sudo systemctl restart tomcat

# Check status
sudo systemctl status tomcat

# View logs
sudo journalctl -u tomcat -f
```

---

## 📊 Complete Workflow Summary

```
1. Copy ROOT.war from jump host → app server
   ↓
2. SSH to app server
   ↓
3. Install Java 11
   ↓
4. Download Tomcat 9.0.84
   ↓
5. Extract to /opt/tomcat
   ↓
6. Set permissions
   ↓
7. Configure port 3002 (server.xml)
   ↓
8. Set JAVA_HOME (if needed)
   ↓
9. Deploy ROOT.war to webapps/
   ↓
10. Start Tomcat
   ↓
11. Verify with curl
   ↓
✅ Application accessible on port 3002
```

---

## 🎯 Key Takeaways

1. **Tomcat requires Java** - Install Java before Tomcat
2. **Port configuration** - Edit `server.xml` for custom ports
3. **ROOT.war deployment** - Becomes root context (`/`)
4. **Remove existing ROOT** - Prevents conflicts
5. **Check logs** - `catalina.out` shows startup/errors
6. **Permissions matter** - Scripts must be executable
7. **JAVA_HOME required** - Points Tomcat to Java installation

---

## 🔗 Related Commands

```bash
# Tomcat management
/opt/tomcat/bin/startup.sh      # Start Tomcat
/opt/tomcat/bin/shutdown.sh     # Stop Tomcat
/opt/tomcat/bin/version.sh      # Show Tomcat version

# Process checks
ps -ef | grep tomcat
ps aux | grep java

# Port checks
sudo ss -tulnp | grep 3002
sudo netstat -tulnp | grep 3002
lsof -i :3002

# Log viewing
tail -f /opt/tomcat/logs/catalina.out
tail -f /opt/tomcat/logs/localhost.*.log
tail -f /opt/tomcat/logs/host-manager.*.log

# Application checks
ls -la /opt/tomcat/webapps/
curl http://localhost:3002

# Java checks
java -version
echo $JAVA_HOME
which java
readlink -f $(which java)
```

---

## 💡 Best Practices

### 1. Use Dedicated User (Production)

```bash
# Create tomcat user
sudo useradd -r -m -U -d /opt/tomcat -s /bin/false tomcat

# Set ownership
sudo chown -R tomcat:tomcat /opt/tomcat
```

### 2. Configure Memory Settings

```bash
# Edit catalina.sh or create setenv.sh
cat > /opt/tomcat/bin/setenv.sh << 'EOF'
CATALINA_OPTS="-Xms512M -Xmx1024M -XX:MaxPermSize=256M"
EOF
chmod +x /opt/tomcat/bin/setenv.sh
```

### 3. Enable Security Manager

```bash
# Start with security manager
/opt/tomcat/bin/startup.sh -security
```

### 4. Regular Updates

```bash
# Check for updates
# Download new version
# Extract and replace
# Test before production
```

### 5. Monitor Logs

```bash
# Set up log rotation
cat > /etc/logrotate.d/tomcat << 'EOF'
/opt/tomcat/logs/*.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
}
EOF
```

---

## 📚 Directory Structure Reference

```
/opt/tomcat/
├── bin/                    # Startup/shutdown scripts
│   ├── startup.sh         # Start Tomcat
│   ├── shutdown.sh        # Stop Tomcat
│   ├── catalina.sh        # Main control script
│   └── setenv.sh          # Environment variables (optional)
├── conf/                  # Configuration files
│   ├── server.xml         # Main config (ports, connectors)
│   ├── web.xml            # Web application defaults
│   ├── context.xml        # Context configuration
│   └── tomcat-users.xml   # User authentication
├── lib/                   # Java libraries
├── logs/                  # Log files
│   ├── catalina.out       # Main log file
│   └── localhost.*.log    # Application logs
├── webapps/               # Web applications
│   ├── ROOT/              # Default application (extracted)
│   └── ROOT.war           # Application package
├── temp/                  # Temporary files
└── work/                  # Compiled JSPs
```

---

## 🔍 Quick Troubleshooting Checklist

- [ ] Java installed? (`java -version`)
- [ ] Tomcat process running? (`ps -ef | grep tomcat`)
- [ ] Port 3002 listening? (`ss -tulnp | grep 3002`)
- [ ] ROOT.war in webapps? (`ls /opt/tomcat/webapps/`)
- [ ] ROOT directory extracted? (`ls /opt/tomcat/webapps/ROOT/`)
- [ ] Check logs for errors? (`tail /opt/tomcat/logs/catalina.out`)
- [ ] JAVA_HOME set? (`echo $JAVA_HOME`)
- [ ] Permissions correct? (`ls -la /opt/tomcat/bin/`)
- [ ] Firewall allows 3002? (`firewall-cmd --list-ports`)
- [ ] Application responds? (`curl http://localhost:3002`)

---

**Day 11 Complete!** 🌐✨