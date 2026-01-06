# Day 75: Jenkins Slave Nodes 

## Task Overview

Configure Jenkins Master-Slave architecture by adding all three application servers as SSH build agent nodes. This allows Jenkins to distribute workload across multiple machines and execute jobs on specific servers.

## Objectives

- Add 3 app servers as SSH build agent/slave nodes
- Configure specific node names and labels
- Set up remote root directories for each node
- Ensure all nodes are online and operational

## What You'll Learn

- Understanding Jenkins Master-Slave architecture
- Configuring SSH-based build agents
- Managing Jenkins credentials
- Setting up remote execution directories
- Troubleshooting node connectivity issues
- Installing and configuring Java on remote agents

## What is Jenkins Master-Slave Architecture?

Think of Jenkins as a company:

**Jenkins Master** = The Manager
- Assigns tasks to workers
- Stores job configurations
- Manages the web interface
- Schedules builds

**Jenkins Slaves/Agents** = The Workers
- Execute actual build jobs
- Run tests and deployments
- Perform heavy computational tasks
- Report results back to master

### Why Use Slave Nodes?

- **Scalability** - Distribute workload across multiple machines
- **Isolation** - Run builds in different environments
- **Performance** - Master doesn't get overloaded with builds
- **Flexibility** - Different slaves for different tasks (testing, deployment, building)
- **Specific Environments** - Some jobs need specific OS or tools

## Prerequisites

- Jenkins UI access (admin/Adm!n321)
- SSH access to all app servers
- Basic understanding of Jenkins and SSH
- Administrative access to install software

## Node Configuration Overview

| Node Name | Server | IP | User | Password | Remote Directory | Label |
|-----------|--------|----|----|----------|------------------|-------|
| App_server_1 | stapp01 | 172.16.238.10 | tony | Ir0nM@n | /home/tony/jenkins | stapp01 |
| App_server_2 | stapp02 | 172.16.238.11 | steve | Am3ric@ | /home/steve/jenkins | stapp02 |
| App_server_3 | stapp03 | 172.16.238.12 | banner | BigGr33n | /home/banner/jenkins | stapp03 |

## 📝 Step-by-Step Implementation

### Step 1: Access Jenkins UI 

**Login to Jenkins**:
1. Click on Jenkins button in top bar (or navigate to Jenkins URL)
2. Login credentials:
   - **Username**: `admin`
   - **Password**: `Adm!n321`

### Step 2: Install SSH Build Agents Plugin 🔌

Jenkins needs a special plugin to communicate with remote servers via SSH.

**Installation steps**:
1. Click **Manage Jenkins** (left sidebar)
2. Click **Plugins** (or **Manage Plugins**)
3. Click **Available plugins** tab
4. Search for: `SSH Build Agents`
5. Check the box next to **SSH Build Agents**
6. Click **Install without restart**
7. ⚠️ **Important**: At the bottom, check "Restart Jenkins when installation is complete and no jobs are running"
8. Wait for Jenkins to restart (30-60 seconds)
9. Refresh browser page (F5) if UI appears stuck

**What this plugin does**:
- Enables SSH-based agent connections
- Manages SSH key verification
- Handles agent launch via SSH
- Monitors agent health

### Step 3: Add Credentials for Each Server 🔑

Jenkins needs passwords to log into the app servers.

**Adding credentials**:
1. Go to **Manage Jenkins** → **Credentials**
2. Click on **(global)** under the "Stores scoped to Jenkins" section
3. Click **Add Credentials** (left sidebar)

**Create 3 separate credentials**:

#### Credential 1 - App Server 1 (Tony)
- **Kind**: Username with password
- **Scope**: Global (Jenkins, nodes, items, all child items, etc)
- **Username**: `tony`
- **Password**: `Ir0nM@n`
- **ID**: `creds-app1` (descriptive ID for easy identification)
- **Description**: `App Server 1 - Tony`
- Click **Create**

#### Credential 2 - App Server 2 (Steve)
- **Kind**: Username with password
- **Username**: `steve`
- **Password**: `Am3ric@`
- **ID**: `creds-app2`
- **Description**: `App Server 2 - Steve`
- Click **Create**

#### Credential 3 - App Server 3 (Banner)
- **Kind**: Username with password
- **Username**: `banner`
- **Password**: `BigGr33n`
- **ID**: `creds-app3`
- **Description**: `App Server 3 - Banner`
- Click **Create**

**Why create separate credentials?**
- Each server has a different user
- Better security and tracking
- Easy to manage and update

### Step 4: Add Slave Nodes 

Now configure each app server as a Jenkins slave node.

#### Adding App_server_1

**Create the node**:
1. Go to **Manage Jenkins** → **Nodes** (or **Manage Nodes and Clouds**)
2. Click **New Node** (left sidebar)
3. **Node name**: `App_server_1`
4. Select **Permanent Agent**
5. Click **Create**

**Configure the node**:

**Basic Information**:
- **Name**: `App_server_1` (auto-filled)
- **Description**: `Node for App Server 1` (optional but helpful)
- **Number of executors**: `1` (how many parallel jobs this node can run)
- **Remote root directory**: `/home/tony/jenkins` ⚠️ Must start with `/`
- **Labels**: `stapp01` (used to assign specific jobs to this node)
- **Usage**: `Use this node as much as possible` (default)

**Launch Method**:
- **Launch method**: `Launch agents via SSH`

**SSH Configuration**:
- **Host**: `172.16.238.10` (App Server 1 IP)
- **Credentials**: Select `tony (creds-app1)` from dropdown
- **Host Key Verification Strategy**: `Non verifying Verification Strategy`
  - ⚠️ This disables host key checking (acceptable in lab environments)
  - In production, use proper host key verification

**Advanced Settings** (leave as default):
- **Port**: 22 (default SSH port)
- **JavaPath**: (leave empty - Jenkins will find Java)
- **JVM Options**: (leave empty unless specific options needed)
- **Prefix Start Agent Command**: (leave empty)
- **Suffix Start Agent Command**: (leave empty)
- **Connection Timeout in seconds**: 60
- **Maximum Number of Retries**: 10
- **Seconds To Wait Between Retries**: 15

**Availability**:
- **Availability**: `Keep this agent online as much as possible` (default)

**Node Properties** (optional):
- Can leave unchecked for basic setup

**Save the configuration**:
- Click **Save** at the bottom

#### Adding App_server_2

Repeat the same process with these changes:

**Basic Configuration**:
- **Node name**: `App_server_2`
- **Description**: `Node for App Server 2`
- **Number of executors**: `1`
- **Remote root directory**: `/home/steve/jenkins`
- **Labels**: `stapp02`

**SSH Configuration**:
- **Host**: `172.16.238.11`
- **Credentials**: Select `steve (creds-app2)`
- **Host Key Verification Strategy**: `Non verifying Verification Strategy`

Click **Save**

#### Adding App_server_3

Repeat with these settings:

**Basic Configuration**:
- **Node name**: `App_server_3`
- **Description**: `Node for App Server 3`
- **Number of executors**: `1`
- **Remote root directory**: `/home/banner/jenkins`
- **Labels**: `stapp03`

**SSH Configuration**:
- **Host**: `172.16.238.12`
- **Credentials**: Select `banner (creds-app3)`
- **Host Key Verification Strategy**: `Non verifying Verification Strategy`

Click **Save**

### Step 5: Troubleshoot Connection Issues 🔧

After creating nodes, they may show as offline with a red ❌. This is normal and usually due to missing Java.

#### Common Issue: Java Not Installed

**Check the logs**:
1. Go to **Manage Jenkins** → **Nodes**
2. Click on the node name (e.g., `App_server_1`)
3. Click **Log** (left sidebar)

**Look for this error**:
```
bash: line 1: java: command not found
Agent JVM has terminated. Exit code=127
```

**This means**: Java is not installed on the app server.

#### Solution: Install Java on App Servers

**For each app server, SSH and install Java**:

**From Jump Host terminal**:

```bash
# SSH to App Server 1
ssh tony@172.16.238.10
# Password: Ir0nM@n

# Install Java 17 (matches Jenkins Master)
sudo yum install -y java-17-openjdk

# Verify installation
java -version
# Should show: openjdk version "17.x.x"

# Exit
exit
```

**Repeat for App Server 2**:
```bash
ssh steve@172.16.238.11
# Password: Am3ric@
sudo yum install -y java-17-openjdk
java -version
exit
```

**Repeat for App Server 3**:
```bash
ssh banner@172.16.238.12
# Password: BigGr33n
sudo yum install -y java-17-openjdk
java -version
exit
```

#### Common Issue: Java Version Mismatch

**Look for this error in logs**:
```
java.lang.UnsupportedClassVersionError: ... compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0
```

**What this means**:
- Class file version 61.0 = Java 17
- Class file version 55.0 = Java 11
- Jenkins Master is running Java 17
- App Server is running Java 11
- **They must match!**

**Solution**: Upgrade to Java 17 on app servers:

```bash
# SSH to the server
ssh tony@172.16.238.10

# Install Java 17
sudo yum install -y java-17-openjdk

# Remove older Java version (optional)
sudo yum remove -y java-11-openjdk

# Set Java 17 as default (if multiple versions exist)
sudo alternatives --config java
# Select Java 17 from the list

# Verify
java -version
# Must show version 17.x.x

exit
```

### Step 6: Relaunch Agents 🚀

After installing/upgrading Java:

1. Go to **Manage Jenkins** → **Nodes**
2. Click on each node name
3. Click **Relaunch agent** button (right side)
4. Monitor the log for successful connection

**Successful connection log shows**:
```
[SSH] Authentication successful.
[SSH] Starting agent process: cd "/home/tony/jenkins" && java -jar remoting.jar...
Agent successfully connected and online
```

### Step 7: Verify All Nodes Are Online ✅

**Check Build Executor Status**:

On Jenkins Dashboard (left sidebar), check **Build Executor Status**:

```
Built-In Node    0/2    ← Jenkins Master
App_server_1     0/1    ✅ Online
App_server_2     0/1    ✅ Online
App_server_3     0/1    ✅ Online
```

**What the numbers mean**:
- `0/1` = 0 jobs running, 1 executor available
- No red ❌ = Node is online
- Shows in list = Connected and ready

**Alternative verification**:
1. Go to **Manage Jenkins** → **Nodes**
2. All nodes should show:
   - No red ❌ icon
   - Status column empty or with green indicator
   - "In Sync" status

3. Click each node and check:
   - Log shows "Agent successfully connected and online"
   - No error messages
   - Status page shows node details

## Understanding the Architecture

```
Jenkins Master (172.16.238.19)
        ↓
   [SSH Plugin]
        ↓
   ┌────┴────┬────────┬────────┐
   ↓         ↓        ↓        ↓
App_server_1  App_server_2  App_server_3
(tony)        (steve)       (banner)
stapp01       stapp02       stapp03
   ↓            ↓            ↓
Java 17      Java 17      Java 17
   ↓            ↓            ↓
remoting.jar executes on each server
   ↓            ↓            ↓
Execute Jenkins jobs
```

### The Connection Process

```
1. Jenkins Master initiates SSH connection
        ↓
2. SSH authentication using credentials
        ↓
3. Remote directory created/verified
        ↓
4. remoting.jar uploaded to agent
        ↓
5. Java launches remoting.jar
        ↓
6. Agent establishes bidirectional channel
        ↓
7. Status: "Agent successfully connected and online"
        ↓
8. Ready to execute jobs
```

## ⚠️ Common Errors and Solutions

### Error 1: java: command not found ❌

**Error in log**:
```
bash: line 1: java: command not found
Agent JVM has terminated. Exit code=127
```

**Cause**: Java is not installed on the app server.

**Solution**:
```bash
ssh user@server_ip
sudo yum install -y java-17-openjdk
java -version
```

### Error 2: Java Version Mismatch ❌

**Error in log**:
```
java.lang.UnsupportedClassVersionError: ... class file version 61.0
... only recognizes class file versions up to 55.0
```

**Cause**: App server has older Java version than Jenkins Master.

**Solution**: Upgrade to Java 17:
```bash
sudo yum install -y java-17-openjdk
sudo yum remove -y java-11-openjdk  # Remove old version
java -version  # Verify version 17
```

### Error 3: Permission denied (publickey,password) ❌

**Error in log**:
```
Permission denied (publickey,password).
```

**Causes**:
- Wrong username
- Wrong password
- Incorrect credentials selected

**Solution**:
- Verify credentials in Jenkins match server users
- Test SSH manually: `ssh user@server_ip`
- Recreate credentials if needed

### Error 4: Remote directory doesn't exist ❌

**Error in log**:
```
cd: /home/tony/jenkins: No such file or directory
```

**Cause**: Directory path is wrong or doesn't exist.

**Solution**:
- Jenkins usually creates the directory automatically
- Verify path starts with `/` (e.g., `/home/tony/jenkins` not `home/tony/jenkins`)
- Manually create: `ssh user@server "mkdir -p /home/user/jenkins"`

### Error 5: Host key verification failed ❌

**Error in log**:
```
Host key verification failed.
```

**Cause**: SSH host key not in known_hosts.

**Solution**: Change Host Key Verification Strategy to `Non verifying Verification Strategy`

### Error 6: Agent is offline ❌

**Symptoms**: Node shows red ❌ or "Offline" status

**Troubleshooting steps**:
1. Click node → View Log
2. Check for specific error messages
3. Verify Java is installed: `ssh user@server "java -version"`
4. Test SSH connection: `ssh user@server "echo Connected"`
5. Check credentials are correct
6. Verify IP address and port (22)
7. Relaunch agent after fixes

## 🧪 Testing the Setup

### Test 1: Verify Labels

**Check each node**:
1. Click **Manage Jenkins** → **Nodes**
2. Click each node name
3. Verify **Labels** field shows correct label:
   - App_server_1: `stapp01`
   - App_server_2: `stapp02`
   - App_server_3: `stapp03`

### Test 2: Create a Test Job

**Create a simple job to verify nodes work**:

1. Jenkins Dashboard → **New Item**
2. **Name**: `Test_Node_Connection`
3. **Type**: Freestyle project
4. Click **OK**

**Configure job**:
- **Restrict where this project can be run**: `stapp01`
- **Build Steps** → **Execute shell**:
  ```bash
  hostname
  whoami
  pwd
  java -version
  ```
- Click **Save**

**Run the test**:
- Click **Build Now**
- Check **Console Output**
- Should show hostname of app server

**Repeat for other nodes**: Change label to `stapp02` and `stapp03`

### Test 3: Run Job on Any Available Node

**Create job without label restriction**:
- Don't restrict where project can run
- Jenkins will choose any available agent
- Useful for distributed builds

## 🎓 Key Concepts Learned

1. **Master-Slave Architecture** - Distributed build system
2. **SSH Build Agents** - Remote execution via SSH
3. **Credentials Management** - Securely storing passwords
4. **Node Labels** - Assigning jobs to specific nodes
5. **Remote Root Directory** - Workspace on slave nodes
6. **Java Requirements** - Agents need matching Java version
7. **Agent Troubleshooting** - Reading logs and fixing issues
8. **Executor Management** - Parallel job execution

## 💡 Best Practices

### Production Recommendations

**Security** 🔒:
- Use SSH keys instead of passwords
- Enable host key verification
- Use Jenkins Credentials Store
- Limit sudo access
- Regular credential rotation

**Performance** ⚡:
- Adjust number of executors based on server capacity
- Monitor CPU and memory usage
- Use labels to categorize node capabilities
- Keep agents dedicated to specific task types

**Maintenance** 🔧:
- Keep Java versions synchronized
- Regular agent updates
- Monitor disk space on remote directories
- Clean up old workspaces
- Log rotation

## Node Status Indicators

| Indicator | Meaning | Action |
|-----------|---------|--------|
| 0/1 | Online, 1 executor available | ✅ Ready |
| 1/1 | Online, 1 job running | ⏳ Busy |
| Red ❌ | Offline | 🔧 Troubleshoot |
| Clock icon | Temporarily offline | ⏰ Wait |
| Grey icon | Disabled | ⚙️ Enable |

## 🧹 Cleanup (If Needed)

**Remove a node**:
1. **Manage Jenkins** → **Nodes**
2. Click node name
3. Click **Delete Agent** (left sidebar)
4. Confirm deletion

**Remove credentials**:
1. **Manage Jenkins** → **Credentials**
2. Click credential
3. Click **Delete**

## ✅ Validation Checklist

- [ ] SSH Build Agents plugin installed
- [ ] Jenkins restarted after plugin installation
- [ ] 3 credentials created (tony, steve, banner)
- [ ] App_server_1 node created with name `App_server_1`
- [ ] App_server_2 node created with name `App_server_2`
- [ ] App_server_3 node created with name `App_server_3`
- [ ] Labels set correctly (stapp01, stapp02, stapp03)
- [ ] Remote directories set correctly
- [ ] Java 17 installed on all app servers
- [ ] All nodes show in Build Executor Status
- [ ] All nodes show `0/1` (not red ❌)
- [ ] Logs show "Agent successfully connected and online"
- [ ] Test job runs successfully on each node
- [ ] Screenshots taken for verification

## 🎉 Success Criteria

- All 3 app servers added as nodes
- Correct node names (App_server_1, App_server_2, App_server_3)
- Correct labels (stapp01, stapp02, stapp03)
- Correct remote directories
- All nodes online (visible in Build Executor Status)
- No red ❌ icons
- Can execute test jobs on each node

## 📌 Important Notes

- **Remote directory path**: Must start with `/` (e.g., `/home/tony/jenkins`)
- **Java version**: Must match Jenkins Master (Java 17)
- **Credentials**: Create separate credentials for each user
- **Host key verification**: Use "Non verifying" for lab environments
- **Node names**: Case-sensitive, must match exactly
- **Labels**: Used to target specific nodes for jobs
- **Screenshots**: Take screenshots for proof of completion
- **Jenkins restart**: May need refresh after plugin installation

## 🔗 Additional Resources

- [Jenkins Distributed Builds](https://www.jenkins.io/doc/book/scaling/architecting-for-scale/)
- [SSH Build Agents Plugin](https://plugins.jenkins.io/ssh-slaves/)
- [Managing Nodes](https://www.jenkins.io/doc/book/managing/nodes/)
- [Credentials Plugin](https://plugins.jenkins.io/credentials/)

---

**Day 75 Complete! You've successfully set up Jenkins Master-Slave architecture! 🎊**