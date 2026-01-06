# Day 17: Install and Configure PostgreSQL

## Task Overview
Configure PostgreSQL database server for a new application deployment by creating a database user and database with appropriate permissions.

**Requirements:**
- Create database user: `kodekloud_sam`
- Set password: `dCV3szSGNA`
- Create database: `kodekloud_db7`
- Grant full permissions to user on database

**Note:** PostgreSQL is already installed; do not restart the service

---

## 🗄️ What is PostgreSQL?

**PostgreSQL = Advanced open-source relational database**

**Key Features:**
- ACID compliant (reliable transactions)
- Complex queries and joins
- JSON support (NoSQL features)
- Full-text search
- Extensions and custom functions
- Multi-version concurrency control (MVCC)

**Common Use Cases:**
- Web applications
- Data analytics
- Geospatial applications (PostGIS)
- Financial systems
- Content management systems

**PostgreSQL vs MySQL:**
- More standards compliant
- Better for complex queries
- Advanced data types
- More extensible

---

## Server Information

| Server | IP Address | OS User | Password | DB User |
|--------|------------|---------|----------|---------|
| stdb01 | 172.16.239.10 | peter | Sp!dy | postgres |

**New Database Configuration:**
- Database User: `kodekloud_sam`
- User Password: `dCV3szSGNA`
- Database Name: `kodekloud_db7`
- Permissions: Full (ALL PRIVILEGES)

---

## 📝 Implementation Steps

### Step 1: Login to Database Server

```bash
ssh peter@172.16.239.10
# Password: Sp!dy
```

**Expected prompt:**
```
peter@stdb01 ~ $
```

---

### Step 2: Switch to PostgreSQL Superuser

```bash
sudo -i -u postgres
```

**Command breakdown:**
- `sudo` - Execute with elevated privileges
- `-i` - Start interactive login shell
- `-u postgres` - Switch to postgres user

**What it does:**
- Changes to `postgres` user (PostgreSQL superuser)
- Loads postgres user environment
- Provides full database administration access

**Expected prompt:**
```
postgres@stdb01 ~ $
```

---

### Step 3: Access PostgreSQL Command Line

```bash
psql
```

**What it does:**
- Opens PostgreSQL interactive terminal
- Connects to default database
- Ready to execute SQL commands

**Expected prompt:**
```
postgres=#
```

**Prompt explained:**
- `postgres` - Current database name
- `#` - Superuser prompt (regular users see `>`)

---

### Step 4: Create Database User

```sql
CREATE USER kodekloud_sam WITH PASSWORD 'dCV3szSGNA';
```

**Expected output:**
```
CREATE ROLE
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `CREATE USER` | Creates new database role with login privilege |
| `kodekloud_sam` | Username for the new user |
| `WITH PASSWORD` | Specifies authentication method |
| `'dCV3szSGNA'` | User's password (single quotes required) |

**What it creates:**
- New PostgreSQL role
- Login capability enabled
- Password authentication configured

---

### Step 5: Create Database

```sql
CREATE DATABASE kodekloud_db7;
```

**Expected output:**
```
CREATE DATABASE
```

**What it does:**
- Creates new database named `kodekloud_db7`
- Sets default encoding (usually UTF8)
- Creates default schema (public)
- Initializes system catalogs

---

### Step 6: Grant Full Permissions

```sql
GRANT ALL PRIVILEGES ON DATABASE kodekloud_db7 TO kodekloud_sam;
```

**Expected output:**
```
GRANT
```

**Command breakdown:**

| Component | Purpose |
|-----------|---------|
| `GRANT` | Assigns permissions |
| `ALL PRIVILEGES` | Full control (CREATE, DELETE, etc.) |
| `ON DATABASE` | Scope of permissions |
| `kodekloud_db7` | Target database |
| `TO kodekloud_sam` | Recipient of permissions |

**Privileges granted:**
- CREATE - Create new schemas
- CONNECT - Connect to database
- TEMPORARY - Create temp tables
- All future objects (in owned schemas)

---

### Step 7: Verify Configuration

#### List All Users

```sql
\du
```

**Expected output:**
```
                                   List of roles
    Role name    |                         Attributes                         
-----------------+------------------------------------------------------------
 kodekloud_sam   | 
 postgres        | Superuser, Create role, Create DB, Replication, Bypass RLS
```

**What to check:**
- ✅ `kodekloud_sam` appears in list
- ✅ Role has been created

---

#### List All Databases

```sql
\l
```

**Expected output:**
```
                                  List of databases
      Name       |  Owner   | Encoding |   Collate   |    Ctype    |
-----------------+----------+----------+-------------+-------------+
 kodekloud_db7   | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 postgres        | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 template0       | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 template1       | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
```

**What to check:**
- ✅ `kodekloud_db7` appears in list
- ✅ Database has been created

---

### Step 8: Exit PostgreSQL

#### Exit psql

```sql
\q
```

**Or:**
```sql
exit
```

**Returns to:**
```
postgres@stdb01 ~ $
```

---

#### Exit postgres User

```bash
exit
```

**Returns to:**
```
peter@stdb01 ~ $
```

---

#### Logout from Server

```bash
exit
```

**Returns to jump host**

---

## 🔍 Additional Verification (Optional)

### Test User Login

```bash
# As postgres user
psql -U kodekloud_sam -d kodekloud_db7 -h localhost
# Password: dCV3szSGNA
```

**Expected prompt:**
```
kodekloud_db7=>
```

**Test query:**
```sql
SELECT current_database(), current_user;
```

**Expected output:**
```
 current_database | current_user  
------------------+---------------
 kodekloud_db7    | kodekloud_sam
```

---

### Check User Permissions

```sql
-- Connect as kodekloud_sam
\c kodekloud_db7 kodekloud_sam

-- Check permissions
\dp
```

---

## 📊 Complete Workflow

```
1. SSH to database server
   ↓
2. Switch to postgres user (sudo -i -u)
   ↓
3. Open psql terminal
   ↓
4. Create database user (CREATE USER)
   ↓
5. Create database (CREATE DATABASE)
   ↓
6. Grant permissions (GRANT ALL)
   ↓
7. Verify users (\du)
   ↓
8. Verify databases (\l)
   ↓
9. Exit psql (\q)
   ↓
10. Exit postgres user (exit)
   ↓
11. Logout from server (exit)
   ↓
✅ PostgreSQL configured
```

---

## ✅ Verification Checklist

- [ ] SSH access to database server successful
- [ ] Switched to postgres user
- [ ] Accessed psql terminal
- [ ] User `kodekloud_sam` created
- [ ] Password set for user
- [ ] Database `kodekloud_db7` created
- [ ] All privileges granted
- [ ] User appears in `\du` output
- [ ] Database appears in `\l` output
- [ ] Successfully exited psql
- [ ] Successfully logged out

---

## 🔗 Related Commands

```bash
# System level
ssh user@host
sudo -i -u postgres
exit

# PostgreSQL client
psql
psql -U username -d database
psql -U username -d database -h hostname

# User management
CREATE USER username WITH PASSWORD 'password';
ALTER USER username WITH PASSWORD 'newpassword';
DROP USER username;
CREATE USER username WITH SUPERUSER;

# Database management
CREATE DATABASE dbname;
DROP DATABASE dbname;
CREATE DATABASE dbname OWNER username;
ALTER DATABASE dbname OWNER TO username;

# Permissions
GRANT ALL PRIVILEGES ON DATABASE dbname TO username;
REVOKE ALL PRIVILEGES ON DATABASE dbname FROM username;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO username;

# Information commands
\du              # List users/roles
\l               # List databases
\c dbname        # Connect to database
\dt              # List tables
\d tablename     # Describe table
\dn              # List schemas
\df              # List functions
\dv              # List views
\q               # Quit psql
\?               # Help on psql commands
\h               # Help on SQL commands
```

---

## 🛠️ Troubleshooting

### Issue: Cannot switch to postgres user

**Error:**
```
sudo: unknown user: postgres
```

**Solution:**
```bash
# Check if postgres user exists
grep postgres /etc/passwd

# If missing, create postgres user
sudo useradd -r -m -d /var/lib/pgsql -s /bin/bash postgres
```

---

### Issue: psql command not found

**Solution:**
```bash
# Find psql location
which psql
sudo find / -name psql

# Add to PATH if needed
export PATH=$PATH:/usr/pgsql-*/bin
```

---

### Issue: Permission denied

**Error:**
```
ERROR: permission denied to create role
```

**Cause:** Not logged in as superuser

**Solution:**
```bash
# Ensure you're postgres user
whoami    # Should show: postgres

# Or use sudo
sudo -u postgres psql
```

---

### Issue: User already exists

**Error:**
```
ERROR: role "kodekloud_sam" already exists
```

**Solution:**
```sql
-- Drop and recreate
DROP USER kodekloud_sam;
CREATE USER kodekloud_sam WITH PASSWORD 'dCV3szSGNA';

-- Or just change password
ALTER USER kodekloud_sam WITH PASSWORD 'dCV3szSGNA';
```

---

### Issue: Database already exists

**Error:**
```
ERROR: database "kodekloud_db7" already exists
```

**Solution:**
```sql
-- Drop and recreate
DROP DATABASE kodekloud_db7;
CREATE DATABASE kodekloud_db7;
```

---

## 💡 Best Practices

### 1. Strong Passwords

```sql
-- Use complex passwords
CREATE USER myuser WITH PASSWORD 'C0mpl3x!P@ssw0rd#2024';
```

### 2. Limit Permissions

```sql
-- Grant only needed permissions
GRANT CONNECT ON DATABASE mydb TO myuser;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO myuser;
```

### 3. Connection Limits

```sql
-- Limit concurrent connections
CREATE USER myuser WITH PASSWORD 'password' CONNECTION LIMIT 10;
```

### 4. Password Expiration

```sql
-- Set password validity
CREATE USER myuser WITH PASSWORD 'password' VALID UNTIL '2025-12-31';
```

### 5. Role-Based Access

```sql
-- Create role with permissions
CREATE ROLE app_role;
GRANT SELECT, INSERT ON ALL TABLES IN SCHEMA public TO app_role;

-- Assign role to user
GRANT app_role TO myuser;
```

---

## 📚 PostgreSQL User Types

### Superuser

```sql
CREATE USER admin WITH SUPERUSER PASSWORD 'password';
```

**Capabilities:**
- All permissions
- Can create users
- Can create databases
- Bypass all checks

---

### Regular User

```sql
CREATE USER appuser WITH PASSWORD 'password';
```

**Capabilities:**
- Limited by granted permissions
- Cannot create users/databases by default
- Safe for applications

---

### Read-Only User

```sql
CREATE USER readonly WITH PASSWORD 'password';
GRANT CONNECT ON DATABASE mydb TO readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly;
```

**Capabilities:**
- Only read data
- Cannot modify anything

---

## 🔐 Security Considerations

### 1. Authentication Methods

**Configure in `pg_hba.conf`:**
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    kodekloud_db7   kodekloud_sam   0.0.0.0/0              md5
```

### 2. SSL Connections

```sql
-- Require SSL for user
ALTER USER kodekloud_sam WITH ENCRYPTED PASSWORD 'password';
```

### 3. Password Policies

```bash
# Install passwordcheck extension
CREATE EXTENSION IF NOT EXISTS passwordcheck;
```

### 4. Audit Logging

```sql
-- Enable logging
ALTER DATABASE kodekloud_db7 SET log_statement = 'all';
```

---

## 📖 Common SQL Operations

### Create Table

```sql
-- Switch to database
\c kodekloud_db7

-- Create table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Insert Data

```sql
INSERT INTO users (username, email) 
VALUES ('john_doe', 'john@example.com');
```

### Query Data

```sql
SELECT * FROM users;
SELECT username, email FROM users WHERE id = 1;
```

### Update Data

```sql
UPDATE users SET email = 'newemail@example.com' WHERE id = 1;
```

### Delete Data

```sql
DELETE FROM users WHERE id = 1;
```

---

## 🎯 Quick Reference

### PostgreSQL System Databases

| Database | Purpose |
|----------|---------|
| `postgres` | Default database for connections |
| `template0` | Clean template for creating DBs |
| `template1` | Default template for new databases |

### Permission Levels

| Privilege | Description |
|-----------|-------------|
| `SELECT` | Read data |
| `INSERT` | Add new rows |
| `UPDATE` | Modify existing rows |
| `DELETE` | Remove rows |
| `TRUNCATE` | Remove all rows |
| `REFERENCES` | Create foreign keys |
| `TRIGGER` | Create triggers |
| `CREATE` | Create new objects |
| `CONNECT` | Connect to database |
| `TEMPORARY` | Create temp tables |

---

**Day 17 Complete!** 🗄️✨