# Configuration Reference

Complete documentation of all configuration options for NetBox Offline Installer.

## Table of Contents

- [Configuration File Overview](#configuration-file-overview)
- [Configuration Tokens](#configuration-tokens)
- [Installation Settings](#installation-settings)
- [Database Configuration](#database-configuration)
- [Redis Configuration](#redis-configuration)
- [NetBox Application Settings](#netbox-application-settings)
- [Superuser Settings](#superuser-settings)
- [Web Server Configuration](#web-server-configuration)
- [Security Settings](#security-settings)
- [Backup Settings](#backup-settings)
- [VM Snapshot Settings](#vm-snapshot-settings)
- [Logging Settings](#logging-settings)
- [STIG Assessment Settings](#stig-assessment-settings)
- [Environment Variables](#environment-variables)

---

## Configuration File Overview

### What is a Configuration File?

A configuration file is a text file containing all your installation settings in one place. Think of it like a form you fill out once, then the installer reads it and uses those settings automatically.

**When do I need one?**
- **Silent mode installation:** No prompts, completely automated
- **Multiple installations:** Same settings on multiple servers
- **Documentation:** Record your installation decisions
- **Automation:** Using Ansible, Terraform, or scripts

**When don't I need one?**
- **Interactive mode:** Installer prompts you for each setting
- **First time installation:** Learn by being prompted for each option
- **One-time manual install:** Easier to just answer prompts

### File Location

Configuration files are located in the `config/` directory:

```
config/
├── install.conf.example    # Example with all options documented
└── defaults.conf           # Default values (DO NOT MODIFY)
```

### Creating Your Configuration File

```bash
# Step 1: Copy the example
cp config/install.conf.example config/install.conf

# Step 2: Edit with your settings
vim config/install.conf
# or use nano: nano config/install.conf

# Step 3: Use it during installation
sudo ./netbox-installer.sh install -c config/install.conf -p .
```

### Configuration File Format

The format is simple: `SETTING_NAME="value"`

```bash
# This is a comment - lines starting with # are ignored

# Setting with a value
DB_NAME="netbox"

# Setting with a special token
DB_PASSWORD="<generate>"

# Setting with multiple values (space-separated)
ALLOWED_HOSTS="netbox.example.com 192.168.1.100 localhost"
```

**Rules:**
- Setting names are ALL_CAPS
- Values are in quotes: "value"
- Comments start with #
- Blank lines are ignored
- One setting per line

---

## Configuration Tokens

Special tokens provide secure ways to handle passwords and generated values.

### `<generate>` Token

**What it does:** Automatically generates a strong random value

**When to use:**
- Database passwords (DB_PASSWORD)
- Django secret keys (SECRET_KEY)
- Any password you don't need to remember

**Example:**
```bash
DB_PASSWORD="<generate>"
SECRET_KEY="<generate>"
```

**What happens:**
- Installer creates cryptographically secure random string (32 characters)
- Uses letters, numbers, and special characters
- Different every time you install
- Stored securely in NetBox configuration (not in your config file)

**Advantages:**
- Very strong passwords (impossible to guess)
- You don't have to think of passwords
- Never stored in plaintext anywhere

### `<prompt>` Token

**What it does:** Asks you to type the value when you run the installer

**When to use:**
- Superuser password (you need to remember this to log in!)
- Remote database admin password (sensitive credentials)
- Any password you need to know or remember

**Example:**
```bash
SUPERUSER_PASSWORD="<prompt>"
DB_ADMIN_PASSWORD="<prompt>"
```

**What happens:**
- During installation, you're prompted to enter the password
- Shows asterisks (********) as you type for security
- Never stored in your config file (more secure)
- Asks for confirmation to prevent typos

**Advantages:**
- Keeps passwords out of config files
- You choose the password
- Prevents passwords from being in version control or backups

### Token Comparison Table

| Token | Use Case | Example | Security | Convenience |
|-------|----------|---------|----------|-------------|
| `<generate>` | Technical passwords you don't need to remember | DB_PASSWORD | ⭐⭐⭐⭐⭐ Highest | ⭐⭐⭐⭐⭐ Easiest |
| `<prompt>` | Passwords you need to know (login passwords) | SUPERUSER_PASSWORD | ⭐⭐⭐⭐ High | ⭐⭐⭐ Moderate |
| Plain text | **NOT RECOMMENDED** (only for testing) | "MyPassword123" | ⭐ Very Low | ⭐⭐⭐⭐ Easy but unsafe |

**Security Best Practice:** Never put actual passwords in config files. Always use `<generate>` or `<prompt>` tokens.

---

## Installation Settings

Settings that control where and how NetBox is installed.

### `INSTALL_PATH`

**What it is:** Directory where NetBox will be installed

**Default:** `/opt/netbox`

**Options:**
- `/opt/netbox` - Standard location (recommended)
- `/apps/netbox` - Alternative if your organization uses /apps
- Any absolute path - Custom location of your choice

**Example:**
```bash
INSTALL_PATH="/opt/netbox"
```

**What's installed here:**
- NetBox application files
- Python virtual environment
- Configuration files
- Media uploads
- Static files (CSS, JavaScript, images)

**Disk space required:** ~2GB

**Ownership:** The `netbox` system user will own this directory

**Can I change it later?** Technically yes, but very complex. Choose the right location initially.

### `NETBOX_VERSION`

**What it is:** Version of NetBox being installed

**Default:** Auto-detected from package manifest

**You don't usually set this manually** - it's automatically determined from the package you built.

**Example:**
```bash
NETBOX_VERSION="4.4.9"
```

**When would I override this?**
- Testing a development/beta version
- Building from custom NetBox source

**How to set during build:**
```bash
# Override NetBox version during package build
NETBOX_VERSION="4.4.8" sudo ./netbox-installer.sh build
```

---

## Database Configuration

PostgreSQL database settings. NetBox stores all its data in a PostgreSQL database.

### `DB_MODE`

**What it is:** Where to install the PostgreSQL database

**Default:** `local`

**Options:**
- `local` - Install PostgreSQL on the same server as NetBox (simpler)
- `remote` - Connect to existing PostgreSQL server on another machine (more complex)

**Example:**
```bash
DB_MODE="local"
```

**Which should I use?**

| Choose `local` if... | Choose `remote` if... |
|---------------------|----------------------|
| ✅ This is your first NetBox installation | ✅ You already have a PostgreSQL server |
| ✅ You want simple setup | ✅ You have a dedicated database server |
| ✅ NetBox is the only application | ✅ You need database clustering/HA |
| ✅ Small to medium deployment | ✅ Multiple applications share database server |

**Local mode diagram:**
```
┌─────────────────────────────┐
│      NetBox Server          │
│                             │
│  ┌──────────┐  ┌─────────┐ │
│  │  NetBox  │─▶│PostgreSQL│ │
│  │   App    │  │ Database │ │
│  └──────────┘  └─────────┘ │
└─────────────────────────────┘
```

**Remote mode diagram:**
```
┌──────────────────┐         ┌─────────────────┐
│  NetBox Server   │         │  Database Server│
│                  │         │                 │
│  ┌──────────┐   │         │  ┌─────────┐   │
│  │  NetBox  │───┼────────▶│  │PostgreSQL│   │
│  │   App    │   │ Network │  │ Database │   │
│  └──────────┘   │         │  └─────────┘   │
└──────────────────┘         └─────────────────┘
```

### `DB_HOST`

**What it is:** Hostname or IP address of PostgreSQL server

**Default:** `localhost`

**Examples:**
```bash
# Local installation
DB_HOST="localhost"

# Remote database server by IP
DB_HOST="192.168.1.50"

# Remote database server by hostname
DB_HOST="postgres.example.com"
```

**For local mode:** Always use `localhost`

**For remote mode:** Use the IP address or hostname of your database server

### `DB_PORT`

**What it is:** TCP port PostgreSQL listens on

**Default:** `5432`

**Example:**
```bash
DB_PORT="5432"
```

**When would I change this?**
- Your database server uses a non-standard port
- Security policy requires custom port
- Multiple PostgreSQL instances on same server

**Port number must be between 1024-65535** (numbers below 1024 require special permissions)

### `DB_NAME`

**What it is:** Name of the database that stores NetBox data

**Default:** `netbox`

**Example:**
```bash
DB_NAME="netbox"
```

**What happens:**
- In local mode: This database is created automatically
- In remote mode: This database is created if admin credentials provided, or must exist already

**Can I use a different name?** Yes, but `netbox` is standard and simplifies troubleshooting.

### `DB_USER`

**What it is:** PostgreSQL username that NetBox uses to connect to the database

**Default:** `netbox`

**Example:**
```bash
DB_USER="netbox"
```

**What happens:**
- In local mode: This user is created automatically
- In remote mode: This user is created if admin credentials provided, or must exist already

**This is NOT the superuser account** - it's the database user (different from NetBox web interface login).

### `DB_PASSWORD`

**What it is:** Password for the database user

**Default:** `<generate>`

**Security:** NEVER store plaintext passwords here!

**Examples:**
```bash
# RECOMMENDED: Auto-generate strong password
DB_PASSWORD="<generate>"

# Alternative: Prompt during installation
DB_PASSWORD="<prompt>"

# NOT RECOMMENDED: Plaintext password
DB_PASSWORD="insecure-password-123"
```

**Why use `<generate>`?**
- Creates very strong random password (32 characters)
- You don't need to remember it (NetBox uses it automatically)
- Never stored in plaintext in config file
- More secure than passwords you think of

**Where is the password stored?** In `/opt/netbox/netbox/netbox/configuration.py` (only readable by root and netbox user)

### `DB_ADMIN_USER`

**What it is:** PostgreSQL administrator username (remote mode only)

**Default:** `""` (empty - not used)

**When needed:** Only for remote mode when database/user don't exist yet

**Example:**
```bash
# Remote mode: Need to create database and user
DB_ADMIN_USER="postgres"

# Remote mode: Database and user already exist
DB_ADMIN_USER=""
```

**What it's used for:**
- Creating the database (if it doesn't exist)
- Creating the database user (if it doesn't exist)
- Granting permissions to the database user

**Common admin usernames:**
- `postgres` - Default PostgreSQL superuser
- `admin` - Some installations use this
- Whatever your DBA told you to use

**Leave empty if:**
- Using local mode (not needed)
- Database and user already exist on remote server
- Your DBA will create database/user manually

### `DB_ADMIN_PASSWORD`

**What it is:** Password for PostgreSQL administrator (remote mode only)

**Default:** `<prompt>`

**Security:** MUST use `<prompt>` token!

**Example:**
```bash
# REQUIRED: Prompt for password at runtime
DB_ADMIN_PASSWORD="<prompt>"

# NEVER DO THIS: Plaintext password
DB_ADMIN_PASSWORD="admin-password"
```

**Why `<prompt>` is required:**
- Admin credentials are highly sensitive
- You don't want them in a config file
- You don't want them in version control
- You don't want them in backups

**Only needed if `DB_ADMIN_USER` is set.**

---

## Redis Configuration

Redis is an in-memory data store used by NetBox for caching and task queuing.

**What is Redis?** A fast in-memory database that NetBox uses to:
- Cache frequently accessed data (makes NetBox faster)
- Queue background jobs (like report generation)
- Store temporary session data

### `REDIS_HOST`

**What it is:** Hostname or IP address of Redis server

**Default:** `localhost`

**Examples:**
```bash
# Local Redis (typical)
REDIS_HOST="localhost"

# Remote Redis server
REDIS_HOST="redis.example.com"
```

**Most installations use local Redis** on the same server as NetBox.

### `REDIS_PORT`

**What it is:** TCP port Redis listens on

**Default:** `6379`

**Example:**
```bash
REDIS_PORT="6379"
```

**When would I change this?**
- Using non-standard Redis port
- Multiple Redis instances on same server

### `REDIS_DATABASE`

**What it is:** Redis database number for task queue

**Default:** `0`

**Example:**
```bash
REDIS_DATABASE="0"
```

**What's a Redis database number?** Redis can have multiple logical databases (0-15). NetBox uses two different databases:
- One for caching
- One for task queuing

**Must be different from `REDIS_CACHE_DATABASE`**

**Most users never need to change this.**

### `REDIS_CACHE_DATABASE`

**What it is:** Redis database number for caching

**Default:** `1`

**Example:**
```bash
REDIS_CACHE_DATABASE="1"
```

**Must be different from `REDIS_DATABASE`** (can't use same database for both purposes)

**Most users never need to change this.**

---

## NetBox Application Settings

Core NetBox application configuration.

### `ALLOWED_HOSTS`

**What it is:** List of hostnames/IP addresses that can access NetBox

**Default:** Auto-detected (hostname, FQDN, all IP addresses, and wildcard)

**Security:** This is a Django security feature that prevents HTTP Host header attacks

**Examples:**
```bash
# Single hostname
ALLOWED_HOSTS="netbox.example.com"

# Multiple values (space-separated)
ALLOWED_HOSTS="netbox.example.com 192.168.1.100 netbox"

# Wildcard (allows any hostname - NOT recommended for production)
ALLOWED_HOSTS="*"

# Auto-detection (installer figures it out)
ALLOWED_HOSTS=""
```

**What happens with auto-detection:**
- Installer detects server's FQDN: `netbox.example.com`
- Detects short hostname: `netbox`
- Detects all IP addresses: `192.168.1.100`, `10.0.10.177`
- Adds wildcard `*` for flexibility
- Result: `['netbox.example.com', 'netbox', '192.168.1.100', '10.0.10.177', '*']`

**Why do I need this?**

When users access NetBox, their browser sends the hostname/IP they typed in the URL. Django checks that hostname against `ALLOWED_HOSTS`. If it matches, the request is processed. If not, you get an error.

**Security implications:**
- ✅ Specific hostnames: Most secure, but must include all ways users access NetBox
- ⚠️ Wildcard (`*`): Allows any hostname, less secure but convenient for testing
- 🔒 Empty (auto-detect): Good balance - includes all server addresses plus wildcard

**When would I customize this?**
- Production environment (remove wildcard, list specific hostnames)
- Load balancer or reverse proxy (include load balancer hostname)
- Multiple DNS names point to NetBox (include all of them)

### `SECRET_KEY`

**What it is:** Django secret key for cryptographic signing

**Default:** `<generate>`

**Security:** THIS MUST BE KEPT SECRET!

**Example:**
```bash
# RECOMMENDED: Auto-generate
SECRET_KEY="<generate>"

# Alternative: Provide your own (must be random!)
SECRET_KEY="your-very-long-random-string-here"
```

**What is it used for?**
- Session security
- Password reset tokens
- CSRF protection (prevents form hijacking attacks)
- Cookie signing

**Requirements:**
- At least 50 characters long
- Random and unique
- Must not be shared between installations
- Must not be in version control

**Why use `<generate>`?**
- Creates cryptographically secure 50+ character string
- Guaranteed unique and random
- Meets all Django security requirements
- You don't have to think about it

**What if I lose the secret key?**
- Active sessions will be invalidated (users logged out)
- Password reset tokens won't work
- Need to generate a new one and restart NetBox
- **Don't lose it!** It's stored securely in configuration file

---

## Superuser Settings

The initial administrator account for NetBox web interface.

### `CREATE_SUPERUSER`

**What it is:** Whether to create initial admin account

**Default:** `yes`

**Options:** `yes` or `no`

**Example:**
```bash
CREATE_SUPERUSER="yes"
```

**When would I set to `no`?**
- You already have a superuser from previous installation
- You're reinstalling and want to keep existing user accounts
- You'll create users manually later

**If set to `yes`, you must provide:**
- `SUPERUSER_USERNAME`
- `SUPERUSER_EMAIL`
- `SUPERUSER_PASSWORD`

### `SUPERUSER_USERNAME`

**What it is:** Username for initial admin account

**Default:** `admin`

**Example:**
```bash
SUPERUSER_USERNAME="admin"
```

**This is what you'll type to log into NetBox** (on the web interface login page)

**Requirements:**
- Can't contain spaces
- Can contain letters, numbers, and these characters: @, +, ., -, _
- Should be memorable (you need to type it to log in)

**Common choices:**
- `admin` - Standard default
- `administrator` - Longer but clear
- Your username - Personal account for testing
- Your organization's standard (e.g., `netbox-admin`)

### `SUPERUSER_EMAIL`

**What it is:** Email address for superuser account

**Default:** `admin@example.com`

**Example:**
```bash
SUPERUSER_EMAIL="admin@example.com"
```

**What it's used for:**
- Password reset emails (if you enable email in NetBox)
- System notifications
- Change notifications (if configured)

**Can be changed later in NetBox web interface.**

### `SUPERUSER_PASSWORD`

**What it is:** Password for superuser account

**Default:** `<prompt>`

**Security:** Use `<prompt>` token to keep it out of config file!

**Examples:**
```bash
# RECOMMENDED: Prompt during installation
SUPERUSER_PASSWORD="<prompt>"

# Alternative: Auto-generate and display (you must write it down!)
SUPERUSER_PASSWORD="<generate>"

# NOT RECOMMENDED: Plaintext
SUPERUSER_PASSWORD="MyPassword123"
```

**Password requirements (Django enforces these):**
- Minimum 8 characters
- Can't be too common (e.g., "password")
- Can't be entirely numeric
- Can't be too similar to username or email

**Password tips:**
- Use a strong, unique password
- Don't reuse passwords from other accounts
- Write it down in a secure location (you need it to log in!)
- Consider using a password manager

---

## Web Server Configuration

Nginx web server settings. Nginx acts as reverse proxy, handling HTTP/HTTPS requests and forwarding them to NetBox.

**What is Nginx?** A web server that sits in front of NetBox:
- Handles HTTP and HTTPS requests from users
- Serves static files (images, CSS, JavaScript) directly (faster)
- Forwards dynamic requests to NetBox application
- Provides SSL/TLS encryption (HTTPS)

### `NGINX_SERVER_NAME`

**What it is:** Server name for Nginx virtual host configuration

**Default:** Auto-detected (uses system hostname)

**Example:**
```bash
NGINX_SERVER_NAME="netbox.example.com"
```

**Should match one of the hostnames in `ALLOWED_HOSTS`**

**What it's used for:**
- Nginx uses this to identify requests meant for NetBox
- Appears in logs
- Used for SSL certificate CN/SAN (Common Name/Subject Alternative Name)

**Best practice:** Use the primary FQDN users will type in their browser

### `NGINX_ENABLE_SSL`

**What it is:** Enable HTTPS (encrypted) access

**Default:** `yes` (recommended for production)

**Options:** `yes` or `no`

**Example:**
```bash
NGINX_ENABLE_SSL="yes"
```

**HTTP vs HTTPS:**

| HTTP (no SSL) | HTTPS (SSL enabled) |
|---------------|---------------------|
| Port 80 | Port 443 |
| Unencrypted | Encrypted |
| Faster (no encryption overhead) | Slightly slower |
| ⚠️ Passwords sent in clear text | 🔒 All data encrypted |
| Good for testing only | **Required for production** |

**Why use HTTPS?**
- Encrypts all communication (passwords, data)
- Prevents eavesdropping on network
- Prevents man-in-the-middle attacks
- Industry standard for web security
- Often required by security policies

### `NGINX_SSL_MODE`

**What it is:** How to get SSL certificates

**Default:** `self-signed`

**Options:**
- `self-signed` - Auto-generate self-signed certificate (testing only)
- `provided` - Use existing certificate files (production)

**Example:**
```bash
# Testing/development
NGINX_SSL_MODE="self-signed"

# Production with real certificates
NGINX_SSL_MODE="provided"
```

**Self-signed certificates:**
- ✅ Generated automatically
- ✅ Free
- ✅ Easy (no setup needed)
- ❌ Browser shows security warning
- ❌ Users must click "Advanced" → "Continue anyway"
- ❌ Only for testing/development

**Provided certificates:**
- ✅ No browser warnings
- ✅ Users can access normally
- ✅ Professional appearance
- ❌ Requires obtaining certificate first
- ❌ Usually costs money (unless using Let's Encrypt or internal CA)
- ✅ Required for production

**Where to get real certificates:**
- Commercial CA: GoDaddy, DigiCert, etc. (costs $50-300/year)
- Let's Encrypt: Free certificates (must be obtained on internet-connected system)
- Internal CA: Your organization's certificate authority

### `NGINX_SSL_CERT_PATH`

**What it is:** Path to SSL certificate file

**Required when:** `NGINX_SSL_MODE="provided"`

**Example:**
```bash
NGINX_SSL_CERT_PATH="/etc/pki/tls/certs/netbox.crt"
```

**What is a certificate file?**
- Contains your public key and server identity
- File format: PEM (text file starting with `-----BEGIN CERTIFICATE-----`)
- File extension: Usually `.crt` or `.pem`

**Must exist before installation** (installer won't create it)

**Leave empty if using `self-signed` mode**

### `NGINX_SSL_KEY_PATH`

**What it is:** Path to SSL private key file

**Required when:** `NGINX_SSL_MODE="provided"`

**Example:**
```bash
NGINX_SSL_KEY_PATH="/etc/pki/tls/private/netbox.key"
```

**What is a private key file?**
- Your secret key for SSL encryption
- File format: PEM (text file starting with `-----BEGIN PRIVATE KEY-----` or `-----BEGIN RSA PRIVATE KEY-----`)
- File extension: Usually `.key` or `.pem`
- **MUST BE KEPT SECRET!**

**Security:**
- File permissions should be 600 (readable only by root)
- Never share or expose this file
- Never commit to version control

**Must exist before installation**

**Leave empty if using `self-signed` mode**

### `GUNICORN_BIND`

**What it is:** IP address and port where NetBox application listens

**Default:** `127.0.0.1:8001`

**Example:**
```bash
GUNICORN_BIND="127.0.0.1:8001"
```

**What is Gunicorn?** The Python WSGI HTTP server that runs NetBox application.

**Architecture:**
```
User Browser → Nginx (port 80/443) → Gunicorn (port 8001) → NetBox
```

**Why 127.0.0.1?**
- `127.0.0.1` means localhost only (not accessible from network)
- Only Nginx (on same server) can reach it
- Security: Users can't bypass Nginx by accessing port 8001 directly

**Should I change this?**
- **No**, unless you have a very specific reason
- Changing to `0.0.0.0:8001` would expose port 8001 to network (security risk)

---

## Security Settings

SELinux and FAPolicyD security configuration.

**What are SELinux and FAPolicyD?**
- **SELinux:** Mandatory Access Control system that restricts what programs can do
- **FAPolicyD:** Application whitelisting that controls which programs can run

Both are security features on RHEL systems, especially STIG-hardened systems.

### `ENABLE_SELINUX`

**What it is:** Whether to configure SELinux for NetBox

**Default:** `auto`

**Options:**
- `auto` - Apply if SELinux is installed (recommended)
- `yes` - Force apply (fails if SELinux not available)
- `no` - Skip SELinux configuration

**Example:**
```bash
ENABLE_SELINUX="auto"
```

**What the installer does:**
- Sets file contexts on NetBox files (labels that tell SELinux what files are)
- Enables necessary SELinux booleans (permissions like "allow Nginx to network connect")
- Creates custom policy if needed

**What are file contexts?** SELinux labels that identify files:
- `httpd_sys_content_t` - Static files (images, CSS)
- `httpd_sys_rw_content_t` - Writable files (uploads, media)
- `httpd_sys_script_exec_t` - Executable scripts

**What are booleans?** Switches that enable specific permissions:
- `httpd_can_network_connect` - Allow Nginx to connect to Gunicorn (NetBox)
- `httpd_can_network_connect_db` - Allow Nginx to connect to database

**Why use `auto`?**
- Works on systems with or without SELinux
- Configures SELinux if present
- Doesn't fail if SELinux not installed

**When would I use `no`?**
- Testing with SELinux disabled
- Non-RHEL system without SELinux
- **Not recommended for production!**

### `ENABLE_FAPOLICYD`

**What it is:** Whether to configure FAPolicyD for NetBox

**Default:** `auto`

**Options:**
- `auto` - Apply if FAPolicyD is active (recommended)
- `yes` - Force apply (fails if FAPolicyD not running)
- `no` - Skip FAPolicyD configuration

**Example:**
```bash
ENABLE_FAPOLICYD="auto"
```

**What the installer does:**
- Adds trust rules for Python interpreter
- Adds trust rules for NetBox installation directory
- Adds trust rules for virtual environment
- Updates FAPolicyD database

**What are trust rules?** They tell FAPolicyD "these programs are allowed to run"

**Rules added:**
```
# Allow Python interpreter
trust path=/usr/bin/python3.11

# Allow NetBox installation
trust path=/opt/netbox/

# Allow Python virtual environment
trust path=/opt/netbox/venv/
```

**Why use `auto`?**
- Works on systems with or without FAPolicyD
- Configures FAPolicyD if active
- Doesn't fail if FAPolicyD not installed (e.g., Rocky/AlmaLinux)

**When would I use `no`?**
- Non-RHEL system without FAPolicyD
- Testing environment where FAPolicyD disabled
- **Not recommended for production RHEL systems!**

---

## Backup Settings

Automatic backup configuration. The installer creates backups automatically during installation and updates.

**What gets backed up?**
- PostgreSQL database (compressed dump)
- NetBox configuration files
- Media files (user uploads)
- Full installation directory (tarball)

### `BACKUP_DIR`

**What it is:** Directory where backups are stored

**Default:** `/var/backup/netbox-offline-installer`

**Example:**
```bash
BACKUP_DIR="/var/backup/netbox-offline-installer"
```

**Why this location?**
- Separate from NetBox's own backup location (avoids confusion)
- In `/var/backup` (standard Linux location for backups)
- Root-owned and protected

**Disk space:**
- Each backup: ~100-200MB (depends on database size)
- Default retention: 3 backups = ~300-600MB

**Can I use a different location?**
- Yes, any absolute path
- Consider using network storage or mounted volume
- Make sure location has enough disk space

**Backup structure:**
```
/var/backup/netbox-offline-installer/
├── backup-20260110-120000-initial/
│   ├── metadata.txt
│   ├── database/
│   │   └── database.sql.gz
│   ├── configuration/
│   │   └── configuration.py
│   ├── media/
│   │   └── [uploaded files]
│   └── netbox-installation.tar.gz
├── backup-20260110-140000-pre-update/
└── backup-20260110-160000-manual/
```

### `BACKUP_RETENTION`

**What it is:** Number of backups to keep

**Default:** `3`

**Example:**
```bash
BACKUP_RETENTION="3"
```

**What happens:**
- Installer keeps the 3 most recent backups
- When a 4th backup is created, oldest is deleted automatically
- Set to `0` for unlimited retention (not recommended - disk space)

**Why limit retention?**
- Backups consume disk space
- Old backups less useful (database diverges over time)
- Automatic cleanup prevents disk from filling

**Choosing the right number:**
- `3` - Good default (current + 2 previous versions)
- `5` - More safety, more disk space
- `10+` - Long history, requires significant disk space

**What gets deleted:**
- Oldest backup by date
- Exception: Source backup during rollback is protected

**Manual backups count toward retention limit!**

---

## VM Snapshot Settings

Virtual machine snapshot integration for pre-installation backups.

**What is a VM snapshot?**
- Point-in-time copy of entire virtual machine
- Includes disk, memory, and configuration
- Allows complete rollback if installation fails

**Why create a snapshot?**
- Safety net before major changes
- Faster recovery than traditional backups
- Captures entire system state
- Can rollback OS-level changes too

### `VM_SNAPSHOT_ENABLED`

**What it is:** Whether to attempt creating VM snapshot before installation

**Default:** `yes`

**Options:** `yes` or `no`

**Example:**
```bash
VM_SNAPSHOT_ENABLED="yes"
```

**What happens:**
- Installer detects if running in a VM
- Detects hypervisor type (VMware or XCP-ng)
- Attempts to create snapshot via API or prompts for manual creation
- If snapshot fails, warns but continues installation (doesn't abort)

**Supported hypervisors:**
- **XCP-ng:** Automated via Xen Orchestra REST API
- **VMware ESXi/vSphere:** Manual (installer prompts, you create via vSphere Client)
- **Others:** Manual (installer provides instructions)

**When would I disable this?**
- Physical server (not a VM)
- VM but don't want snapshots
- Testing/development environment
- Snapshot takes too long

### `XO_API_URL`

**What it is:** Xen Orchestra REST API base URL (XCP-ng only)

**Required for:** Automated XCP-ng snapshots

**Default:** `""` (empty - no automation)

**Example:**
```bash
XO_API_URL="https://xo.example.com"
```

**What is Xen Orchestra?**
- Web-based management interface for XCP-ng
- Provides REST API for automation
- Required for automated XCP-ng snapshot creation

**Format:** `https://hostname-or-ip` (no trailing slash)

**Leave empty if:**
- Not using XCP-ng
- Using VMware (snapshots are manual)
- Creating snapshots manually via XCP-ng Center/XO web interface
- Physical server

### `XO_API_TOKEN`

**What it is:** Authentication token for Xen Orchestra API

**Required for:** Automated XCP-ng snapshots

**Default:** `""` (empty)

**Example:**
```bash
XO_API_TOKEN="KQxQdm2vMiv7jBIK0hgkmgxKzemd8wSJ7ugFGKFkTbs"
```

**How to get a token:**
1. Log into Xen Orchestra web interface
2. Navigate to Settings → Users
3. Click your admin user
4. Go to "Authentication Tokens" tab
5. Click "Create Token"
6. Copy token (shown once - save it!)

**Security:**
- Token must be from admin user (needs VM snapshot permissions)
- Keep token secret (same security as password)
- Rotate tokens periodically
- Don't commit to version control

**Leave empty if not using automated XCP-ng snapshots**

### `XO_API_INSECURE_SSL`

**What it is:** Disable SSL certificate verification for Xen Orchestra API

**Default:** `no`

**Options:** `yes` or `no`

**Example:**
```bash
# Production (verify certificates)
XO_API_INSECURE_SSL="no"

# Testing with self-signed cert
XO_API_INSECURE_SSL="yes"
```

**When to use `yes`:**
- Xen Orchestra uses self-signed certificate
- Internal CA certificate not in system trust store
- Testing environment

**Security warning:**
- Setting to `yes` disables certificate validation
- Vulnerable to man-in-the-middle attacks
- **Only use on trusted internal networks!**
- **Better solution:** Use `XO_API_CA_BUNDLE` instead

### `XO_API_CA_BUNDLE`

**What it is:** Path to custom CA certificate bundle for validating Xen Orchestra SSL

**Default:** `""` (empty - use system CA bundle)

**Example:**
```bash
XO_API_CA_BUNDLE="/etc/pki/ca-trust/source/anchors/internal-ca.crt"
```

**When to use:**
- Xen Orchestra uses certificate from internal CA
- Internal CA not in system trust store
- Want proper SSL validation (better than `XO_API_INSECURE_SSL`)

**How to use:**
1. Get your internal CA certificate file
2. Copy to target system (e.g., `/etc/pki/ca-trust/source/anchors/`)
3. Set `XO_API_CA_BUNDLE` to the file path

**More secure than `XO_API_INSECURE_SSL`** (validates certificate against your CA)

---

## Logging Settings

Installer log configuration.

### `LOG_FILE`

**What it is:** Path to installer log file

**Default:** `/var/log/netbox-offline-installer.log`

**Example:**
```bash
LOG_FILE="/var/log/netbox-offline-installer.log"
```

**Log file contains:**
- All installer operations (timestamped)
- Command output
- Error messages
- Debugging information

**Format:** Syslog-compliant (for audit/compliance requirements)

**Permissions:** 640 (readable by root and log group only)

**Can I change the location?** Yes, but `/var/log` is standard Linux location for logs

### `LOG_LEVEL`

**What it is:** Logging verbosity level

**Default:** `INFO`

**Options:**
- `DEBUG` - Very detailed (shows everything)
- `INFO` - Normal operations
- `WARN` - Warnings only
- `ERROR` - Errors only

**Example:**
```bash
# Normal use
LOG_LEVEL="INFO"

# Troubleshooting
LOG_LEVEL="DEBUG"
```

**Log level comparison:**

| Level | What you see | When to use |
|-------|--------------|-------------|
| `DEBUG` | Everything (commands, output, variables) | Troubleshooting, development |
| `INFO` | Normal operations, progress messages | Production, normal use |
| `WARN` | Warnings (non-fatal issues) | Production, focus on issues |
| `ERROR` | Errors only (fatal issues) | Production, minimal logging |

**DEBUG example output:**
```
[DEBUG] Executing: dnf install -y postgresql15-server
[DEBUG] Exit code: 0
[DEBUG] DB_PASSWORD length: 32 characters
[INFO] PostgreSQL 15 installed successfully
```

**INFO example output:**
```
[INFO] PostgreSQL 15 installed successfully
[INFO] Creating database: netbox
```

**Can be overridden at runtime:**
```bash
LOG_LEVEL="DEBUG" sudo ./netbox-installer.sh install -p .
```

---

## STIG Assessment Settings

DISA STIG compliance scanning with Evaluate-STIG (optional).

**What is Evaluate-STIG?**
- Official DISA tool for STIG compliance scanning
- Checks system against security requirements
- Generates compliance reports
- **NOT included with installer** (licensing restrictions)

**Why not included?** Evaluate-STIG has license restrictions preventing redistribution.

### `EVALUATE_STIG_PATH`

**What it is:** Path to Evaluate-STIG script

**Default:** `""` (empty - not available)

**Example:**
```bash
EVALUATE_STIG_PATH="/opt/Evaluate-STIG/evaluate-stig.sh"
```

**Where to get Evaluate-STIG:**
- Download from: https://public.cyber.mil/stigs/
- Navigate to: Automation → SCAP Tools → Evaluate-STIG
- Extract to a location (e.g., `/opt/Evaluate-STIG/`)
- Set `EVALUATE_STIG_PATH` to the `evaluate-stig.sh` script

**What happens if provided:**
- Installer runs baseline scan before installation
- Installer runs compliance scan after installation
- Generates before/after comparison report
- Stores reports in `STIG_REPORT_DIR`

**Leave empty if:**
- Don't have Evaluate-STIG
- Don't need STIG compliance reporting
- Testing/development environment

### `ENABLE_STIG_SCAN`

**What it is:** Whether to run STIG compliance scans

**Default:** `auto`

**Options:**
- `auto` - Run if Evaluate-STIG path is valid (recommended)
- `yes` - Require scan (fails if Evaluate-STIG not found)
- `no` - Skip STIG scanning

**Example:**
```bash
ENABLE_STIG_SCAN="auto"
```

**When would I use `yes`?**
- Production STIG-hardened system
- Compliance documentation required
- Must have STIG reports

**When would I use `no`?**
- Don't have Evaluate-STIG
- Testing/development
- Non-STIG environment

### `STIG_REPORT_DIR`

**What it is:** Directory for storing STIG assessment reports

**Default:** `/var/backup/netbox-offline-installer/stig-reports`

**Example:**
```bash
STIG_REPORT_DIR="/var/backup/netbox-offline-installer/stig-reports"
```

**Reports generated:**
- `baseline-YYYYMMDD-HHMMSS.html` - Scan before installation
- `compliance-YYYYMMDD-HHMMSS.html` - Scan after installation
- `comparison-YYYYMMDD-HHMMSS.html` - Before/after comparison

**What's in the reports:**
- CAT I findings (high severity)
- CAT II findings (medium severity)
- CAT III findings (low severity)
- Recommendations for remediation

---

## Environment Variables

Variables that control build behavior (set at runtime, not in config file).

### `NETBOX_VERSION`

**What it is:** Override NetBox version during build

**Default:** Latest version from netbox-installer defaults

**How to use:**
```bash
# Build specific NetBox version
NETBOX_VERSION="4.4.8" sudo ./netbox-installer.sh build

# Build latest (default)
sudo ./netbox-installer.sh build
```

**When would I use this?**
- Need specific version for compatibility
- Testing older version
- Building multiple versions

**Supported versions:** 4.4.x series (4.4.0 through 4.4.9)

### `LOG_LEVEL`

**What it is:** Override log level at runtime

**Default:** From config file or `INFO`

**How to use:**
```bash
# Debug logging for troubleshooting
LOG_LEVEL="DEBUG" sudo ./netbox-installer.sh install -p .

# Build with debug logging
LOG_LEVEL="DEBUG" sudo ./netbox-installer.sh build
```

**Overrides `LOG_LEVEL` from configuration file**

### `BUILD_WORKSPACE`

**What it is:** Override build workspace directory

**Default:** `/var/tmp/netbox-build-XXXXXX` (auto-generated)

**How to use:**
```bash
# Use different workspace (if /tmp or /var/tmp issues)
BUILD_WORKSPACE="/opt/build" sudo ./netbox-installer.sh build
```

**When would I use this?**
- `/tmp` or `/var/tmp` mounted with `noexec` flag
- Not enough space in `/var/tmp`
- Want to preserve build artifacts for debugging

**Workspace is automatically cleaned up after successful build**

---

## Configuration Examples

### Basic Local Installation

Simplest configuration for local installation with all defaults:

```bash
# config/install.conf
DB_MODE="local"
DB_PASSWORD="<generate>"
SECRET_KEY="<generate>"
SUPERUSER_PASSWORD="<prompt>"
SUPERUSER_EMAIL="admin@example.com"
NGINX_ENABLE_SSL="no"
```

### Production Local Installation with SSL

Production-ready with real SSL certificates:

```bash
# config/install.conf
DB_MODE="local"
DB_PASSWORD="<generate>"
SECRET_KEY="<generate>"
SUPERUSER_PASSWORD="<prompt>"
SUPERUSER_EMAIL="admin@example.com"

NGINX_ENABLE_SSL="yes"
NGINX_SSL_MODE="provided"
NGINX_SSL_CERT_PATH="/etc/pki/tls/certs/netbox.crt"
NGINX_SSL_KEY_PATH="/etc/pki/tls/private/netbox.key"
NGINX_SERVER_NAME="netbox.example.com"

ALLOWED_HOSTS="netbox.example.com netbox"

ENABLE_SELINUX="auto"
ENABLE_FAPOLICYD="auto"
```

### Remote Database Installation

Using existing PostgreSQL server:

```bash
# config/install.conf
DB_MODE="remote"
DB_HOST="postgres.example.com"
DB_PORT="5432"
DB_NAME="netbox"
DB_USER="netbox"
DB_PASSWORD="<generate>"

# Admin credentials to create database/user
DB_ADMIN_USER="postgres"
DB_ADMIN_PASSWORD="<prompt>"

SECRET_KEY="<generate>"
SUPERUSER_PASSWORD="<prompt>"
SUPERUSER_EMAIL="admin@example.com"

NGINX_SERVER_NAME="netbox.example.com"
```

### XCP-ng VM with Automated Snapshots

Automated snapshot creation on XCP-ng:

```bash
# config/install.conf
DB_MODE="local"
DB_PASSWORD="<generate>"
SECRET_KEY="<generate>"
SUPERUSER_PASSWORD="<prompt>"
SUPERUSER_EMAIL="admin@example.com"

# Automated VM snapshots via Xen Orchestra
VM_SNAPSHOT_ENABLED="yes"
XO_API_URL="https://xo.internal.net"
XO_API_TOKEN="KQxQdm2vMiv7jBIK0hgkmgxKzemd8wSJ7ugFGKFkTbs"
XO_API_INSECURE_SSL="no"
XO_API_CA_BUNDLE="/etc/pki/ca-trust/source/anchors/internal-ca.crt"
```

### STIG-Hardened Environment

Maximum security with STIG compliance:

```bash
# config/install.conf
DB_MODE="local"
DB_PASSWORD="<generate>"
SECRET_KEY="<generate>"
SUPERUSER_PASSWORD="<prompt>"
SUPERUSER_EMAIL="admin@example.com"

NGINX_ENABLE_SSL="yes"
NGINX_SSL_MODE="provided"
NGINX_SSL_CERT_PATH="/etc/pki/tls/certs/netbox.crt"
NGINX_SSL_KEY_PATH="/etc/pki/tls/private/netbox.key"

ENABLE_SELINUX="yes"
ENABLE_FAPOLICYD="yes"

# STIG Assessment
EVALUATE_STIG_PATH="/opt/Evaluate-STIG/evaluate-stig.sh"
ENABLE_STIG_SCAN="yes"
STIG_REPORT_DIR="/var/backup/netbox-offline-installer/stig-reports"

# Backups
BACKUP_RETENTION="5"
```

---

## Next Steps

After understanding configuration options:

1. **Create your configuration file:**
   ```bash
   cp config/install.conf.example config/install.conf
   vim config/install.conf
   ```

2. **Review related guides:**
   - [Installation Guide](Installation-Guide) - Using your configuration
   - [Security Hardening](Security-Hardening) - SELinux and FAPolicyD details
   - [Database Modes](Database-Modes) - Local vs remote database setup

3. **Plan your installation:**
   - Decide on database mode (local or remote)
   - Plan SSL certificate strategy
   - Consider backup retention needs
   - Determine security requirements (SELinux, FAPolicyD, STIG)

---

**Questions about configuration?** Check the [FAQ](FAQ) or ask in [GitHub Discussions](../../discussions).

