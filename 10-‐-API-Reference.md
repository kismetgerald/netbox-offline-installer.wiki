# API Reference

This page documents the command-line interface (CLI) for the NetBox Offline Installer. Use these commands for scripting, automation, and advanced workflows.

**Quick Navigation:**
- [Command Syntax](#command-syntax)
- [Commands](#commands)
- [Options](#options)
- [Environment Variables](#environment-variables)
- [Exit Codes](#exit-codes)
- [Scripting Examples](#scripting-examples)

---

## Table of Contents

- [Command Syntax](#command-syntax)
- [Commands](#commands)
  - [build](#build)
  - [install](#install)
  - [update](#update)
  - [backup](#backup)
  - [list-backups](#list-backups)
  - [rollback](#rollback)
  - [uninstall](#uninstall)
  - [interactive](#interactive)
  - [version](#version)
- [Options](#options)
- [Environment Variables](#environment-variables)
- [Exit Codes](#exit-codes)
- [Scripting Examples](#scripting-examples)

---

## Command Syntax

```bash
./netbox-installer.sh [COMMAND] [OPTIONS]
```

**Format:**
- `COMMAND` - Required operation to perform (build, install, update, etc.)
- `OPTIONS` - Optional flags to modify behavior

**Basic usage:**

```bash
# Interactive mode (shows menu)
./netbox-installer.sh

# Direct command execution
./netbox-installer.sh install

# With options
./netbox-installer.sh install -p /tmp/netbox-offline-rhel9-v4.4.9

# With multiple options
./netbox-installer.sh rollback -b backup-20260110-040544-pre-update
```

---

## Commands

### build

**Purpose:** Build offline installation package from online sources.

**Syntax:**
```bash
./netbox-installer.sh build
```

**Description:**

Creates a complete offline installation package containing:
- NetBox application source code
- Python dependencies (wheels)
- System packages (RPMs)
- Configuration templates
- Documentation

**Requirements:**
- Must run on RHEL 8/9/10 build system
- Internet connectivity (downloads from PyPI, GitHub, RHEL repos)
- Root privileges (`sudo`)
- ~2GB free disk space
- RHEL subscription or DVD/ISO mounted

**Environment Variables:**

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `NETBOX_VERSION` | NetBox version to build | `4.4.9` | `4.4.10` |
| `LOG_LEVEL` | Logging verbosity | `INFO` | `DEBUG` |
| `BUILD_WORKSPACE` | Temporary build directory | `/tmp/netbox-build` | `/var/tmp/netbox-build` |

**Examples:**

```bash
# Build with default version (4.4.9)
sudo ./netbox-installer.sh build

# Build specific NetBox version
sudo NETBOX_VERSION="4.4.10" ./netbox-installer.sh build

# Build with debug logging
sudo LOG_LEVEL="DEBUG" ./netbox-installer.sh build

# Build with custom workspace
sudo BUILD_WORKSPACE="/var/tmp/netbox-build" ./netbox-installer.sh build
```

**Output:**

Package created at: `./dist/netbox-offline-rhel{8|9|10}-v{VERSION}.tar.gz`

**Expected duration:** 2-5 minutes (depending on RHEL version and internet speed)

**Exit codes:**
- `0` - Build successful
- `1` - General error (see logs)
- `3` - Pre-flight check failed (not root, no internet, etc.)

---

### install

**Purpose:** Install NetBox from offline package.

**Syntax:**
```bash
./netbox-installer.sh install [OPTIONS]
```

**Description:**

Performs complete NetBox installation including:
- System package installation
- Python virtual environment creation
- PostgreSQL database setup
- NetBox configuration
- Security hardening (SELinux, FAPolicyD)
- Service configuration (systemd)
- Nginx reverse proxy setup

**Requirements:**
- RHEL 8/9/10 target system
- Root privileges (`sudo`)
- Offline package matching target OS version
- ~2GB free disk space

**Options:**

| Option | Short | Description | Required | Example |
|--------|-------|-------------|----------|---------|
| `--package-dir` | `-p` | Path to offline package directory | No* | `-p /tmp/netbox-offline-rhel9-v4.4.9` |
| `--config` | `-c` | Configuration file (silent mode) | No | `-c install.conf` |

\* If not specified, installer searches current directory for extracted package.

**Examples:**

```bash
# Interactive installation (prompts for configuration)
cd /tmp/netbox-offline-rhel9-v4.4.9
sudo ./netbox-installer.sh install

# Silent installation with config file
sudo ./netbox-installer.sh install -c /root/install.conf -p /tmp/netbox-offline-rhel9-v4.4.9

# Installation from current directory
tar -xzf netbox-offline-rhel9-v4.4.9.tar.gz
cd netbox-offline-rhel9-v4.4.9
sudo ./netbox-installer.sh install
```

**Interactive prompts:**

During interactive installation, you'll be asked for:

1. **Database mode** (local or remote)
2. **Database credentials** (if remote)
3. **NetBox superuser username**
4. **NetBox superuser email**
5. **NetBox superuser password**
6. **VM snapshot creation** (if supported platform)

**Expected duration:** 15-25 minutes

**Exit codes:**
- `0` - Installation successful
- `1` - General error
- `3` - Pre-flight check failed
- `4` - Installation failure
- `5` - Service startup failure

---

### update

**Purpose:** Update NetBox to a new version.

**Syntax:**
```bash
./netbox-installer.sh update [OPTIONS]
```

**Description:**

Updates existing NetBox installation to a new version:
- Automatic pre-update backup creation
- Python dependency updates
- Database migrations
- Static file updates
- Configuration preservation
- Service restart

**Requirements:**
- NetBox already installed
- Root privileges (`sudo`)
- Newer version offline package

**Options:**

| Option | Short | Description | Required | Example |
|--------|-------|-------------|----------|---------|
| `--package-dir` | `-p` | Path to new version package | No* | `-p /tmp/netbox-offline-rhel9-v4.4.10` |

\* If not specified, searches current directory.

**Examples:**

```bash
# Update from extracted package
cd /tmp/netbox-offline-rhel9-v4.4.10
sudo ./netbox-installer.sh update

# Update with explicit package path
sudo ./netbox-installer.sh update -p /tmp/netbox-offline-rhel9-v4.4.10
```

**Automatic backups:**

Before updating, the installer automatically creates a backup named:
```
backup-YYYYMMDD-HHMMSS-pre-update
```

This backup is **protected from automatic deletion** during future operations, allowing safe rollback.

**Expected duration:** 5-15 minutes

**Exit codes:**
- `0` - Update successful
- `1` - General error
- `3` - Pre-flight check failed (NetBox not installed, wrong version, etc.)
- `4` - Update failure
- `5` - Service restart failure

---

### backup

**Purpose:** Create manual backup of NetBox installation.

**Syntax:**
```bash
./netbox-installer.sh backup [OPTIONS]
```

**Description:**

Creates a complete backup containing:
- PostgreSQL database dump (compressed)
- NetBox configuration file
- Installation directory tarball
- Media files (uploaded images, attachments)
- Backup metadata (timestamp, version, type)

**Requirements:**
- NetBox already installed
- Root privileges (`sudo`)
- Sufficient disk space (~100-200MB per backup)

**Options:**

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--manual` | `-m` | Mark as manual backup (preserved from retention) | Implicit |

**Examples:**

```bash
# Create manual backup
sudo ./netbox-installer.sh backup

# Explicitly mark as manual
sudo ./netbox-installer.sh backup -m
```

**Backup location:**
```
/var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-manual
```

**Retention policy:**

The installer maintains **up to 3 backups** automatically:
- Manual backups: **Never automatically deleted**
- Pre-update backups: **Protected during rollback operations**
- Pre-rollback backups: Subject to retention policy
- Initial backups: Subject to retention policy

**Expected duration:** 1-3 minutes

**Exit codes:**
- `0` - Backup successful
- `1` - General error
- `3` - Pre-flight check failed
- `4` - Backup failure

---

### list-backups

**Purpose:** List all available NetBox backups.

**Syntax:**
```bash
./netbox-installer.sh list-backups
```

**Description:**

Displays all backups with details:
- Backup name/ID
- Creation date and time
- Total size
- NetBox version
- Backup type (initial, pre-update, pre-rollback, manual)

**Requirements:**
- None (can run without NetBox installed)

**Examples:**

```bash
# List all backups
./netbox-installer.sh list-backups

# With sudo (to access /var/backup)
sudo ./netbox-installer.sh list-backups
```

**Example output:**

```
Available NetBox Backups:
═════════════════════════════════════════════════════════════════

1. backup-20260110-040247-manual
   Date:    2026-01-10 04:02:47 EST
   Size:    106M
   Version: v4.4.8

2. backup-20260110-040544-pre-update
   Date:    2026-01-10 04:05:44 EST
   Size:    106M
   Version: v4.4.8
   Protected: This is the source backup for rollback operations

3. backup-20260110-042732-pre-rollback
   Date:    2026-01-10 04:27:32 EST
   Size:    106M
   Version: v4.4.9

═════════════════════════════════════════════════════════════════
Total backups: 3
Total size: 318M

To restore from a backup, use:
  ./netbox-installer.sh rollback -b <backup-name>
```

**Exit codes:**
- `0` - Success
- `1` - Error listing backups

---

### rollback

**Purpose:** Restore NetBox from a previous backup.

**Syntax:**
```bash
./netbox-installer.sh rollback [OPTIONS]
```

**Description:**

Restores NetBox to a previous state:
- Automatic pre-rollback safety backup
- Database restoration
- Configuration restoration
- Installation directory restoration
- Service restart
- Backup retention enforcement

**Requirements:**
- NetBox already installed
- Root privileges (`sudo`)
- Valid backup to restore from

**Options:**

| Option | Short | Description | Required | Example |
|--------|-------|-------------|----------|---------|
| `--backup` | `-b` | Backup name to restore | Yes | `-b backup-20260110-040544-pre-update` |

**Examples:**

```bash
# Rollback to specific backup
sudo ./netbox-installer.sh rollback -b backup-20260110-040544-pre-update

# List available backups first, then rollback
sudo ./netbox-installer.sh list-backups
sudo ./netbox-installer.sh rollback -b backup-20260110-040247-manual
```

**Safety features:**

1. **Pre-rollback backup:** Current state saved before rollback begins
2. **Source protection:** The backup you're restoring from is protected from deletion
3. **Retention enforcement:** Old backups cleaned up (keeping last 3)
4. **Atomic operations:** Database and files restored together

**Expected duration:** 5-15 minutes

**Exit codes:**
- `0` - Rollback successful
- `1` - General error
- `2` - Invalid arguments (backup name missing or invalid)
- `3` - Pre-flight check failed
- `4` - Rollback failure

---

### uninstall

**Purpose:** Completely remove NetBox and all related components.

**Syntax:**
```bash
./netbox-installer.sh uninstall [OPTIONS]
```

**Description:**

Removes all NetBox components:
- Services (netbox, netbox-rq, nginx)
- PostgreSQL database and user
- Installation directory (`/opt/netbox`)
- System user (`netbox`)
- Nginx configuration
- SELinux contexts
- FAPolicyD rules
- Optionally: Backups

**Requirements:**
- NetBox installed
- Root privileges (`sudo`)

**Options:**

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--keep-backups` | `-k` | Keep backups in `/var/backup` | Prompts user |

**Examples:**

```bash
# Interactive uninstall (prompts for backup deletion)
sudo ./netbox-installer.sh uninstall

# Uninstall and keep backups
sudo ./netbox-installer.sh uninstall --keep-backups

# Scripted uninstall (assumes yes to prompts)
yes | sudo ./netbox-installer.sh uninstall
```

**What gets removed:**
- ✅ NetBox installation directory (`/opt/netbox`)
- ✅ NetBox database and database user
- ✅ System user `netbox`
- ✅ Systemd service files
- ✅ Nginx configuration (`/etc/nginx/conf.d/netbox.conf`)
- ✅ SELinux file contexts
- ✅ FAPolicyD trust rules
- ✅ Backups (optional, with confirmation)

**What gets preserved:**
- ⚠️ PostgreSQL service (may be used by other apps)
- ⚠️ Redis service (may be used by other apps)
- ⚠️ Nginx service (may be used by other apps)
- ⚠️ System packages (Python, RPMs)
- ⚠️ Installer package directory

**Expected duration:** 2-5 minutes

**Exit codes:**
- `0` - Uninstall successful
- `1` - General error
- `3` - Pre-flight check failed (NetBox not installed)

---

### interactive

**Purpose:** Display interactive menu for guided operations.

**Syntax:**
```bash
./netbox-installer.sh interactive
# Or simply:
./netbox-installer.sh
```

**Description:**

Shows a menu-driven interface for all operations:
- Build offline package
- Install NetBox
- Update NetBox
- Create backup
- List backups
- Rollback to backup
- Uninstall NetBox
- Exit

**Example menu:**

```
╔══════════════════════════════════════════════════════════════════╗
║      NetBox Community Edition (v4.4.9) Offline Installer         ║
╚══════════════════════════════════════════════════════════════════╝

Please select an operation:

  1) Build offline package (online mode)
  2) Install NetBox (offline mode)
  3) Update NetBox
  4) Create backup
  5) List available backups
  6) Rollback to previous version
  7) Uninstall NetBox
  8) Exit

Enter your choice [1-8]:
```

**When to use:**

- Learning the installer
- Infrequent operations
- Exploring available commands
- Guided step-by-step process

**When not to use:**

- Automation/scripting (use direct commands)
- CI/CD pipelines
- Silent installations

---

### version

**Purpose:** Display installer version and component information.

**Syntax:**
```bash
./netbox-installer.sh version
# Or:
./netbox-installer.sh -v
./netbox-installer.sh --version
```

**Description:**

Shows detailed version information:
- Installer version
- Available modules
- Security features
- Platform support

**Example output:**

```
NetBox Offline Installer
Version: 0.0.1

Components:
  - Build Module:     Offline package creation
  - Install Module:   Air-gapped installation
  - Update Module:    Version upgrades
  - Rollback Module:  Backup and restore
  - Uninstall Module: Complete removal

Security Features:
  - SELinux support
  - FAPolicyD integration
  - Credential management
  - Audit logging

Platform Support:
  - RHEL 8.10
  - RHEL 9.6
  - RHEL 10 (pending STIG profile)
```

---

## Options

### Global Options

These options work with any command:

| Option | Short | Description | Example |
|--------|-------|-------------|---------|
| `--help` | `-h` | Show help for command | `./netbox-installer.sh install --help` |
| `--version` | `-v` | Show version information | `./netbox-installer.sh --version` |
| `--debug` | | Enable debug logging | `./netbox-installer.sh install --debug` |

### Command-Specific Options

| Command | Option | Short | Description |
|---------|--------|-------|-------------|
| `install` | `--package-dir PATH` | `-p` | Package directory |
| `install` | `--config FILE` | `-c` | Configuration file (silent mode) |
| `update` | `--package-dir PATH` | `-p` | New version package directory |
| `rollback` | `--backup NAME` | `-b` | Backup to restore from |
| `uninstall` | `--keep-backups` | `-k` | Keep backups after uninstall |

---

## Environment Variables

Override default behavior with environment variables:

### Build-Time Variables

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `NETBOX_VERSION` | NetBox version to build | `4.4.9` | `4.4.10` |
| `BUILD_WORKSPACE` | Temporary build directory | `/tmp/netbox-build` | `/var/tmp/netbox-build` |
| `DVD_MOUNT_PATH` | RHEL DVD mount point | Auto-detected | `/mnt/rhel-dvd` |

### Installation-Time Variables

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `INSTALL_PATH` | NetBox installation directory | `/opt/netbox` | `/usr/local/netbox` |
| `DB_MODE` | Database mode | `local` | `remote` |
| `DB_HOST` | PostgreSQL hostname (remote mode) | `localhost` | `db.example.com` |
| `DB_PORT` | PostgreSQL port | `5432` | `5432` |

### Logging Variables

| Variable | Description | Default | Values |
|----------|-------------|---------|--------|
| `LOG_LEVEL` | Logging verbosity | `INFO` | `DEBUG`, `INFO`, `WARN`, `ERROR` |
| `LOG_FILE` | Log file path | `/var/log/netbox-offline-installer.log` | `/tmp/install.log` |

### Usage Examples

```bash
# Build with custom NetBox version
sudo NETBOX_VERSION="4.4.10" ./netbox-installer.sh build

# Install with debug logging
sudo LOG_LEVEL="DEBUG" ./netbox-installer.sh install

# Build with custom workspace (noexec /tmp)
sudo BUILD_WORKSPACE="/var/tmp/netbox-build" ./netbox-installer.sh build

# Install to custom path
sudo INSTALL_PATH="/usr/local/netbox" ./netbox-installer.sh install
```

---

## Exit Codes

The installer uses standard Unix exit codes for automation and scripting:

| Code | Meaning | Description |
|------|---------|-------------|
| `0` | Success | Operation completed successfully |
| `1` | General error | Unspecified error occurred |
| `2` | Invalid arguments | Missing or invalid command-line arguments |
| `3` | Pre-flight check failure | System requirements not met |
| `4` | Operation failure | Installation/update/backup failed |
| `5` | Service startup failure | NetBox services failed to start |

### Example Usage in Scripts

```bash
#!/bin/bash

# Check if installation succeeded
if sudo ./netbox-installer.sh install; then
    echo "Installation successful!"
    exit 0
else
    exit_code=$?
    echo "Installation failed with exit code: $exit_code"

    case $exit_code in
        2)
            echo "Error: Invalid arguments"
            ;;
        3)
            echo "Error: Pre-flight checks failed"
            echo "Check system requirements"
            ;;
        4)
            echo "Error: Installation failed"
            echo "Check logs: /var/log/netbox-offline-installer.log"
            ;;
        5)
            echo "Error: Services failed to start"
            echo "Check service status: systemctl status netbox"
            ;;
        *)
            echo "Error: Unknown error"
            ;;
    esac

    exit $exit_code
fi
```

---

## Scripting Examples

### Example 1: Automated Deployment

```bash
#!/bin/bash
# automated-deploy.sh - Automated NetBox deployment

set -e  # Exit on any error

PACKAGE_DIR="/tmp/netbox-offline-rhel9-v4.4.9"
CONFIG_FILE="/root/netbox-install.conf"
LOG_FILE="/var/log/netbox-deploy.log"

echo "Starting automated NetBox deployment..." | tee -a "$LOG_FILE"

# Extract package
echo "Extracting package..." | tee -a "$LOG_FILE"
tar -xzf "${PACKAGE_DIR}.tar.gz" -C /tmp/

# Run installation with config file (silent mode)
echo "Running installation..." | tee -a "$LOG_FILE"
sudo LOG_FILE="$LOG_FILE" "${PACKAGE_DIR}/netbox-installer.sh" install \
    -c "$CONFIG_FILE" \
    -p "$PACKAGE_DIR"

# Check exit code
if [[ $? -eq 0 ]]; then
    echo "Deployment completed successfully!" | tee -a "$LOG_FILE"

    # Test web access
    sleep 5
    if curl -f http://localhost > /dev/null 2>&1; then
        echo "Web interface is accessible" | tee -a "$LOG_FILE"
    else
        echo "WARNING: Web interface not accessible" | tee -a "$LOG_FILE"
        exit 1
    fi
else
    echo "Deployment failed! Check logs." | tee -a "$LOG_FILE"
    exit 1
fi
```

### Example 2: Scheduled Backup Script

```bash
#!/bin/bash
# scheduled-backup.sh - Daily NetBox backup script

# Configuration
BACKUP_DIR="/var/backup/netbox-offline-installer"
RETENTION_DAYS=7
LOG_FILE="/var/log/netbox-backup.log"

echo "[$(date)] Starting scheduled backup..." >> "$LOG_FILE"

# Create backup
if sudo /opt/netbox-installer/netbox-installer.sh backup; then
    echo "[$(date)] Backup created successfully" >> "$LOG_FILE"
else
    echo "[$(date)] ERROR: Backup failed!" >> "$LOG_FILE"
    exit 1
fi

# Clean up old backups (older than 7 days)
echo "[$(date)] Cleaning up backups older than ${RETENTION_DAYS} days..." >> "$LOG_FILE"
find "$BACKUP_DIR" -name "backup-*" -type d -mtime +${RETENTION_DAYS} -exec rm -rf {} \; 2>> "$LOG_FILE"

echo "[$(date)] Backup process completed" >> "$LOG_FILE"
```

**Cron entry:**
```cron
# Daily backup at 2 AM
0 2 * * * /root/scripts/scheduled-backup.sh
```

### Example 3: Update Automation

```bash
#!/bin/bash
# update-netbox.sh - Automated NetBox update script

set -e

NEW_PACKAGE="/tmp/netbox-offline-rhel9-v4.4.10.tar.gz"
EXTRACT_DIR="/tmp/netbox-offline-rhel9-v4.4.10"
LOG_FILE="/var/log/netbox-update.log"

echo "[$(date)] Starting NetBox update process..." | tee -a "$LOG_FILE"

# Create pre-update backup manually (in addition to automatic one)
echo "[$(date)] Creating manual backup before update..." | tee -a "$LOG_FILE"
sudo /opt/netbox-installer/netbox-installer.sh backup

# Extract new package
echo "[$(date)] Extracting new package..." | tee -a "$LOG_FILE"
tar -xzf "$NEW_PACKAGE" -C /tmp/

# Run update
echo "[$(date)] Running update..." | tee -a "$LOG_FILE"
if sudo "${EXTRACT_DIR}/netbox-installer.sh" update -p "$EXTRACT_DIR"; then
    echo "[$(date)] Update completed successfully!" | tee -a "$LOG_FILE"

    # Verify services
    sleep 10
    if systemctl is-active --quiet netbox netbox-rq nginx; then
        echo "[$(date)] All services are running" | tee -a "$LOG_FILE"

        # Test HTTP connectivity
        if curl -f http://localhost > /dev/null 2>&1; then
            echo "[$(date)] Web interface is accessible" | tee -a "$LOG_FILE"
        else
            echo "[$(date)] ERROR: Web interface not accessible!" | tee -a "$LOG_FILE"
            echo "[$(date)] Rolling back to previous version..." | tee -a "$LOG_FILE"

            # Automatic rollback on failure
            BACKUP_NAME=$(sudo /opt/netbox-installer/netbox-installer.sh list-backups | grep "pre-update" | head -1 | awk '{print $2}')
            sudo /opt/netbox-installer/netbox-installer.sh rollback -b "$BACKUP_NAME"
            exit 1
        fi
    else
        echo "[$(date)] ERROR: Services failed to start!" | tee -a "$LOG_FILE"
        exit 1
    fi
else
    echo "[$(date)] ERROR: Update failed!" | tee -a "$LOG_FILE"
    exit 1
fi
```

### Example 4: CI/CD Pipeline Integration

```yaml
# .gitlab-ci.yml - GitLab CI/CD pipeline example

stages:
  - build
  - deploy
  - verify

variables:
  NETBOX_VERSION: "4.4.9"
  PACKAGE_NAME: "netbox-offline-rhel9-v${NETBOX_VERSION}.tar.gz"

build_package:
  stage: build
  tags:
    - rhel9-builder
  script:
    - sudo NETBOX_VERSION="${NETBOX_VERSION}" ./netbox-installer.sh build
    - mv dist/${PACKAGE_NAME} .
  artifacts:
    paths:
      - ${PACKAGE_NAME}
    expire_in: 1 week

deploy_staging:
  stage: deploy
  tags:
    - staging-server
  dependencies:
    - build_package
  script:
    - tar -xzf ${PACKAGE_NAME}
    - cd netbox-offline-rhel9-v${NETBOX_VERSION}
    - sudo ./netbox-installer.sh install -c ${CI_PROJECT_DIR}/configs/staging.conf -p .
  only:
    - develop

deploy_production:
  stage: deploy
  tags:
    - production-server
  dependencies:
    - build_package
  script:
    - tar -xzf ${PACKAGE_NAME}
    - cd netbox-offline-rhel9-v${NETBOX_VERSION}
    - sudo ./netbox-installer.sh install -c ${CI_PROJECT_DIR}/configs/production.conf -p .
  only:
    - master
  when: manual

verify_installation:
  stage: verify
  script:
    - curl -f http://localhost || exit 1
    - systemctl is-active netbox || exit 1
    - systemctl is-active nginx || exit 1
```

### Example 5: Health Check Script

```bash
#!/bin/bash
# health-check.sh - NetBox health monitoring

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

echo "NetBox Health Check"
echo "==================="
echo ""

# Check services
echo "Service Status:"
for service in netbox netbox-rq nginx postgresql-15 redis; do
    if systemctl is-active --quiet $service; then
        echo -e "  ${GREEN}✓${NC} $service is running"
    else
        echo -e "  ${RED}✗${NC} $service is NOT running"
    fi
done
echo ""

# Check web access
echo "Web Interface:"
if curl -f http://localhost > /dev/null 2>&1; then
    echo -e "  ${GREEN}✓${NC} HTTP accessible"
else
    echo -e "  ${RED}✗${NC} HTTP not accessible"
fi
echo ""

# Check database
echo "Database:"
if sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox -c "SELECT 1;" > /dev/null 2>&1; then
    echo -e "  ${GREEN}✓${NC} Database connection OK"
else
    echo -e "  ${RED}✗${NC} Database connection FAILED"
fi
echo ""

# Check disk space
echo "Disk Space:"
USAGE=$(df -h /opt/netbox | tail -1 | awk '{print $5}' | sed 's/%//')
if [[ $USAGE -lt 80 ]]; then
    echo -e "  ${GREEN}✓${NC} Disk usage: ${USAGE}%"
elif [[ $USAGE -lt 90 ]]; then
    echo -e "  ${YELLOW}⚠${NC} Disk usage: ${USAGE}% (warning)"
else
    echo -e "  ${RED}✗${NC} Disk usage: ${USAGE}% (critical)"
fi
echo ""

# Check recent backups
echo "Recent Backups:"
LATEST_BACKUP=$(sudo find /var/backup/netbox-offline-installer/ -name "backup-*" -type d -printf '%T@ %p\n' 2>/dev/null | sort -n | tail -1 | awk '{print $2}')
if [[ -n "$LATEST_BACKUP" ]]; then
    BACKUP_AGE=$(( ($(date +%s) - $(stat -c %Y "$LATEST_BACKUP")) / 86400 ))
    if [[ $BACKUP_AGE -lt 2 ]]; then
        echo -e "  ${GREEN}✓${NC} Latest backup: $(basename $LATEST_BACKUP) (${BACKUP_AGE} days old)"
    else
        echo -e "  ${YELLOW}⚠${NC} Latest backup: $(basename $LATEST_BACKUP) (${BACKUP_AGE} days old)"
    fi
else
    echo -e "  ${RED}✗${NC} No backups found"
fi
```

---

## Related Documentation

- **[Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide)** - Step-by-step installation procedures
- **[Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference)** - All configuration options
- **[Update and Rollback](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-Update-and-Rollback)** - Version management
- **[Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Backup-and-Restore)** - Data protection
- **[Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/09-%E2%80%90-Troubleshooting)** - Common issues and solutions

---

**Need help?** Open an issue on [GitHub](https://github.com/kismetgerald/netbox-offline-installer/issues).
