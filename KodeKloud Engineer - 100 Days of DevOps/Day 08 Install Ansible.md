# Day 8: Install Ansible

## Task Overview
Install Ansible version 4.9.0 on jump host using pip3, making it available globally for all users.

**Goal:** Set up Ansible automation tool on the central control machine (jump host) so any user can run Ansible commands.

---

## 🤖 What is Ansible?

**Ansible = Automation tool to manage multiple servers from one central machine**

**Key Features:**
- Agentless (no software needed on target servers)
- Uses SSH for communication
- Infrastructure as Code (IaC)
- Manages configurations, deployments, and tasks
- YAML-based playbooks (easy to read)

**Why use Ansible?**
- Automate repetitive tasks across multiple servers
- Consistent configuration management
- Deploy applications automatically
- Orchestrate complex workflows
- Save time and reduce human error

**Architecture:**
```
Jump Host (Control Node)          App Servers (Managed Nodes)
┌─────────────────────┐          ┌──────────────────┐
│                     │          │                  │
│   Ansible           │──SSH────▶│  stapp01         │
│   Installed         │          │  stapp02         │
│   Playbooks here    │          │  stapp03         │
│                     │          │  (no agent)      │
└─────────────────────┘          └──────────────────┘
```

---

## 📦 Why Install with pip3?

### pip3 vs yum/dnf

| Method | Description | Use Case |
|--------|-------------|----------|
| **pip3** | Python package manager | Specific versions, latest releases |
| **yum/dnf** | OS package manager | Stable, OS-tested versions |

**Why pip3 for this task?**
- Need specific version (4.9.0)
- More control over Python packages
- Easier to manage Python dependencies
- Team preference for Python-based installation

---

## 🖥️ Terminal Session

```bash
# Step 1: Login to jump host
ssh thor@jump_host.stratos.xfusioncorp.com
# Password: mjolnir123

# Step 2: Check Python3 and pip3
python3 --version
pip3 --version

# Step 3: Install Python3 and pip3 (if needed)
sudo yum install -y python3 python3-pip

# Step 4: Install Ansible 4.9.0 globally
sudo -H pip3 install ansible==4.9.0

# Step 5: Verify installation
ansible --version

# Step 6: Test with another user (optional)
sudo useradd testuser
sudo passwd testuser
su - testuser
ansible --version
exit
```

---

## 📝 Step-by-Step Instructions

### Step 1: Login to Jump Host

```bash
ssh thor@jump_host.stratos.xfusioncorp.com
```

**Credentials:**
- Username: `thor`
- Password: `mjolnir123`

**What it does:**
- Connect to jump host (central control machine)
- All Ansible operations will run from here

---

### Step 2: Check Python3 and pip3 Installation

#### Check Python3

```bash
python3 --version
```

**Expected output:**
```
Python 3.6.8
```
(or any 3.x version)

---

#### Check pip3

```bash
pip3 --version
```

**Expected output:**
```
pip 9.0.3 from /usr/lib/python3.6/site-packages (python 3.6)
```

**If not installed:**
- Python3 or pip3 missing? → Proceed to next step
- Both installed? → Skip to Step 4

---

### Step 3: Install Python3 and pip3

```bash
sudo yum install -y python3 python3-pip
```

**Command breakdown:**
- `sudo` - Run with administrator privileges
- `yum install` - Package manager for CentOS/RHEL
- `-y` - Automatically answer "yes" to prompts
- `python3` - Python 3 interpreter
- `python3-pip` - pip package manager for Python 3

**What it does:**
- Installs Python 3 if not present
- Installs pip3 package manager
- Sets up Python environment for Ansible

---

### Step 4: Install Ansible 4.9.0 Globally

```bash
sudo -H pip3 install ansible==4.9.0
```

**Command breakdown:**
- `sudo` - Run as root (required for global installation)
- `-H` - Set HOME environment variable to root's home
- `pip3 install` - Install Python package using pip3
- `ansible==4.9.0` - Specific Ansible version

**Why use `-H` flag?**
- Sets home directory to root during installation
- Avoids permission issues
- Ensures proper global installation
- Prevents user-specific cache problems

**Why `==4.9.0`?**
- Install exact version required
- Ensures consistency across environments
- Avoids compatibility issues

**Installation process:**
```
Collecting ansible==4.9.0
  Downloading ansible-4.9.0.tar.gz (35.0 MB)
Collecting ansible-core>=2.11.6,<2.12
  Downloading ansible-core-2.11.12.tar.gz (7.1 MB)
Installing collected packages: ansible-core, ansible
Successfully installed ansible-4.9.0 ansible-core-2.11.12
```

---

### Step 5: Verify Installation

```bash
ansible --version
```

**Expected output:**
```
ansible [core 2.11.12]
  config file = None
  configured module search path = ['/home/thor/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/local/lib/python3.6/site-packages/ansible
  ansible collection location = /home/thor/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/local/bin/ansible
  python version = 3.6.8 (default, Nov 16 2020, 16:55:22) [GCC 4.8.5 20150623 (Red Hat 4.8.5-44)]
  jinja version = 2.11.3
  libyaml = True
```

**Key information to check:**
- ✅ `ansible [core 2.11.12]` - Corresponds to Ansible 4.9.0
- ✅ `executable location = /usr/local/bin/ansible` - Global installation path
- ✅ `python version = 3.6.8` - Python 3 being used

---

### Understanding Ansible Version Numbers

**Ansible 4.9.0 uses ansible-core 2.11.x**

```
Ansible 4.9.0
│
├── ansible-core 2.11.6 to 2.11.x
└── Collections (community modules)
```

**Version constraint in Ansible 4.9.0:**
```
ansible-core>=2.11.6,<2.12
```

**Breaking it down:**
- `>=2.11.6` - Minimum version 2.11.6 or higher
- `<2.12` - But less than version 2.12

**Semantic Versioning (SemVer):**
```
2.11.12
│  │  │
│  │  └─ PATCH (bug fixes, backward compatible)
│  └─ MINOR (new features, backward compatible)
└─ MAJOR (breaking changes)
```

**Example versions:**
- `2.11.6` - Minimum required
- `2.11.12` - Acceptable (patch updates)
- `2.12.0` - NOT acceptable (exceeds constraint)

---

### Step 6: Test Global Installation with Another User

This step verifies that Ansible is available system-wide, not just for thor.

#### Create Test User

```bash
sudo useradd testuser
```

**If passwd command not available:**
```bash
sudo yum install passwd -y
```

**Set password for test user:**
```bash
sudo passwd testuser
# Enter password when prompted (example: Test@123)
```

---

#### Switch to Test User

```bash
su - testuser
```

**What it does:**
- Switches to testuser account
- `-` loads testuser's environment
- Simulates a fresh login

---

#### Verify Ansible for Test User

```bash
ansible --version
```

**Expected result:**
- ✅ Shows Ansible 4.9.0 / ansible-core 2.11.x
- ✅ Command works without errors
- ✅ Proves global installation succeeded

**Exit test user:**
```bash
exit
```

Returns to thor user

---

## 📊 Why Each Step is Needed

| Step | Purpose |
|------|---------|
| **Login to jump host** | Central controller for all automation tasks |
| **Install Python3/pip3** | Ansible is Python-based, needs Python environment |
| **`sudo -H pip3 install`** | Global installation accessible to all users |
| **Verify version** | Confirm correct version installed |
| **Test with another user** | Ensure global availability (not user-specific) |

---

## 🎯 Key Takeaways

1. **pip3** installs Python packages (more control than yum)
2. **sudo** allows system-wide installation (all users)
3. **`-H` flag** prevents permission issues during installation
4. **`==4.9.0`** installs specific version (not latest)
5. **Global installation** avoids "command not found" errors
6. **ansible-core** is the engine behind Ansible 4.x
7. **Version constraints** ensure compatibility

---

## Verification Commands

```bash
# Check Ansible version
ansible --version

# Check where Ansible is installed
which ansible

# Check Python version used by Ansible
ansible --version | grep "python version"

# List installed Ansible components
pip3 list | grep ansible

# Check Ansible configuration
ansible-config dump

# Test basic Ansible command
ansible localhost -m ping
```

---

## 🔗 Related Commands

```bash
# Install specific Ansible version
sudo -H pip3 install ansible==4.9.0

# Install latest Ansible version
sudo -H pip3 install ansible

# Upgrade Ansible
sudo -H pip3 install --upgrade ansible

# Uninstall Ansible
sudo pip3 uninstall ansible ansible-core

# List installed Python packages
pip3 list

# Show Ansible package info
pip3 show ansible

# Check Ansible executable location
which ansible

# Check all Ansible commands available
ansible --help
ansible-playbook --help
ansible-galaxy --help
ansible-vault --help
```

---

## 🛠️ Troubleshooting

### Issue: pip3 command not found

**Solution:**
```bash
sudo yum install -y python3-pip
```

### Issue: Permission denied during installation

**Solution:** Use `sudo -H`
```bash
sudo -H pip3 install ansible==4.9.0
```

### Issue: ansible command not found after installation

**Check 1: Installation location**
```bash
pip3 show ansible
# Note the Location path
```

**Check 2: PATH variable**
```bash
echo $PATH
# Should include /usr/local/bin
```

**Solution:** Add to PATH if missing
```bash
export PATH=$PATH:/usr/local/bin
# Add to ~/.bashrc for persistence:
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bashrc
source ~/.bashrc
```

### Issue: Version mismatch

**Check installed version:**
```bash
pip3 list | grep ansible
```

**Reinstall correct version:**
```bash
sudo pip3 uninstall ansible ansible-core
sudo -H pip3 install ansible==4.9.0
```

### Issue: Dependency conflicts

**Solution:** Use virtual environment
```bash
# Install virtualenv
sudo pip3 install virtualenv

# Create virtual environment
virtualenv ansible-env

# Activate environment
source ansible-env/bin/activate

# Install Ansible in isolated environment
pip3 install ansible==4.9.0
```

---

## 💡 Best Practices

### 1. Version Control
Always specify exact versions in production:
```bash
sudo -H pip3 install ansible==4.9.0
```

### 2. Document Installations
Keep track of installed versions:
```bash
pip3 freeze > requirements.txt
```

### 3. Use Virtual Environments for Testing
```bash
python3 -m venv test-env
source test-env/bin/activate
pip3 install ansible==4.9.0
```

### 4. Regular Updates
Keep security patches current:
```bash
sudo -H pip3 install --upgrade ansible
```

### 5. Verify After Installation
Always test installation:
```bash
ansible --version
ansible localhost -m ping
```

---

## 📚 Ansible Components

### Core Commands Installed

| Command | Purpose |
|---------|---------|
| `ansible` | Run ad-hoc commands on hosts |
| `ansible-playbook` | Execute playbooks (automation scripts) |
| `ansible-galaxy` | Download and manage roles/collections |
| `ansible-vault` | Encrypt sensitive data |
| `ansible-config` | View/manage Ansible configuration |
| `ansible-inventory` | Display inventory information |
| `ansible-doc` | View documentation for modules |

### Example Usage

```bash
# Test connectivity to localhost
ansible localhost -m ping

# Get system facts
ansible localhost -m setup

# View module documentation
ansible-doc ping

# Check syntax of playbook
ansible-playbook --syntax-check playbook.yml
```

---

## 🚀 Next Steps After Installation

### 1. Create Inventory File

```bash
# Create inventory
cat > ~/inventory << EOF
[app_servers]
stapp01 ansible_host=172.16.238.10 ansible_user=tony
stapp02 ansible_host=172.16.238.11 ansible_user=steve
stapp03 ansible_host=172.16.238.12 ansible_user=banner
EOF
```

### 2. Test Connectivity

```bash
ansible -i ~/inventory all -m ping
```

### 3. Create First Playbook

```bash
cat > ~/test-playbook.yml << EOF
---
- name: Test Playbook
  hosts: all
  tasks:
    - name: Check uptime
      command: uptime
      register: result
    
    - name: Display uptime
      debug:
        var: result.stdout
EOF
```

### 4. Run Playbook

```bash
ansible-playbook -i ~/inventory ~/test-playbook.yml
```

---

**Day 8 Complete!** 🤖✨