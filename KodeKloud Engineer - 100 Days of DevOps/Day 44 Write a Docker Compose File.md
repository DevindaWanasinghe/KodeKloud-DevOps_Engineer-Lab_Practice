# Day 44: Write a Docker Compose File

## Task Overview
Create a Docker Compose file to deploy an Apache httpd container with port and volume mapping for hosting static website content.

**Requirements:**
- File: `/opt/docker/docker-compose.yml`
- Container name: `httpd`
- Image: `httpd:latest`
- Port mapping: Host 6000 → Container 80
- Volume mapping: `/opt/security` → `/usr/local/apache2/htdocs`
- Server: App Server 3

---

## 🐳 What is Docker Compose?

**Docker Compose = Tool for defining and running multi-container Docker applications**

**Purpose:**
- Define services in YAML file
- Manage multiple containers
- Simplified deployment
- Easy configuration
- Version control friendly

**vs docker run:**

| Aspect | docker run | Docker Compose |
|--------|------------|----------------|
| **Command** | Long, complex | Simple |
| **Persistence** | Command-line only | YAML file |
| **Multi-container** | Multiple commands | Single file |
| **Reproducibility** | Hard to reproduce | Easy to share |

---

## Docker Compose vs Docker Run

### Using docker run (Old Way)

```bash
docker run -d \
  --name httpd \
  -p 6000:80 \
  -v /opt/security:/usr/local/apache2/htdocs \
  httpd:latest
```

**Problems:**
- Long command
- Hard to remember
- No configuration file
- Difficult to share

---

### Using Docker Compose (Better Way)

```yaml
version: '3'
services:
  httpd-service:
    image: httpd:latest
    container_name: httpd
    ports:
      - "6000:80"
    volumes:
      - /opt/security:/usr/local/apache2/htdocs
```

```bash
docker compose up -d
```

**Benefits:**
- Configuration in file
- Easy to read
- Version controlled
- Simple commands

---

## Server Information

| Server | Hostname | IP Address | Username | Password |
|--------|----------|------------|----------|----------|
| App Server 3 | stapp03.stratos.xfusioncorp.com | 172.16.238.12 | banner | BigGr33n |

**Compose File Details:**
- Location: `/opt/docker/docker-compose.yml`
- Service: `httpd-service` (any name)
- Container: `httpd` (must be exact)
- Host port: `6000`
- Container port: `80`
- Host volume: `/opt/security`
- Container volume: `/usr/local/apache2/htdocs`

---

## Implementation Steps

### Step 1: SSH to App Server 3

```bash
ssh banner@stapp03.stratos.xfusioncorp.com
# Password: BigGr33n
```

**Or using hostname:**
```bash
ssh banner@stapp03
# Password: BigGr33n
```

**Expected prompt:**
```
[banner@stapp03 ~]$
```

---

### Step 2: Switch to Root User

```bash
sudo su -
# Password: BigGr33n
```

**Expected prompt:**
```
[root@stapp03 ~]#
```

---

### Step 3: Verify Docker Running

```bash
systemctl status docker
```

**Expected:**
```
● docker.service - Docker Application Container Engine
   Active: active (running)
```

**If not running:**
```bash
systemctl start docker
systemctl enable docker
```

---

### Step 4: Create Directory

```bash
mkdir -p /opt/docker
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `mkdir` | Create directory |
| `-p` | Create parent directories |
| `/opt/docker` | Target directory |

**Verify:**
```bash
ls -ld /opt/docker
```

**Expected:**
```
drwxr-xr-x 2 root root 4096 Dec 26 12:00 /opt/docker
```

---

### Step 5: Navigate to Directory

```bash
cd /opt/docker
```

**Verify:**
```bash
pwd
```

**Expected:**
```
/opt/docker
```

---

### Step 6: Verify Host Volume Exists

```bash
ls -la /opt/security
```

**If exists:**
```
drwxr-xr-x 2 root root 4096 Dec 26 12:00 /opt/security
```

**If doesn't exist:**
```bash
mkdir -p /opt/security
```

**Important:** Don't modify existing content in `/opt/security`!

---

### Step 7: Create Docker Compose File

```bash
vi /opt/docker/docker-compose.yml
```

**Alternative editors:**
```bash
vim /opt/docker/docker-compose.yml
nano /opt/docker/docker-compose.yml
```

---

### Step 8: Add Compose Configuration

**Press `i` to enter insert mode, then type:**

```yaml
version: '3'

services:
  httpd-service:
    image: httpd:latest
    container_name: httpd
    ports:
      - "6000:80"
    volumes:
      - /opt/security:/usr/local/apache2/htdocs
    restart: unless-stopped
```

**Save and exit:**
- Press `Esc`
- Type `:wq`
- Press `Enter`

---

### Understanding Docker Compose File

#### Line-by-Line Breakdown

```yaml
version: '3'
```

**Purpose:** Compose file format version

**Options:**
- `'3'` - Version 3.x (modern, recommended)
- `'3.8'` - Specific 3.8 features
- `'2'` - Legacy version 2

---

```yaml
services:
```

**Purpose:** Define containers/services

**Note:** One service = one container (typically)

---

```yaml
  httpd-service:
```

**Purpose:** Service name (internal identifier)

**Can be any name:**
- `httpd-service`
- `web`
- `apache`
- `mywebserver`

**Note:** This is NOT the container name!

---

```yaml
    image: httpd:latest
```

**Purpose:** Which Docker image to use

**Format:** `repository:tag`

**Alternatives:**
- `httpd:2.4` - Specific version
- `httpd:alpine` - Alpine variant
- `httpd` - Same as `:latest`

---

```yaml
    container_name: httpd
```

**Purpose:** Actual container name

**Important:** Must be exactly `httpd` per requirements!

**Without this:** Docker generates random name like `docker_httpd-service_1`

---

```yaml
    ports:
      - "6000:80"
```

**Purpose:** Port mapping

**Format:** `"HOST:CONTAINER"`

**Breakdown:**
```
"6000:80"
  │    │
  │    └─ Container port (httpd listens on 80)
  └─ Host port (external access on 6000)
```

**Why quotes:** YAML interprets `80:80` as time (80 minutes, 80 seconds)

---

```yaml
    volumes:
      - /opt/security:/usr/local/apache2/htdocs
```

**Purpose:** Mount host directory in container

**Format:** `HOST_PATH:CONTAINER_PATH`

**Breakdown:**
```
/opt/security:/usr/local/apache2/htdocs
│             │
│             └─ Container path (httpd document root)
└─ Host path (static website content)
```

**What it does:** Container serves files from `/opt/security`

---

```yaml
    restart: unless-stopped
```

**Purpose:** Restart policy

**Options:**

| Policy | Behavior |
|--------|----------|
| `no` | Never restart |
| `always` | Always restart |
| `on-failure` | Only on error |
| `unless-stopped` | Restart unless manually stopped |

---

### Step 9: Verify File Created

```bash
cat /opt/docker/docker-compose.yml
```

**Should show your YAML content**

---

### Step 10: Check Docker Compose Command

**Try modern version (plugin):**
```bash
docker compose version
```

**Expected:**
```
Docker Compose version v2.23.0
```

---

**Or try standalone version:**
```bash
docker-compose --version
```

**Expected:**
```
docker-compose version 1.29.2
```

---

### Understanding docker-compose vs docker compose

#### Modern (Plugin) ✅ Recommended

```bash
docker compose      # Space, not hyphen
docker compose up
docker compose down
```

**Characteristics:**
- Integrated with Docker CLI
- Newer (v2.x)
- Consistent versioning
- Future-proof

---

#### Legacy (Standalone)

```bash
docker-compose      # Hyphen
docker-compose up
docker-compose down
```

**Characteristics:**
- Separate installation
- Older (v1.x)
- Being phased out
- May not be installed

---

### Step 11: Install Docker Compose (If Needed)

**If neither works, install:**

```bash
# Download latest Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# Make executable
sudo chmod +x /usr/local/bin/docker-compose

# Verify
docker-compose --version
```

---

### Step 12: Validate Compose File

**Using modern version:**
```bash
docker compose -f /opt/docker/docker-compose.yml config
```

**Using legacy version:**
```bash
docker-compose -f /opt/docker/docker-compose.yml config
```

**Expected output:**
```yaml
name: docker
services:
  httpd-service:
    container_name: httpd
    image: httpd:latest
    networks:
      default: null
    ports:
    - mode: ingress
      target: 80
      published: "6000"
      protocol: tcp
    restart: unless-stopped
    volumes:
    - type: bind
      source: /opt/security
      target: /usr/local/apache2/htdocs
networks:
  default:
    name: docker_default
```

**Verify:**
- ✅ No syntax errors
- ✅ Configuration parsed correctly

---

### Step 13: Start Container

**Using modern version:**
```bash
docker compose -f /opt/docker/docker-compose.yml up -d
```

**Using legacy version:**
```bash
docker-compose -f /opt/docker/docker-compose.yml up -d
```

**Command breakdown:**

| Flag | Purpose |
|------|---------|
| `-f` | Specify compose file |
| `up` | Create and start containers |
| `-d` | Detached mode (background) |

**Expected output:**
```
[+] Running 2/2
 ✔ Network docker_default  Created
 ✔ Container httpd         Started
```

---

### Step 14: Verify Container Running

```bash
docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE          COMMAND              PORTS                    NAMES
abc123def456   httpd:latest   "httpd-foreground"   0.0.0.0:6000->80/tcp     httpd
```

**Verify:**
- Container name: `httpd`
- Image: `httpd:latest`
- Ports: `6000->80`
- Status: `Up`

---

### Step 15: Check Port Listening

```bash
netstat -tulpn | grep 6000
```

**Expected:**
```
tcp6  0  0  :::6000  :::*  LISTEN  12345/docker-proxy
```

**Or using ss:**
```bash
ss -tulpn | grep 6000
```

---

### Step 16: Test Web Server

```bash
curl http://localhost:6000
```

**Expected:** HTML content from `/opt/security`

**Or:**
```bash
curl -I http://localhost:6000
```

**Expected:**
```
HTTP/1.1 200 OK
Server: Apache/2.4.58 (Unix)
```

---

### Step 17: Verify Volume Mount

```bash
docker inspect httpd | grep -A 10 Mounts
```

**Expected:**
```json
"Mounts": [
    {
        "Type": "bind",
        "Source": "/opt/security",
        "Destination": "/usr/local/apache2/htdocs",
        "Mode": "",
        "RW": true,
        "Propagation": "rprivate"
    }
],
```

---

### Step 18: Check Compose Status

**Using modern version:**
```bash
docker compose -f /opt/docker/docker-compose.yml ps
```

**Using legacy version:**
```bash
docker-compose -f /opt/docker/docker-compose.yml ps
```

**Expected:**
```
NAME      IMAGE          COMMAND              SERVICE         PORTS
httpd     httpd:latest   "httpd-foreground"   httpd-service   0.0.0.0:6000->80/tcp
```

---

## 📊 Complete Workflow

```
1. SSH to App Server 3
   ↓
2. Switch to root
   ↓
3. Verify Docker running
   ↓
4. Create /opt/docker directory
   ↓
5. Verify /opt/security exists
   ↓
6. Create docker-compose.yml
   ↓
7. Add service configuration
   ↓
8. Save file
   ↓
9. Verify file contents
   ↓
10. Check docker compose command
   ↓
11. Validate compose file
   ↓
12. Start containers (up -d)
   ↓
13. Verify container running
   ↓
14. Test with curl
   ↓
15. Verify volume mount
   ↓
✅ httpd serving content on port 6000
```

---

## ✅ Verification Checklist

- [ ] SSH access to App Server 3
- [ ] Switched to root user
- [ ] Docker service running
- [ ] Directory /opt/docker created
- [ ] Directory /opt/security exists
- [ ] File docker-compose.yml created
- [ ] YAML syntax valid
- [ ] docker compose command works
- [ ] Compose file validated
- [ ] Container started
- [ ] Container named httpd
- [ ] Port 6000->80 mapped
- [ ] Volume mounted correctly
- [ ] curl test successful
- [ ] Port listening verified

---

## 🔗 Related Commands

```bash
# Compose operations
docker compose up                        # Start services
docker compose up -d                     # Start detached
docker compose down                      # Stop and remove
docker compose ps                        # List services
docker compose logs                      # View logs
docker compose logs -f service           # Follow logs
docker compose exec service cmd          # Run command
docker compose restart                   # Restart services
docker compose stop                      # Stop services
docker compose start                     # Start stopped services

# With specific file
docker compose -f file.yml up -d         # Use specific file
docker compose -f file.yml down          # Stop specific file

# Validation
docker compose config                    # Validate and view
docker compose config -q                 # Quiet validation

# Building
docker compose build                     # Build images
docker compose up --build                # Build and start

# Cleanup
docker compose down -v                   # Remove volumes too
docker compose down --rmi all            # Remove images too
```

---

## 🛠️ Troubleshooting

### Issue: docker-compose command not found

**Error:**
```
-bash: docker-compose: command not found
```

**Solution 1: Try modern version**
```bash
docker compose version
# If works, use: docker compose
```

**Solution 2: Install docker-compose**
```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

---

### Issue: YAML syntax error

**Error:**
```
yaml: line 5: mapping values are not allowed here
```

**Cause:** Indentation or syntax error

**Solution:**
```bash
# Check indentation (use spaces, not tabs)
# Verify colons have space after: "key: value"
# Check quotes around port numbers

# Use validator
docker compose config
```

---

### Issue: Port already in use

**Error:**
```
Error starting container: Bind for 0.0.0.0:6000 failed: port is already allocated
```

**Solution:**
```bash
# Check what's using port
netstat -tulpn | grep 6000

# Stop conflicting service
docker stop other-container

# Or use different port
# Edit compose file: "6001:80"
```

---

### Issue: Volume not mounting

**Symptom:** Container starts but files not accessible

**Solution:**
```bash
# Verify host path exists
ls -la /opt/security

# Check permissions
chmod 755 /opt/security

# Verify in container
docker exec httpd ls -la /usr/local/apache2/htdocs
```

---

### Issue: Container exits immediately

**Solution:**
```bash
# Check logs
docker compose logs httpd-service

# Or
docker logs httpd

# Common causes:
# - Port conflict
# - Volume permission issues
# - Configuration error
```

---

## 💡 Best Practices

### 1. Use Specific Image Versions

```yaml
# ✅ Good - specific version
image: httpd:2.4.58

# ⚠️ Acceptable - latest
image: httpd:latest

# ❌ Avoid in production
image: httpd
```

---

### 2. Always Name Containers

```yaml
# ✅ Good - explicit name
container_name: httpd

# ❌ Bad - auto-generated name
# No container_name specified
```

---

### 3. Use Restart Policies

```yaml
# ✅ Good - handle failures
restart: unless-stopped

# Or
restart: on-failure

# ⚠️ Avoid for testing
restart: always
```

---

### 4. Add Labels for Documentation

```yaml
services:
  httpd-service:
    image: httpd:latest
    container_name: httpd
    labels:
      com.example.description: "Static website server"
      com.example.team: "DevOps"
      com.example.version: "1.0"
```

---

### 5. Use Environment Variables

```yaml
services:
  httpd-service:
    image: httpd:latest
    environment:
      - TZ=UTC
      - LOG_LEVEL=info
```

---

## 📚 Docker Compose File Structure

### Minimal Example

```yaml
version: '3'
services:
  web:
    image: nginx
```

---

### Complete Example

```yaml
version: '3.8'

services:
  web:
    image: httpd:latest
    container_name: httpd
    ports:
      - "6000:80"
    volumes:
      - /opt/security:/usr/local/apache2/htdocs
      - /var/log/httpd:/usr/local/apache2/logs
    environment:
      - TZ=UTC
    restart: unless-stopped
    networks:
      - frontend
    labels:
      com.example.description: "Web server"

networks:
  frontend:
    driver: bridge

volumes:
  logs:
```

---

## 🎯 Key Takeaways

1. **Docker Compose** simplifies container management
2. **YAML file** defines all configuration
3. **version** specifies compose format
4. **services** defines containers
5. **container_name** sets actual container name
6. **ports** maps host to container ports
7. **volumes** mounts host directories
8. **docker compose** (modern) vs `docker-compose` (legacy)
9. **Always validate** with `config` command
10. **Test locally** before production

---

**Day 44 Complete!** 🐳✨

**Remember:** Docker Compose turns complex docker run commands into simple, version-controlled configuration files!