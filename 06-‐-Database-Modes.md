# Database Modes

**Purpose:** Choose between local or remote PostgreSQL database for NetBox

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)

---

## Table of Contents

- [Overview](#overview)
- [Local Mode (Default)](#local-mode-default)
- [Remote Mode](#remote-mode)
- [Comparison](#comparison)
- [Configuration Examples](#configuration-examples)
- [Migration Between Modes](#migration-between-modes)
- [Performance Considerations](#performance-considerations)
- [Troubleshooting](#troubleshooting)
- [Related Pages](#related-pages)

---

## Overview

NetBox requires a PostgreSQL database to store all your network data (IP addresses, devices, cables, etc.). You have two options for where to install PostgreSQL:

### Local Mode (Default)

**PostgreSQL installed on the same server as NetBox**

```mermaid
graph TB
    subgraph "NetBox Server"
        NetBox[NetBox Application]
        PostgreSQL[PostgreSQL Database]
        NetBox -->|localhost connection| PostgreSQL
    end
```

**Best for:**
- ✅ First-time NetBox installations
- ✅ Small to medium deployments
- ✅ Simple setup (everything in one place)
- ✅ Testing and development

### Remote Mode

**PostgreSQL on a separate database server**

```mermaid
graph LR
    subgraph "NetBox Server"
        NetBox[NetBox Application]
    end
    subgraph "Database Server"
        PostgreSQL[PostgreSQL Database]
    end
    NetBox -->|network connection| PostgreSQL
```

**Best for:**
- ✅ You already have a PostgreSQL server
- ✅ Shared database infrastructure
- ✅ High availability requirements
- ✅ Multiple applications sharing database server

---

## Local Mode (Default)

### What Happens in Local Mode

When you choose local mode, the installer automatically:

1. ✅ Installs PostgreSQL from offline RPMs
2. ✅ Initializes the database cluster
3. ✅ Starts and enables PostgreSQL service
4. ✅ Creates NetBox database and user
5. ✅ Configures authentication (pg_hba.conf)
6. ✅ Connects NetBox to local database

**No manual database setup required!**

### PostgreSQL Version Selection

The installer automatically selects the correct PostgreSQL version for your RHEL release:

| RHEL Version | PostgreSQL Version | Service Name |
|--------------|-------------------|--------------|
| RHEL 8.10 | PostgreSQL 15 | `postgresql-15` |
| RHEL 9.x | PostgreSQL 15 | `postgresql-15` |
| RHEL 10.x | PostgreSQL 16 | `postgresql` |

**Why different versions?**
- RHEL 8/9: PostgreSQL 15 from AppStream module
- RHEL 10: PostgreSQL 16 is the default version

### Installation Steps (Local Mode)

```bash
# 1. Configure for local mode (default)
# In config/install.conf:
DB_MODE="local"

# 2. Run installer
sudo ./netbox-installer.sh install

# 3. Watch installation progress
[INFO] Installing PostgreSQL from offline packages...
[INFO] Initializing PostgreSQL database cluster...
[INFO] Starting PostgreSQL service...
[INFO] Creating NetBox database...
[INFO] Creating NetBox user...
[INFO] Granting database ownership...
[SUCCESS] PostgreSQL configured successfully
```

**Total time:** ~5-7 minutes (part of ~20 minute installation)

### What Gets Installed

**RPM Packages:**
```
postgresql15-server          # PostgreSQL server
postgresql15                 # PostgreSQL client
postgresql15-libs            # PostgreSQL libraries
python3-psycopg2             # Python PostgreSQL adapter
```

**Data Directory:**
```
/var/lib/pgsql/15/data/      # RHEL 8/9
/var/lib/pgsql/data/         # RHEL 10
```

**Service:**
```bash
systemctl status postgresql-15    # RHEL 8/9
systemctl status postgresql       # RHEL 10
```

### Authentication Configuration

The installer configures pg_hba.conf to allow NetBox connections:

```bash
# /var/lib/pgsql/15/data/pg_hba.conf

# NetBox connection rule (added by installer)
host    netbox    netbox    127.0.0.1/32    md5

# Default local connections
host    all       all       127.0.0.1/32    ident
```

**What this means:**
- **Line 1:** NetBox user can connect to netbox database with password (md5)
- **Line 2:** Other users use ident authentication (system user = database user)

### Database Details

**Database name:** `netbox` (default)
**Database user:** `netbox` (default)
**Database password:** Auto-generated strong password
**Connection:** `localhost` (127.0.0.1)
**Port:** 5432 (default PostgreSQL port)

### Verifying Local Mode Installation

Check PostgreSQL is running:

```bash
# Check service status
systemctl status postgresql-15

# Should show: active (running)
```

Check database exists:

```bash
# List databases
sudo -u postgres psql -l | grep netbox

# Should show: netbox | netbox | UTF8 | ...
```

Test connection from NetBox:

```bash
cd /opt/netbox
sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox -c "SELECT version();"

# Should show PostgreSQL version
```

### Advantages of Local Mode

**Simplicity:**
- ✅ One-step installation
- ✅ No network configuration needed
- ✅ No firewall rules to configure
- ✅ No remote authentication setup

**Performance:**
- ✅ Lowest latency (localhost connection)
- ✅ No network overhead
- ✅ Faster database queries

**Security:**
- ✅ Database not exposed to network
- ✅ No remote access vulnerabilities
- ✅ Simpler access control

**Maintenance:**
- ✅ Single server to manage
- ✅ Backups include both app and database
- ✅ Easier troubleshooting

### Disadvantages of Local Mode

**Resource Sharing:**
- ⚠️ NetBox and PostgreSQL compete for CPU/RAM on same server
- ⚠️ Database load affects NetBox performance
- ⚠️ May need more RAM (recommend 8GB+ for production)

**Scalability:**
- ⚠️ Cannot scale database separately
- ⚠️ Limited to single server resources
- ⚠️ No built-in high availability

**Isolation:**
- ⚠️ Database failure = NetBox failure (single point of failure)
- ⚠️ Server maintenance requires downtime for both

---

## Remote Mode

### What is Remote Mode?

Remote mode uses an existing PostgreSQL server on another machine instead of installing PostgreSQL locally.

**Use cases:**
- You have a dedicated database server in your organization
- Multiple applications share the same database server
- You need database clustering or high availability
- You want to separate database load from application load

### Prerequisites

Before using remote mode, you need:

**1. Existing PostgreSQL server**
   - PostgreSQL 12+ installed and running
   - Network accessible from NetBox server
   - Firewall allows connections on port 5432

**2. Network connectivity**
   - NetBox server can reach database server
   - Test with: `ping database-server-hostname`

**3. Admin credentials**
   - PostgreSQL superuser account (usually `postgres`)
   - Ability to create databases and users
   - OR: Pre-created database and user credentials

**4. Authentication configured**
   - pg_hba.conf allows NetBox server IP
   - Password authentication enabled (md5 or scram-sha-256)

### Configuration Options

The installer supports two remote mode scenarios:

#### Option A: Installer Creates Database

**When to use:** You have PostgreSQL admin credentials and want the installer to set everything up.

```bash
# In config/install.conf:
DB_MODE="remote"
DB_HOST="database-server.example.com"
DB_PORT="5432"
DB_NAME="netbox"
DB_USER="netbox"
DB_PASSWORD="<generate>"                   # User password (generated)
DB_ADMIN_USER="postgres"                   # Admin user
DB_ADMIN_PASSWORD="<prompt>"               # Admin password (you enter during install)
```

**What the installer does:**
1. Connects as admin user (postgres)
2. Creates database named `netbox`
3. Creates user named `netbox` with generated password
4. Grants ownership to netbox user
5. Tests connection as netbox user
6. Configures NetBox to use remote database

#### Option B: Use Existing Database

**When to use:** Database and user already created by your DBA.

```bash
# In config/install.conf:
DB_MODE="remote"
DB_HOST="database-server.example.com"
DB_PORT="5432"
DB_NAME="netbox_production"               # Existing database
DB_USER="netbox_app"                      # Existing user
DB_PASSWORD="<prompt>"                    # User password (you enter during install)
# No DB_ADMIN_USER or DB_ADMIN_PASSWORD needed
```

**What the installer does:**
1. Tests connection with provided credentials
2. Verifies database exists
3. Verifies user has necessary permissions
4. Configures NetBox to use remote database

### Installation Steps (Remote Mode)

**Example: Using admin credentials to create database**

```bash
# 1. Prepare database server (on database server):
# - Ensure PostgreSQL is running
# - Configure pg_hba.conf to allow NetBox server IP
# - Reload PostgreSQL configuration

# 2. Configure installer (on NetBox server)
# Edit config/install.conf:
DB_MODE="remote"
DB_HOST="10.0.10.50"
DB_PORT="5432"
DB_NAME="netbox"
DB_USER="netbox"
DB_PASSWORD="<generate>"
DB_ADMIN_USER="postgres"
DB_ADMIN_PASSWORD="<prompt>"

# 3. Run installer
sudo ./netbox-installer.sh install

# 4. Watch installation progress
[INFO] Testing connection to remote PostgreSQL server...
[INFO] Host: 10.0.10.50:5432
[INFO] Connection successful
[INFO] Creating NetBox database on remote server...
[INFO] Database created: netbox
[INFO] Creating user: netbox
[INFO] Granting database ownership...
[SUCCESS] Remote PostgreSQL configured successfully
```

### Database Server Configuration

On your PostgreSQL server, you need to configure network access:

#### 1. Edit postgresql.conf

```bash
# /var/lib/pgsql/data/postgresql.conf

# Allow connections from all interfaces
listen_addresses = '*'

# Or specific interface:
listen_addresses = '10.0.10.50'
```

#### 2. Edit pg_hba.conf

```bash
# /var/lib/pgsql/data/pg_hba.conf

# Allow NetBox server to connect
# FORMAT: host  database  user  address  auth-method

# Allow NetBox server (10.0.10.177) to connect to netbox database
host    netbox    netbox    10.0.10.177/32    md5

# Or allow entire subnet
host    netbox    netbox    10.0.10.0/24      md5
```

#### 3. Reload PostgreSQL

```bash
# Reload configuration (no restart needed)
sudo systemctl reload postgresql

# Or restart if needed
sudo systemctl restart postgresql
```

#### 4. Configure Firewall

```bash
# Allow PostgreSQL port
sudo firewall-cmd --permanent --add-port=5432/tcp
sudo firewall-cmd --reload

# Verify rule
sudo firewall-cmd --list-all
```

### Testing Remote Connection

Before running the installer, test connectivity manually:

```bash
# On NetBox server, test connection
psql -h 10.0.10.50 -p 5432 -U postgres -d postgres -c "SELECT version();"

# You should be prompted for password
# If connection succeeds, you'll see PostgreSQL version
```

**Common connection errors:**

```bash
# Error: Connection refused
psql: error: connection to server at "10.0.10.50", port 5432 failed: Connection refused
# Fix: Check PostgreSQL is running, firewall allows port 5432

# Error: Timeout
psql: error: connection to server at "10.0.10.50", port 5432 failed: timeout
# Fix: Check network connectivity, firewall rules

# Error: Authentication failed
psql: error: connection to server at "10.0.10.50", port 5432 failed: FATAL: password authentication failed
# Fix: Check pg_hba.conf has correct IP and auth method

# Error: No pg_hba.conf entry
psql: error: connection to server at "10.0.10.50", port 5432 failed: FATAL: no pg_hba.conf entry for host "10.0.10.177"
# Fix: Add NetBox server IP to pg_hba.conf
```

### Advantages of Remote Mode

**Resource Isolation:**
- ✅ Database load doesn't affect NetBox performance
- ✅ NetBox load doesn't affect database performance
- ✅ Can scale database separately (more RAM, faster disks)

**Shared Infrastructure:**
- ✅ Multiple applications use same database server
- ✅ Centralized database management
- ✅ Shared backup infrastructure

**High Availability:**
- ✅ Can use PostgreSQL clustering (external setup)
- ✅ Database failover without NetBox changes
- ✅ Database maintenance without NetBox downtime

**Specialization:**
- ✅ Database server optimized for database workload
- ✅ NetBox server optimized for application workload
- ✅ Separate tuning for each component

### Disadvantages of Remote Mode

**Complexity:**
- ⚠️ More servers to manage
- ⚠️ Network configuration required
- ⚠️ Firewall rules needed
- ⚠️ Authentication setup required

**Network Dependency:**
- ⚠️ Network latency affects performance
- ⚠️ Network issues break NetBox functionality
- ⚠️ Requires reliable network connection

**Security:**
- ⚠️ Database exposed to network
- ⚠️ More attack surface
- ⚠️ Requires secure network (VPN, private network)

**Backup Coordination:**
- ⚠️ Must backup database and application separately
- ⚠️ Ensuring backup consistency requires coordination

---

## Comparison

### Quick Decision Matrix

| Factor | Local Mode | Remote Mode |
|--------|------------|-------------|
| **Setup Complexity** | ⭐ Simple | ⭐⭐⭐ Complex |
| **Installation Time** | 20 minutes | 30-45 minutes |
| **Performance** | ⭐⭐⭐ Best (localhost) | ⭐⭐ Good (network latency) |
| **Resource Requirements** | 8GB RAM (shared) | 4GB RAM (NetBox) + separate DB server |
| **High Availability** | ❌ Not built-in | ✅ Possible with clustering |
| **Scalability** | ⭐⭐ Limited to one server | ⭐⭐⭐ Independent scaling |
| **Maintenance** | ⭐⭐⭐ One server | ⭐⭐ Two servers |
| **Security** | ⭐⭐⭐ Database not exposed | ⭐⭐ Database on network |
| **Backup** | ⭐⭐⭐ Everything together | ⭐⭐ Separate backup needed |

### When to Choose Local Mode

Choose **Local Mode** if:

- ✅ This is your first NetBox installation
- ✅ You don't have an existing database server
- ✅ You want the simplest setup
- ✅ You have 8GB+ RAM on NetBox server
- ✅ You're testing or in development
- ✅ You have fewer than 10,000 devices in NetBox
- ✅ You want automatic backups to include database

**Example scenarios:**
- Small organization with one NetBox instance
- Lab or test environment
- Getting started with NetBox
- Limited infrastructure resources

### When to Choose Remote Mode

Choose **Remote Mode** if:

- ✅ You have a dedicated PostgreSQL server already
- ✅ Multiple applications share your database infrastructure
- ✅ You need database clustering for high availability
- ✅ You want to scale database independently
- ✅ Your organization has DBA team managing databases
- ✅ You have compliance requirements for database isolation
- ✅ You have more than 10,000 devices in NetBox

**Example scenarios:**
- Enterprise with centralized database infrastructure
- Multiple NetBox instances sharing database server
- High availability requirements
- Large-scale deployments (10,000+ devices)

---

## Configuration Examples

### Example 1: Basic Local Mode

```bash
# config/install.conf

# Installation Settings
INSTALL_PATH="/opt/netbox"
NETBOX_VERSION="4.4.9"

# Database Settings (Local Mode)
DB_MODE="local"
DB_NAME="netbox"
DB_USER="netbox"
DB_PASSWORD="<generate>"          # Installer generates strong password

# NetBox Settings
SECRET_KEY="<generate>"
CREATE_SUPERUSER="yes"
SUPERUSER_USERNAME="admin"
SUPERUSER_EMAIL="admin@example.com"
SUPERUSER_PASSWORD="<prompt>"     # You enter during install
```

### Example 2: Remote Mode with Admin Credentials

```bash
# config/install.conf

# Installation Settings
INSTALL_PATH="/opt/netbox"
NETBOX_VERSION="4.4.9"

# Database Settings (Remote Mode - Create Database)
DB_MODE="remote"
DB_HOST="postgresql.example.com"
DB_PORT="5432"
DB_NAME="netbox_prod"
DB_USER="netbox_app"
DB_PASSWORD="<generate>"          # User password (generated)
DB_ADMIN_USER="postgres"          # PostgreSQL admin
DB_ADMIN_PASSWORD="<prompt>"      # Admin password (prompted)

# NetBox Settings
SECRET_KEY="<generate>"
CREATE_SUPERUSER="yes"
SUPERUSER_USERNAME="admin"
SUPERUSER_EMAIL="admin@example.com"
SUPERUSER_PASSWORD="<prompt>"
```

### Example 3: Remote Mode with Existing Database

```bash
# config/install.conf

# Installation Settings
INSTALL_PATH="/opt/netbox"
NETBOX_VERSION="4.4.9"

# Database Settings (Remote Mode - Use Existing)
DB_MODE="remote"
DB_HOST="10.0.10.50"
DB_PORT="5432"
DB_NAME="netbox_production"       # Database created by DBA
DB_USER="netbox_application"      # User created by DBA
DB_PASSWORD="<prompt>"            # User password (entered during install)
# No admin credentials needed

# NetBox Settings
SECRET_KEY="<generate>"
CREATE_SUPERUSER="yes"
SUPERUSER_USERNAME="admin"
SUPERUSER_EMAIL="admin@example.com"
SUPERUSER_PASSWORD="<prompt>"
```

---

## Migration Between Modes

### Local to Remote Migration

If you start with local mode and later want to move to remote mode:

**Steps:**

1. **Set up remote PostgreSQL server**
2. **Backup current NetBox database:**
   ```bash
   sudo -u postgres pg_dump netbox > /tmp/netbox-backup.sql
   ```

3. **Transfer backup to remote server:**
   ```bash
   scp /tmp/netbox-backup.sql user@db-server:/tmp/
   ```

4. **Create database on remote server:**
   ```bash
   # On database server
   sudo -u postgres psql -c "CREATE DATABASE netbox;"
   sudo -u postgres psql -c "CREATE USER netbox WITH PASSWORD 'strong-password';"
   sudo -u postgres psql -c "ALTER DATABASE netbox OWNER TO netbox;"
   ```

5. **Restore backup on remote server:**
   ```bash
   sudo -u postgres psql netbox < /tmp/netbox-backup.sql
   ```

6. **Update NetBox configuration:**
   ```bash
   # On NetBox server, edit /opt/netbox/netbox/netbox/configuration.py:
   DATABASE = {
       'ENGINE': 'django.db.backends.postgresql',
       'NAME': 'netbox',
       'USER': 'netbox',
       'PASSWORD': 'strong-password',
       'HOST': 'db-server.example.com',  # Changed from localhost
       'PORT': '5432',
   }
   ```

7. **Test connection:**
   ```bash
   cd /opt/netbox
   source venv/bin/activate
   python netbox/manage.py check
   ```

8. **Restart NetBox:**
   ```bash
   sudo systemctl restart netbox netbox-rq
   ```

9. **Verify web access**

10. **Stop and disable local PostgreSQL (optional):**
    ```bash
    sudo systemctl stop postgresql-15
    sudo systemctl disable postgresql-15
    ```

### Remote to Local Migration

To move from remote to local mode (less common):

1. **Backup remote database**
2. **Install PostgreSQL locally**
3. **Restore backup locally**
4. **Update NetBox configuration to use localhost**
5. **Restart NetBox services**

---

## Performance Considerations

### Database Tuning (Local Mode)

For local mode, tune PostgreSQL for shared resources:

```bash
# /var/lib/pgsql/15/data/postgresql.conf

# Memory (adjust based on available RAM)
shared_buffers = 256MB              # 25% of RAM (for 8GB system)
effective_cache_size = 4GB          # 50% of RAM
work_mem = 8MB                      # Per connection
maintenance_work_mem = 64MB         # For maintenance operations

# Connections
max_connections = 100               # Adjust based on usage

# Query performance
random_page_cost = 1.1              # For SSD storage
effective_io_concurrency = 200      # For SSD storage
```

After changes:
```bash
sudo systemctl restart postgresql-15
```

### Database Tuning (Remote Mode)

For remote mode, optimize database server for database workload:

```bash
# More aggressive settings since dedicated server

shared_buffers = 2GB                # 25% of 8GB RAM
effective_cache_size = 6GB          # 75% of RAM
work_mem = 16MB
maintenance_work_mem = 512MB
max_connections = 200
```

### Network Optimization (Remote Mode)

Minimize latency:
- ✅ Use dedicated network segment for database traffic
- ✅ Use jumbo frames if supported (MTU 9000)
- ✅ Consider 10Gbps network for high traffic
- ✅ Place database server in same subnet as NetBox

---

## Troubleshooting

### Local Mode Issues

#### Problem: PostgreSQL Service Won't Start

```bash
systemctl status postgresql-15
# Shows: failed
```

**Check logs:**
```bash
journalctl -u postgresql-15 -n 50
```

**Common causes:**
- Data directory permissions incorrect
- Port 5432 already in use
- Insufficient disk space
- SELinux denials

**Solutions:**
```bash
# Check data directory
ls -ld /var/lib/pgsql/15/data/
# Should be: drwx------. postgres postgres

# Check port
netstat -tlnp | grep 5432

# Check disk space
df -h /var/lib/pgsql/

# Check SELinux
ausearch -m AVC -ts recent | grep postgres
```

#### Problem: NetBox Can't Connect to Database

```bash
cd /opt/netbox
source venv/bin/activate
python netbox/manage.py check
# Shows: OperationalError: FATAL: authentication failed
```

**Check pg_hba.conf:**
```bash
sudo cat /var/lib/pgsql/15/data/pg_hba.conf | grep netbox
# Should show: host netbox netbox 127.0.0.1/32 md5
```

**Test connection manually:**
```bash
sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox
# Enter password when prompted
```

### Remote Mode Issues

#### Problem: Connection Refused

**Symptom:**
```bash
psql: error: connection to server at "10.0.10.50", port 5432 failed: Connection refused
```

**Solutions:**

1. **Check PostgreSQL is running (on database server):**
   ```bash
   systemctl status postgresql
   ```

2. **Check listen_addresses:**
   ```bash
   sudo grep listen_addresses /var/lib/pgsql/data/postgresql.conf
   # Should be: listen_addresses = '*' or specific IP
   ```

3. **Check firewall (on database server):**
   ```bash
   sudo firewall-cmd --list-all | grep 5432
   # Should show: ports: 5432/tcp
   ```

4. **Test from NetBox server:**
   ```bash
   telnet 10.0.10.50 5432
   # Should connect
   ```

#### Problem: Authentication Failed

**Symptom:**
```bash
psql: error: FATAL: password authentication failed for user "netbox"
```

**Solutions:**

1. **Check pg_hba.conf has correct entry:**
   ```bash
   sudo grep netbox /var/lib/pgsql/data/pg_hba.conf
   # Should show: host netbox netbox 10.0.10.177/32 md5
   ```

2. **Verify NetBox server IP:**
   ```bash
   # On NetBox server
   ip addr show
   ```

3. **Check user exists:**
   ```bash
   # On database server
   sudo -u postgres psql -c "\du" | grep netbox
   ```

4. **Reset password:**
   ```bash
   sudo -u postgres psql -c "ALTER USER netbox WITH PASSWORD 'new-password';"
   ```

---

## Related Pages

### Getting Started
- [01 ‐ Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide) - Initial installation procedures
- [02 ‐ Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference) - Database configuration options

### Managing NetBox
- [05 ‐ Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/05-%E2%80%90-Backup-and-Restore) - Database backup considerations
- [04 ‐ Update and Rollback](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Update-and-Rollback) - Update procedures

### Security & Compliance
- [06 ‐ Security Hardening](/kismetgerald/netbox-offline-installer/wiki/06-%E2%80%90-Security-Hardening) - Database security
- [08 ‐ STIG Compliance](/kismetgerald/netbox-offline-installer/wiki/08-%E2%80%90-STIG-Compliance) - Compliance considerations

### Troubleshooting
- [10 ‐ Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-Troubleshooting) - Database-related issues
- [12 ‐ Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System) - Database logs

---

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)
