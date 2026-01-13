# Installation Guide

Complete instructions for building and installing NetBox on air-gapped RHEL 8/9 systems.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Building the Offline Package](#building-the-offline-package)
- [Installation Modes](#installation-modes)
- [Installation Steps](#installation-steps)
- [First-Time Setup](#first-time-setup)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, make sure you understand what you need and where.

### Build System Requirements (Online)

Your build system is the computer **with internet access** where you'll download NetBox and all its dependencies.

**Hardware Requirements:**
- **CPU**: 2+ cores (more is better, but 2 is fine)
- **RAM**: 2GB minimum, 4GB recommended
- **Disk Space**: 5GB+ free space (temporary files get cleaned up after build)
- **Root Access**: You need `sudo` privileges or direct root access

**Software Requirements:**
- **Operating System**: RHEL 8.10 or RHEL 9.x
  - ⚠️ **Critical:** If your target system is RHEL 8, build on RHEL 8. If your target is RHEL 9, build on RHEL 9. They are not interchangeable.
- **Internet Connectivity**: Required to download packages from GitHub, PyPI, and RHEL repositories
- **Root Privileges**: Required to install tools and access repositories

**Why do I need a build system?** Because your production/target system is air-gapped (no internet). You need to download everything on a different system that does have internet, then transfer the package.

### Target System Requirements (Offline)

Your target system is the air-gapped server where NetBox will actually run and serve your team.

**Hardware Requirements:**
- **CPU**: 2+ cores (4+ recommended for production with many users)
- **RAM**: 4GB minimum, 8GB+ recommended for production
- **Disk Space**: 5GB+ minimum, 10GB+ recommended
  - NetBox installation: ~2GB
  - Database will grow over time as you add data
  - Backups need space (each backup ~100-200MB)
- **Network**: Internal network connectivity (but no internet)

**Software Requirements:**
- **Operating System**: RHEL 8.10 or RHEL 9.x (must match build system)
- **No Internet Required**: System can be completely air-gapped
- **Root Privileges**: Required for installation

**What if my target system is more powerful than these minimums?** Great! These are minimums. More RAM and disk space will make NetBox perform better, especially as your network documentation grows.

### RHEL Version Compatibility Matrix

This table shows which combinations work:

| Build System | Target System | Package Name | Status |
|--------------|---------------|--------------|--------|
| RHEL 8.10 | RHEL 8.10 | `netbox-offline-rhel8-v4.4.9.tar.gz` | ✅ Works |
| RHEL 9.x | RHEL 9.x | `netbox-offline-rhel9-v4.4.9.tar.gz` | ✅ Works (Recommended) |
| RHEL 9.x | RHEL 8.10 | N/A | ❌ Won't Work |
| RHEL 8.10 | RHEL 9.x | N/A | ❌ Won't Work |

**Key Point:** Build and target must match! If they don't match, the installer will detect this and stop before breaking anything.

### Disk Space Calculations

Let's break down where the disk space goes:

**Build System:**
- Temporary build workspace: ~2GB (automatically cleaned up)
- Final package file: ~191MB (RHEL 9) or ~203MB (RHEL 8)
- **Total required:** 5GB (allows for safety margin)

**Target System:**
- Package file: ~191MB or ~203MB
- Extracted files: ~500MB
- NetBox installation: ~2GB
- PostgreSQL database: Starts at ~100MB, grows with your data
- Backups: Each backup ~100-200MB (default: keeps 3 backups)
- **Total required:** 5GB minimum, **10GB+ recommended**

**What happens if I run out of space?** The installer checks disk space before starting and will warn you if there's not enough.

### Network Requirements

**Build System:**
- Internet connectivity to:
  - `github.com` - Downloads NetBox source code
  - `pypi.org` - Downloads Python packages
  - RHEL repositories - Downloads RPM packages

**Target System:**
- **No internet required** (that's the whole point!)
- Internal network connectivity for users to access NetBox web interface
- If you have a firewall enabled, you'll need to allow:
  - TCP port 80 (HTTP)
  - TCP port 443 (HTTPS, if you enable SSL)

---

## Building the Offline Package

The build process downloads everything NetBox needs and packages it into a single file you can transfer to your offline system.

### Step 1: Get the Installer

First, get a copy of the installer on your build system.

**Option A: Clone from GitHub** (if your build system has git access)
```bash
git clone https://github.com/kismetgerald/netbox-offline-installer.git
cd netbox-offline-installer
```

**Option B: Download and extract a release**
```bash
# Download the tarball (substitute your actual URL)
wget https://github.com/kismetgerald/netbox-offline-installer/archive/v0.0.1.tar.gz

# Extract it
tar -xzf v0.0.1.tar.gz
cd netbox-offline-installer-0.0.1
```

### Step 2: Set NetBox Version (Optional)

By default, the build uses NetBox v4.4.9. If you need a different version:

```bash
# Set version via environment variable
export NETBOX_VERSION="4.4.8"

# Or specify it inline with the build command
NETBOX_VERSION="4.4.8" sudo ./netbox-installer.sh build
```

**Supported NetBox Versions:** Currently supports the 4.4.x series (4.4.0 through 4.4.9)

**When would I want a different version?**
- You need to match an existing NetBox installation
- You need a specific version for compatibility testing
- A newer version came out after this installer was released

### Step 3: Run the Build Command

Now build the offline package. This will download everything and create the package file.

```bash
# Standard build (uses default NetBox 4.4.9)
sudo ./netbox-installer.sh build

# With custom NetBox version
NETBOX_VERSION="4.4.8" sudo ./netbox-installer.sh build

# With debug logging (shows more details if something goes wrong)
LOG_LEVEL="DEBUG" sudo ./netbox-installer.sh build
```

**Why do I need sudo?** The build process installs some tools (like `yum-utils`) and accesses system repositories, which require root privileges.

### Step 4: Watch the Build Process

The build displays real-time progress. Here's what you'll see:

```
[INFO] NetBox Offline Installer v0.0.1
[INFO] Detected RHEL version: 9
[INFO] Target Python version: 3.11 (enforced for consistency)
[INFO] Target PostgreSQL version: 15
[INFO] Creating build workspace: /var/tmp/netbox-build-XXXXXX
[INFO] Downloading NetBox v4.4.9 source...
[INFO] Collecting Python dependencies (105 packages)...
[INFO] Downloading RPM packages (103 packages)...
[INFO] Generating package manifest...
[INFO] Creating archive: netbox-offline-rhel9-v4.4.9.tar.gz
[SUCCESS] Build completed: ./dist/netbox-offline-rhel9-v4.4.9.tar.gz
[INFO] Package size: 191M
[INFO] SHA256: 99ca8cf691cd94ac996a722830e2b9e1002ac9e5530f87c5327d61e2369b5e9e
```

**What's happening?**
1. **Detected RHEL version** - Figures out if you're on RHEL 8 or 9
2. **Target Python/PostgreSQL** - Determines which versions to include
3. **Build workspace** - Creates temporary directory for downloads
4. **Downloading NetBox** - Gets NetBox source code from GitHub
5. **Collecting Python dependencies** - Downloads 105 Python packages NetBox needs
6. **Downloading RPM packages** - Downloads system packages (PostgreSQL, Nginx, etc.)
7. **Generating manifest** - Creates a file listing everything in the package
8. **Creating archive** - Packages everything into a compressed file
9. **SHA256** - This is a checksum to verify the file wasn't corrupted

**Build Time:** Typically 2-5 minutes depending on:
- Your internet connection speed
- RHEL version (RHEL 8 has slightly more packages)
- System load

### Step 5: Verify the Package

Check that the package was created successfully:

```bash
# Check the package file exists and see its size
ls -lh ./dist/netbox-offline-rhel9-v4.4.9.tar.gz

# Example output:
# -rw-r--r-- 1 root root 191M Jan 11 15:30 ./dist/netbox-offline-rhel9-v4.4.9.tar.gz
```

**Optional:** Verify the checksum to ensure the file wasn't corrupted:

```bash
# Calculate checksum of your package
sha256sum ./dist/netbox-offline-rhel9-v4.4.9.tar.gz

# Compare this to the SHA256 shown in the build output
# They should match exactly
```

**What if the checksums don't match?** The file might be corrupted. Run the build again.

### What's Inside the Package?

The package contains everything NetBox needs to run offline:

```
dist/netbox-offline-rhel9-v4.4.9.tar.gz (191MB)
    ├── netbox-installer.sh               # Installation script
    ├── lib/                              # Core modules (how it works)
    ├── config/                           # Configuration templates
    ├── templates/                        # File templates
    ├── utils/                            # Helper scripts
    ├── packages/
    │   ├── python/                       # 105 Python packages (.whl files)
    │   ├── rpms/                         # 103 RPM packages
    │   ├── netbox-4.4.9.tar.gz          # NetBox source code
    │   └── MANIFEST.txt                  # List of everything included
    └── README.md                         # Basic instructions
```

**What are .whl files?** Python packages in "wheel" format - pre-compiled Python libraries NetBox needs.

**What are RPM files?** Red Hat Package Manager files - system software like PostgreSQL, Python, Nginx, etc.

### Transfer the Package to Your Air-Gapped System

Now you need to get this package file onto your target system. Choose the method approved for your organization:

**Option 1: USB Drive**
```bash
# On build system: Copy to USB drive
cp ./dist/netbox-offline-rhel9-v4.4.9.tar.gz /media/usb/

# On target system: Copy from USB
cp /media/usb/netbox-offline-rhel9-v4.4.9.tar.gz /root/
```

**Option 2: Internal Network (SCP/SFTP)**
```bash
# If your build system can reach the target system via internal network
scp ./dist/netbox-offline-rhel9-v4.4.9.tar.gz user@target-system:/root/
```

**Option 3: Network Share**
```bash
# Mount an internal file server
mount -t nfs build-server:/exports/packages /mnt

# Copy the package
cp ./dist/netbox-offline-rhel9-v4.4.9.tar.gz /mnt/

# On target system, mount and copy
mount -t nfs build-server:/exports/packages /mnt
cp /mnt/netbox-offline-rhel9-v4.4.9.tar.gz /root/
```

**Security Note:** Follow your organization's procedures for transferring files to air-gapped networks. The package may need to be scanned or go through an approval process.

### Build Troubleshooting

**Problem: "yumdownloader: command not found"**

This means the `yum-utils` package isn't installed.

```bash
# Fix: Install yum-utils
sudo dnf install -y yum-utils

# Then try the build again
sudo ./netbox-installer.sh build
```

**Problem: "/tmp mounted noexec"**

Some secure systems mount `/tmp` with the `noexec` flag (prevents running programs from /tmp). The build needs to run scripts in the workspace.

```bash
# Fix: Use a different workspace location
BUILD_WORKSPACE="/var/tmp" sudo ./netbox-installer.sh build
```

**Problem: "Failed to download Python packages"**

The build system can't reach PyPI (Python Package Index) to download packages.

```bash
# Check internet connectivity
ping pypi.org

# Check if PyPI is accessible
curl https://pypi.org

# If behind a proxy, you may need to set proxy environment variables
export HTTP_PROXY="http://proxy.example.com:8080"
export HTTPS_PROXY="http://proxy.example.com:8080"
sudo -E ./netbox-installer.sh build
```

**Problem: "DVD repository detection failed"**

If you're trying to build using packages from a RHEL DVD (instead of online repos):

```bash
# Mount the RHEL DVD
mount -o loop /path/to/rhel-dvd.iso /mnt/rhel-dvd

# Then run the build
sudo ./netbox-installer.sh build
```

See [Troubleshooting Guide](Troubleshooting#build-issues) for more solutions.

---

## Installation Modes

The installer supports three different modes for different situations. Here's how to choose:

### Interactive Mode (Recommended for Beginners)

**What it is:** A menu-driven interface that guides you through installation step-by-step.

**When to use:**
- This is your first time installing NetBox
- You prefer being prompted for each setting
- You want to review settings before continuing
- You're learning the system

**How to use:**
```bash
sudo ./netbox-installer.sh
# Then select "Install NetBox" from the menu
```

**What you'll see:**
- Visual menu with numbered options
- Guided prompts for each setting (like database password, server name, etc.)
- Input validation that catches mistakes immediately
- Confirmation prompt before making changes

**Pros:**
- Easy to use - just follow the prompts
- Shows you all the options available
- Harder to make mistakes

**Cons:**
- Takes a bit longer than other modes
- Requires you to answer questions during installation

### Command-Line Mode (For Experienced Users)

**What it is:** Run the install command directly with options.

**When to use:**
- You're comfortable with command-line options
- You want to specify everything in one command
- You've installed before and know what options you need

**How to use:**
```bash
# Install from a specific directory
sudo ./netbox-installer.sh install -p /path/to/package

# Install from current directory
sudo ./netbox-installer.sh install -p .

# With debug logging
LOG_LEVEL="DEBUG" sudo ./netbox-installer.sh install -p .
```

**Available Options:**
- `-p, --package-dir PATH` - Path to extracted package directory (required)
- `-c, --config FILE` - Configuration file (optional, see Silent Mode below)

**Pros:**
- Faster than interactive mode
- See all parameters in one command
- Good for documentation (you can copy/paste commands)

**Cons:**
- Need to know the options
- Will still prompt for some settings if not using a config file

### Silent Mode (For Automation)

**What it is:** Fully automated installation using a configuration file. No prompts at all.

**When to use:**
- You're installing NetBox on multiple systems with same settings
- You're using automation tools (Ansible, Terraform, etc.)
- You're doing CI/CD pipeline testing
- You want repeatable, documented installations

**How to use:**
```bash
# Step 1: Create configuration file from example
cp config/install.conf.example config/install.conf

# Step 2: Edit the configuration file
vim config/install.conf

# Step 3: Run silent installation
sudo ./netbox-installer.sh install -c config/install.conf -p .
```

**Configuration File:** Contains all settings (database password, server name, etc.). See [Configuration Reference](Configuration-Reference) for all available options.

**Pros:**
- Completely automated - no prompts
- Perfect for installing on multiple systems
- Configuration file documents your settings
- Repeatable installations

**Cons:**
- Must create configuration file first
- Any mistakes in config file will cause installation to fail
- More setup work initially

### Which Mode Should I Use?

Choose based on your situation:

| Your Situation | Recommended Mode |
|----------------|------------------|
| First time installing | Interactive |
| Learning how it works | Interactive |
| Quick one-off installation | Command-Line |
| Installing on multiple systems | Silent |
| Using Ansible/automation | Silent |
| Testing/development | Command-Line or Silent |

**You can always try a different mode!** If interactive mode feels slow after you've done it once, switch to command-line mode next time.

### Mode Comparison Table

| Feature | Interactive | Command-Line | Silent |
|---------|-------------|--------------|--------|
| **Ease of Use** | ⭐⭐⭐⭐⭐ Very Easy | ⭐⭐⭐ Moderate | ⭐⭐ Requires Setup |
| **Speed** | ⭐⭐ Slow (prompts) | ⭐⭐⭐⭐ Fast | ⭐⭐⭐⭐⭐ Very Fast |
| **Automation** | ❌ No | Limited | ✅ Yes |
| **Configuration File** | Optional | Optional | Required |
| **User Prompts** | Yes, many | Minimal | None |
| **Best For** | Learning | Manual Use | Automation |
| **Error Prevention** | ⭐⭐⭐⭐⭐ Best | ⭐⭐⭐ Good | ⭐⭐ Depends on config |

---

## Installation Steps

Now let's walk through the actual installation process step by step.

### Pre-Installation Checklist

Before you start, verify these items. Print this list or check each item:

- [ ] Package file transferred to target system
- [ ] Target system meets minimum requirements (4GB RAM, 5GB disk)
- [ ] You have root/sudo access on target system
- [ ] At least 5GB free disk space (check with `df -h`)
- [ ] You know your target system's hostname or IP address
- [ ] If using remote database, you have database server details
- [ ] If firewall enabled, you know how to configure it
- [ ] You have 20-30 minutes of uninterrupted time

**Check disk space:**
```bash
df -h /
# Look for available space on root filesystem
# Should show at least 5GB available
```

**Check if you're root:**
```bash
whoami
# Should show "root"
# Or use sudo for all commands
```

### Step 1: Extract the Package

Move the package to a working directory and extract it:

```bash
# Navigate to where you copied the package
cd /root

# Extract the package
# This creates a new directory with the package contents
tar -xzf netbox-offline-rhel9-v4.4.9.tar.gz

# Enter the extracted directory
cd netbox-offline-rhel9-v4.4.9

# Verify contents were extracted
ls -la
```

**What you should see:**
```
drwxr-xr-x  netbox-installer.sh       # Main installer script
drwxr-xr-x  lib/                      # Core modules
drwxr-xr-x  config/                   # Configuration files
drwxr-xr-x  templates/                # File templates
drwxr-xr-x  utils/                    # Helper scripts
drwxr-xr-x  packages/                 # All the offline packages
-rw-r--r--  README.md                 # Basic instructions
```

**Troubleshooting extraction:**
```bash
# If you get "gzip: invalid" error, file might be corrupted
# Check the file size matches expected size (191MB for RHEL 9)
ls -lh netbox-offline-rhel9-v4.4.9.tar.gz

# If extraction fails, try re-copying the file from build system
```

### Step 2: Configuration (Optional - For Silent Mode Only)

**Skip this step if using Interactive or Command-Line mode.** The installer will prompt you for settings.

For Silent Mode, create and edit a configuration file:

```bash
# Copy the example configuration
cp config/install.conf.example config/install.conf

# Edit it with your settings
vim config/install.conf
# or use nano if you prefer: nano config/install.conf
```

**Key settings to configure:**

```bash
# Database Mode
DB_MODE="local"                    # Use "local" for same server, "remote" for external database

# Database Credentials
DB_PASSWORD="<generate>"           # Auto-generate a strong password
# or set your own: DB_PASSWORD="YourSecurePassword123"

# Superuser (Admin) Credentials
SUPERUSER_USERNAME="admin"
SUPERUSER_PASSWORD="<prompt>"      # Will prompt during install (more secure)
# or use: SUPERUSER_PASSWORD="YourAdminPassword456" (less secure)
SUPERUSER_EMAIL="admin@example.com"

# Secret Key (for Django encryption)
SECRET_KEY="<generate>"            # Auto-generate (recommended)

# Web Server
NGINX_SERVER_NAME="netbox.example.com"  # Your server's hostname or FQDN
```

**What do the special tokens mean?**
- `<generate>` - Installer will create a strong random password automatically
- `<prompt>` - Installer will ask you to type the password during installation (password not stored in file - more secure)

**Configuration Tips:**
- Use `<generate>` for technical passwords (database, secret key)
- Use `<prompt>` for passwords you need to remember (superuser)
- Never put passwords in config files that might be shared or backed up insecurely

See [Configuration Reference](Configuration-Reference) for all available options and detailed explanations.

### Step 3: Run the Installation

Now start the installation using your chosen mode:

**Interactive Mode:**
```bash
sudo ./netbox-installer.sh
# Select "1) Install NetBox" from the menu
# Follow all prompts
```

**Command-Line Mode:**
```bash
sudo ./netbox-installer.sh install -p .
```

**Silent Mode:**
```bash
sudo ./netbox-installer.sh install -c config/install.conf -p .
```

**What's the `-p .` mean?** The `-p` flag tells the installer where to find the package files. The dot (`.`) means "current directory" - since you're already in the extracted package directory.

### Step 4: Provide Credentials

During installation, you'll be prompted for credentials. This happens at the **beginning** of installation (not in the middle), so you can provide everything upfront and then walk away.

**Superuser Credentials (NetBox Admin Account):**

```
Enter NetBox superuser username [admin]: admin
Enter NetBox superuser password: ********
Confirm password: ********
Enter NetBox superuser email: admin@example.com
```

**What you need to know:**
- **Username:** This is the account you'll use to log into NetBox web interface (default: `admin`)
- **Password:** Must be at least 8 characters (Django requirement)
  - ✅ Shows asterisks (********) as you type for security
  - ✅ Supports backspace if you make a mistake
  - ✅ Must match on confirmation
- **Email:** Used for NetBox notifications and password resets

**Password Tips:**
- Use a strong password - this is your admin account!
- Write it down somewhere secure - you'll need it to log in
- Don't worry if you mistype - you'll be asked to confirm it
- If passwords don't match, you'll be prompted to try again

**Other Credentials (Auto-Generated):**

If you used `<generate>` tokens in your config (or in Interactive mode), these are automatically created for you:
- **Database Password:** Random 32-character password for PostgreSQL
- **Secret Key:** Cryptographically random string for Django encryption

**You don't need to remember these** - they're stored securely in NetBox's configuration file.

### Step 5: Monitor Installation Progress

Installation takes about 20 minutes. Here's what happens and what you'll see:

```
[INFO] NetBox Offline Installer v0.0.1
[INFO] Starting NetBox installation...
[INFO] Detected RHEL version: 9
[INFO] Package OS version validated: RHEL 9
```

**Stage 1: Package Installation (2-3 minutes)**
```
[INFO] Installing system packages (103 RPMs)...
```
Installs PostgreSQL, Python, Nginx, Redis, and other system dependencies.

**Stage 2: Database Setup (1 minute)**
```
[INFO] Configuring PostgreSQL 15...
[INFO] Creating system user: netbox
```
Sets up PostgreSQL database and creates the netbox database user.

**Stage 3: NetBox Installation (4-5 minutes)**
```
[INFO] Extracting NetBox 4.4.9...
[INFO] Creating Python virtual environment (Python 3.11)...
[INFO] Installing Python dependencies (105 packages)...
```
Installs NetBox source code and all Python packages it needs.

**Stage 4: Configuration (30 seconds)**
```
[INFO] Generating NetBox configuration...
[INFO] Auto-detected ALLOWED_HOSTS: ['10.0.10.177', 'netbox', 'netbox.example.com', '*']
```
Creates NetBox configuration file with your settings. ALLOWED_HOSTS determines which domain names/IPs can access NetBox.

**Stage 5: Database Migrations (5-7 minutes) - LONGEST STAGE**
```
[INFO] Running database migrations (202+ migrations)...
    Applying contenttypes.0001_initial... OK
    Applying auth.0001_initial... OK
    Applying admin.0001_initial... OK
    [... many more migrations ...]
```

**What are migrations?** They set up the database structure (tables, columns, relationships) that NetBox needs to store your network data. You'll see 200+ migration steps - this is normal!

**Stage 6: Superuser Creation (10 seconds)**
```
[INFO] Creating superuser: admin
```
Creates your admin account in the database.

**Stage 7: Static Files (1 minute)**
```
[INFO] Collecting static files...
```
Copies CSS, JavaScript, and images that NetBox's web interface needs.

**Stage 8: Service Configuration (30 seconds)**
```
[INFO] Configuring services (netbox, netbox-rq)...
[INFO] Configuring Nginx reverse proxy...
```
Sets up NetBox to run as a service and configures Nginx web server.

**Stage 9: Security Hardening (6-8 minutes) - SECOND LONGEST STAGE**
```
[INFO] Applying security hardening (SELinux, FAPolicyD)...
[INFO] Setting NetBox Installation permissions...
    Processed 4,900 directories, 34,000 files
```

**What's happening?** Setting proper file permissions on all 34,000+ files in NetBox, configuring SELinux security contexts, and setting up FAPolicyD trust rules. This takes time but is important for security.

**Stage 10: Service Startup (30 seconds)**
```
[INFO] Starting NetBox services...
```
Starts NetBox and all supporting services.

**Stage 11: Initial Backup (1 minute)**
```
[INFO] Creating initial backup: backup-20260111-120000-initial
```
Creates a backup of this fresh installation in case you need to restore later.

**Total Time:** Approximately 20 minutes

**What if it seems stuck?**
- During migrations: This is the longest stage. Be patient - it's working.
- During permissions: Setting permissions on 34,000 files takes time. You'll see progress updates.
- If stuck for more than 5 minutes with no output, press Ctrl+C and check `/var/log/netbox-offline-installer.log`

### Step 6: Post-Installation Summary

When installation completes, you'll see a summary:

```
========================================
NetBox Installation Summary
========================================

Access URLs:
  http://10.0.10.177
  http://netbox
  http://netbox.example.com

Service Status:
  netbox       : active
  netbox-rq    : active
  nginx        : active
  postgresql   : active
  redis        : active

Superuser: admin

Initial Backup:
  backup-20260111-120000-initial

Log File:
  /var/log/netbox-offline-installer.log

========================================
```

**What this tells you:**
- **Access URLs:** Different ways to reach NetBox (IP address, short hostname, full domain name)
- **Service Status:** All services are running (`active` is good)
- **Superuser:** Your admin username
- **Initial Backup:** Name of the automatic backup that was created
- **Log File:** Where to look if something goes wrong

**Verify Services Manually:**

```bash
# Check all services are running
systemctl status netbox netbox-rq nginx postgresql redis

# Quick check - should all show "active (running)"
systemctl is-active netbox netbox-rq nginx postgresql redis
```

**Test HTTP Connectivity:**

```bash
# Test from the server itself
curl -I http://localhost/

# Expected response:
# HTTP/1.1 302 Found
# Location: /login/

# This means NetBox is working - it's redirecting to the login page
```

---

## First-Time Setup

After installation, perform initial NetBox configuration through the web interface.

### Step 1: Access the Web Interface

Open a web browser and navigate to one of the access URLs shown in the installation summary:

```
http://10.0.10.177               # Server's IP address
http://netbox                     # Short hostname (if DNS configured)
http://netbox.example.com         # Full domain name (if DNS configured)
```

**What if I can't access it?**
- Check firewall rules (see [Troubleshooting](#troubleshooting) section below)
- Make sure you're on the same network as the server
- Try the IP address first - it always works if the server is reachable

**What you should see:** NetBox login page

### Step 2: Log In

Use the superuser credentials you provided during installation:

- **Username:** `admin` (or whatever you chose)
- **Password:** [your superuser password]

**Forgot your password?** See [Troubleshooting Guide](Troubleshooting) for password reset instructions.

### Step 3: Initial Configuration Wizard (Optional)

NetBox may guide you through initial setup. This is optional but recommended:

**1. Site Configuration**
- **What it is:** Physical locations where your network equipment is
- **Example:** Create a site called "Headquarters" or "Data Center 1"
- **Why:** Helps you organize equipment by location

**2. Device Roles**
- **What it is:** Categories for different types of equipment
- **Example:** "Core Router", "Access Switch", "Server", "Firewall"
- **Why:** Helps you filter and organize devices

**3. Device Types**
- **What it is:** Models of network equipment
- **Example:** "Cisco Catalyst 9300", "Dell PowerEdge R740"
- **Why:** Lets you document what specific hardware you have

**4. IP Address Management**
- **What it is:** IP address ranges and subnets
- **Example:** "10.0.0.0/8" for your private network
- **Why:** Track which IPs are used and available

**Can I skip this?** Yes! You can configure these later. NetBox works fine without any data - you'll just see an empty database until you add information.

### Step 4: Create Additional Users (Recommended)

Don't share the admin password! Create individual accounts for your team:

1. Navigate to: **Admin** → **Users** → **Add**
2. Fill in user details:
   - **Username:** User's login name (e.g., "jsmith")
   - **Email:** User's email address
   - **Password:** Initial password (user should change it)
   - **Permissions:**
     - ☑️ **Staff status:** Allows access to admin interface
     - ☑️ **Superuser status:** Full control (use sparingly!)
     - Or assign specific permissions for limited access
3. Click **Create**

**Security Tip:** Create individual accounts instead of sharing admin credentials. This way you can:
- Track who made changes
- Revoke access when someone leaves
- Give people appropriate permissions (not everyone needs admin)

### Step 5: Configure Email Notifications (Optional)

If you want NetBox to send email notifications:

1. Edit NetBox configuration:
```bash
sudo vim /opt/netbox/netbox/netbox/configuration.py
```

2. Add email settings (near the end of file):
```python
EMAIL = {
    'SERVER': 'smtp.example.com',      # Your email server
    'PORT': 587,                       # Usually 587 for TLS or 25 for plain
    'USERNAME': 'netbox@example.com',  # Email account username
    'PASSWORD': 'your-smtp-password',  # Email account password
    'USE_SSL': False,                  # Set to True if using port 465
    'USE_TLS': True,                   # Set to True if using port 587
    'TIMEOUT': 10,                     # Seconds to wait for connection
    'FROM_EMAIL': 'netbox@example.com' # "From" address on emails
}
```

3. Save the file (in vim: press `Esc`, type `:wq`, press Enter)

4. Restart NetBox:
```bash
sudo systemctl restart netbox netbox-rq
```

**When would I need email?**
- Password resets for users
- Change notifications
- Automated reports
- Alerting integrations

**Can I skip this?** Yes, NetBox works fine without email. You can add it later if needed.

### Step 6: Import Existing Data (Optional)

If you're migrating from another system or spreadsheet:

**Option A: Import via Web Interface**
1. Navigate to the relevant section (Devices, IPs, etc.)
2. Click the **Import** button
3. Upload CSV file or paste CSV data
4. Map columns to NetBox fields
5. Preview and validate import
6. Confirm import

**Option B: Import via API** (for large datasets)
```bash
# Example: Import devices from JSON file
curl -X POST http://your-server/api/dcim/devices/ \
  -H "Authorization: Token your-api-token" \
  -H "Content-Type: application/json" \
  -d @devices.json
```

**Need an API token?**
1. Log into NetBox web interface
2. Click your username (top right) → **Profile**
3. Click **API Tokens** tab → **Add a token**
4. Copy the token - you'll only see it once!

**Where do I get CSV/JSON data?**
- Export from your existing system
- Convert Excel spreadsheets to CSV
- Create manually in a text editor

**CSV Format Example (devices):**
```csv
name,device_role,device_type,site,status
router1,Core Router,Cisco 9300,Headquarters,active
switch1,Access Switch,Cisco 2960,Headquarters,active
```

### Step 7: Customize Configuration (Optional)

NetBox has many configuration options. Some useful ones:

**Change time zone:**
```python
# In /opt/netbox/netbox/netbox/configuration.py
TIME_ZONE = 'America/New_York'  # Change to your timezone
```

**List of timezones:** https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

**Enable maintenance mode banner:**
```python
# Shows a banner to all users (useful during maintenance)
BANNER_TOP = 'Maintenance scheduled tonight 10pm-11pm'
BANNER_BOTTOM = 'For support, contact IT'
```

**After making changes, always restart:**
```bash
sudo systemctl restart netbox netbox-rq
```

---

## Verification

Confirm NetBox is working correctly before declaring success.

### Service Status Checks

Verify all required services are running:

```bash
# Check all services at once
sudo systemctl status netbox netbox-rq nginx postgresql redis

# Or check individually
sudo systemctl is-active netbox
# Expected output: active
```

**What each service does:**
- **netbox:** Main NetBox application (Python/Django)
- **netbox-rq:** Background task queue (handles long-running jobs)
- **nginx:** Web server (reverse proxy to NetBox)
- **postgresql:** Database (stores all your data)
- **redis:** Cache (speeds up NetBox)

**What if a service is not active?**

```bash
# Check why service failed
sudo systemctl status netbox

# Check recent log messages
sudo journalctl -u netbox -n 50

# Try restarting the service
sudo systemctl restart netbox
```

### HTTP Connectivity Tests

Test that the web server is responding:

```bash
# Test from the server itself
curl -I http://localhost/

# Expected response:
HTTP/1.1 302 Found
Location: /login/
```

**What does "302 Found" mean?** HTTP status 302 is a redirect. NetBox is redirecting you to the login page - that's correct behavior!

**Test from another computer:**
```bash
# Replace with your server's IP or hostname
curl -I http://10.0.10.177/
```

**Common issues:**
- **Connection refused:** Service not running or firewall blocking
- **No route to host:** Network problem or server unreachable
- **Timeout:** Firewall dropping packets

### Web Interface Tests

1. **Open browser** to NetBox URL
2. **Verify login page loads** (should see NetBox logo and login form)
3. **Log in** with superuser credentials
4. **Navigate to Dashboard** - should see empty widgets (no data yet)
5. **Check for errors** - should see no error messages or warnings

**What should the dashboard show?**
- Navigation menu on left side
- Dashboard in center with status widgets
- Your username in top right corner
- No red error banners or messages

### Database Connectivity Test

Verify NetBox can communicate with PostgreSQL:

```bash
# Run Django shell
sudo -u netbox /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py shell <<EOF
from django.db import connection
cursor = connection.cursor()
cursor.execute("SELECT version();")
print(cursor.fetchone()[0])
EOF
```

**Expected output:** Something like:
```
PostgreSQL 15.4 on x86_64-redhat-linux-gnu, compiled by gcc...
```

**What if it fails?**
- Check PostgreSQL service is running
- Check database credentials in configuration.py
- Check PostgreSQL logs: `sudo journalctl -u postgresql -n 50`

### Log File Review

Check for any errors in the installation log:

```bash
# Look for ERROR messages
sudo grep ERROR /var/log/netbox-offline-installer.log

# If you find errors, look at the context
sudo grep -B 5 -A 5 ERROR /var/log/netbox-offline-installer.log
```

**Check NetBox application logs:**
```bash
# Recent NetBox service logs
sudo journalctl -u netbox -n 50

# Recent Nginx logs
sudo tail -f /var/log/nginx/error.log
```

**What if you see errors?**
- Look at the error message - often it tells you what's wrong
- Check the timestamp - is it from just now or from earlier (maybe already fixed)?
- See [Troubleshooting Guide](Troubleshooting) for common errors

### SELinux Status

Verify SELinux is working correctly and not blocking NetBox:

```bash
# Check SELinux is enforcing (good for security)
getenforce
# Expected: Enforcing

# Check for recent SELinux denials
sudo ausearch -m avc -ts recent

# Look specifically for NetBox-related denials
sudo ausearch -m avc -ts recent | grep netbox
```

**What if you see denials?**
- Some denials during installation are normal (installer fixes them)
- Denials after installation need investigation
- See [Security Hardening](Security-Hardening#selinux-troubleshooting) for solutions

### FAPolicyD Status (RHEL 8/9)

Verify FAPolicyD trusts NetBox executables:

```bash
# Check FAPolicyD is running
sudo systemctl is-active fapolicyd
# Expected: active

# Verify NetBox trust rules exist
sudo fapolicyd-cli --list | grep netbox
# Should see rules for /opt/netbox paths
```

**What is FAPolicyD?** Application whitelisting - only trusted programs can run. This is a security feature on STIG-hardened RHEL systems.

---

## Troubleshooting

Common issues and how to fix them.

### Issue: Can't Access Web Interface

**Symptom:** Browser can't connect to NetBox URL

**Possible Causes and Solutions:**

**1. Firewall is blocking connections**

Check firewall status:
```bash
sudo firewall-cmd --state
# If it says "running", firewall is active
```

Add HTTP/HTTPS rules:
```bash
# Allow HTTP (port 80)
sudo firewall-cmd --permanent --add-service=http

# Allow HTTPS (port 443) if using SSL
sudo firewall-cmd --permanent --add-service=https

# Apply changes
sudo firewall-cmd --reload

# Verify rules
sudo firewall-cmd --list-services
```

**2. Nginx not running or misconfigured**

Check Nginx status:
```bash
sudo systemctl status nginx

# If not running, start it
sudo systemctl start nginx

# Check configuration for errors
sudo nginx -t
```

Check Nginx error log:
```bash
sudo tail -f /var/log/nginx/error.log
```

**3. SELinux is blocking Nginx**

Look for SELinux denials:
```bash
sudo ausearch -m avc -ts recent | grep nginx
```

Allow Nginx to connect to NetBox:
```bash
sudo setsebool -P httpd_can_network_connect on
```

Check NetBox port SELinux context:
```bash
sudo semanage port -l | grep 8001
# Should show: netbox_port_t
```

**4. Wrong URL or hostname**

Make sure you're using the correct URL:
- Try IP address first: `http://10.0.10.177`
- Short hostname works only if DNS configured: `http://netbox`
- FQDN works only if DNS configured: `http://netbox.example.com`

### Issue: Services Won't Start

**Symptom:** `systemctl start netbox` fails

**Check service status:**
```bash
sudo systemctl status netbox

# Look for error messages in the output
```

**View detailed logs:**
```bash
# Last 100 lines of NetBox logs
sudo journalctl -u netbox -n 100

# Follow logs in real-time
sudo journalctl -u netbox -f
```

**Common causes:**

**1. Configuration error**

Test NetBox configuration:
```bash
sudo /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py check
```

If errors shown, review configuration file:
```bash
sudo vim /opt/netbox/netbox/netbox/configuration.py
```

**2. Permission problems**

Fix NetBox file ownership:
```bash
sudo chown -R netbox:netbox /opt/netbox/
```

**3. Database connection failure**

Test database connection:
```bash
sudo -u netbox psql -U netbox -h 127.0.0.1 -d netbox -c "SELECT 1;"
# Should print "1" if connection works
```

### Issue: Forgot Superuser Password

**Solution:** Reset the password using Django management command

```bash
# Start Django shell
sudo -u netbox /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py shell

# In the Django shell, run:
from django.contrib.auth import get_user_model
User = get_user_model()
u = User.objects.get(username='admin')
u.set_password('NewPassword123')
u.save()
exit()
```

Or use the utility script:
```bash
sudo ./utils/check-superuser.sh --reset admin
```

### Issue: Installation Failed Mid-Process

**What to do:**

1. **Read the error message** - usually tells you what went wrong

2. **Check the log file:**
```bash
sudo tail -50 /var/log/netbox-offline-installer.log
```

3. **Clean up and try again:**
```bash
# Use cleanup utility
sudo ./utils/cleanup-test-env.sh --force

# Then reinstall
sudo ./netbox-installer.sh install -p .
```

### Issue: Package OS Version Mismatch

**Symptom:** Error message: "Package OS version mismatch"

**Cause:** Trying to install RHEL 9 package on RHEL 8 system (or vice versa)

**Solution:** Rebuild package on matching RHEL version
```bash
# On RHEL 8 build system (for RHEL 8 target)
sudo ./netbox-installer.sh build

# On RHEL 9 build system (for RHEL 9 target)
sudo ./netbox-installer.sh build
```

### Getting More Help

If you're still stuck:

1. **Enable debug logging** and try again:
```bash
LOG_LEVEL="DEBUG" sudo ./netbox-installer.sh install -p .
```

2. **Check detailed guides:**
   - [Troubleshooting Guide](Troubleshooting) - Comprehensive troubleshooting
   - [FAQ](FAQ) - Frequently asked questions
   - [Logging System](Logging-System) - Understanding log files

3. **Ask for help:**
   - [GitHub Issues](../../issues) - Report bugs
   - [GitHub Discussions](../../discussions) - Ask questions

**When asking for help, include:**
- RHEL version: `cat /etc/redhat-release`
- NetBox version: Check package filename
- Error message: Copy/paste actual error
- Log excerpt: Last 50 lines from `/var/log/netbox-offline-installer.log`

---

## Next Steps

After successful installation:

1. **Start using NetBox:**
   - Add your sites, racks, and devices
   - Document your IP address assignments
   - Track your cables and connections
   - Add your network documentation

2. **Set up regular backups:**
   - Review [Backup & Restore](Backup-and-Restore) guide
   - Test backup and restore process
   - Configure backup retention policy

3. **Plan for updates:**
   - Subscribe to NetBox release announcements
   - Read [Update & Rollback](Update-and-Rollback) procedures
   - Test updates on a non-production system first

4. **Enhance security:**
   - Review [Security Hardening](Security-Hardening) recommendations
   - Configure SSL/TLS certificates
   - Set up authentication (LDAP/SAML) if needed
   - Review user permissions

5. **Monitor the system:**
   - Set up monitoring for service health
   - Configure log rotation
   - Monitor disk space usage

**Need help with these topics?** Each has a dedicated wiki page with detailed instructions.

---

**Questions?** Check the [FAQ](FAQ) or ask in [GitHub Discussions](../../discussions).

---

