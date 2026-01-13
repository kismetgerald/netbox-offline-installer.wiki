# Uninstall Process

This guide explains how to completely remove NetBox from your system.

**Important:** Uninstallation is **permanent and irreversible** (unless you have backups). Make sure you have a recent backup before proceeding.

---

## Table of Contents

- [Overview](#overview)
- [Before You Uninstall](#before-you-uninstall)
- [Uninstall Command](#uninstall-command)
- [Uninstall Workflow](#uninstall-workflow)
- [What Gets Removed](#what-gets-removed)
- [What Gets Preserved](#what-gets-preserved)
- [Step-by-Step Uninstall Process](#step-by-step-uninstall-process)
- [Selective Removal](#selective-removal)
- [Troubleshooting Uninstall](#troubleshooting-uninstall)

---

## Overview

The uninstall process completely removes NetBox and all related components from your system, including:

- NetBox application files
- PostgreSQL database and user
- System services
- Configuration files
- Security policies (SELinux, FAPolicyD)
- Optionally: Backups

```mermaid
graph TB
    Start[Uninstall Command] --> Verify[Verify Installation]
    Verify --> Confirm[User Confirmation]
    Confirm --> Backup[Optional Final Backup]
    Backup --> Stop[Stop Services]
    Stop --> Remove[Remove Components]
    Remove --> Clean[Clean Security Rules]
    Clean --> Complete[Uninstall Complete]

    Remove --> DB[Drop Database]
    Remove --> Files[Remove Files]
    Remove --> User[Remove System User]
    Remove --> Services[Remove Service Files]
    Remove --> Nginx[Remove Nginx Config]
```

**Duration:** 2-5 minutes

**Reversibility:** Cannot be undone (use backups to restore)

---

## Before You Uninstall

### Create Final Backup

**Highly recommended** before uninstalling:

```bash
# Create a final backup
sudo ./netbox-installer.sh backup

# List backups to confirm
sudo ./netbox-installer.sh list-backups
```

This backup can be used to restore NetBox later if needed.

### Export Important Data

If you want to preserve specific data:

```bash
# Export devices to CSV (from NetBox web interface)
# Navigate to: Devices → Export

# Or use NetBox API
curl -H "Authorization: Token YOUR_API_TOKEN" \
  http://localhost/api/dcim/devices/ > devices.json
```

### Document Configuration

Save important configuration details:

```bash
# Copy configuration file
sudo cp /opt/netbox/netbox/netbox/configuration.py ~/netbox-configuration.py.backup

# Document ALLOWED_HOSTS, SECRET_KEY, custom settings
sudo grep -E "ALLOWED_HOSTS|SECRET_KEY|CUSTOM" /opt/netbox/netbox/netbox/configuration.py
```

### Check Dependencies

Ensure other applications aren't using shared services:

```bash
# Check if PostgreSQL is used by other databases
sudo -u postgres psql -c "\l"

# Check if Nginx is hosting other sites
ls -la /etc/nginx/conf.d/

# Check if Redis is used by other applications
sudo redis-cli INFO clients
```

---

## Uninstall Command

### Basic Syntax

```bash
sudo ./netbox-installer.sh uninstall [OPTIONS]
```

### Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--keep-backups` | `-k` | Keep backups in `/var/backup` | Prompts user |
| `--help` | `-h` | Show help message | N/A |

### Examples

```bash
# Interactive uninstall (prompts for confirmation)
sudo ./netbox-installer.sh uninstall

# Uninstall and keep backups
sudo ./netbox-installer.sh uninstall --keep-backups

# Uninstall and delete backups (silent, scripted)
yes | sudo ./netbox-installer.sh uninstall
```

---

## Uninstall Workflow

The uninstall process follows this sequence:

### 1. Pre-Flight Checks

- Verify NetBox is installed
- Display installation details
- Check root privileges

### 2. User Confirmation

Display summary and ask for confirmation:

```
================================================================================
NetBox Installation Details
================================================================================
Version:          v4.4.9
Install Path:     /opt/netbox
Size:             1.2GB

Services:
  netbox: running
  netbox-rq: running
  nginx: running
  postgresql-15: running
  redis: running

Database:
  Name:           netbox

Backups:          3 available
================================================================================

WARNING: This will permanently remove NetBox and all data!

Create a final backup before uninstalling? (y/n):
```

### 3. Optional Final Backup

If user confirms, creates one last backup:

```
[INFO] Creating final backup before uninstall...
[SUCCESS] Backup created: backup-20260111-143022-pre-uninstall
```

### 4. Service Shutdown

Stops and disables all NetBox services:

```
[INFO] Stopping and disabling: netbox
[INFO] Stopping and disabling: netbox-rq
```

### 5. Component Removal

Removes all NetBox components in order:

1. Systemd service files
2. PostgreSQL database and user
3. Installation directory
4. System user
5. Nginx configuration
6. SELinux contexts
7. FAPolicyD rules

### 6. Backup Cleanup (Optional)

Prompts whether to delete backups:

```
Delete NetBox backups? (y/n):
```

If yes, removes `/var/backup/netbox-offline-installer/` directory.

### 7. Completion

```
[SUCCESS] NetBox uninstalled successfully
[INFO] Shared services preserved: postgresql-15, redis, nginx
[INFO] To restore NetBox later, use:
  ./netbox-installer.sh rollback -b backup-20260111-143022-pre-uninstall
```

---

## What Gets Removed

### ✅ Always Removed

| Component | Location | Description |
|-----------|----------|-------------|
| **NetBox Files** | `/opt/netbox/` | Complete installation directory |
| **Database** | PostgreSQL | `netbox` database dropped |
| **Database User** | PostgreSQL | `netbox` user dropped |
| **System User** | `/etc/passwd` | `netbox` user removed |
| **Systemd Services** | `/etc/systemd/system/` | `netbox.service`, `netbox-rq.service` |
| **Nginx Config** | `/etc/nginx/conf.d/` | `netbox.conf` removed |
| **SELinux Contexts** | SELinux policy | File contexts for `/opt/netbox` |
| **FAPolicyD Rules** | FAPolicyD trust DB | Trust rules for NetBox files |
| **Log Entries** | Systemd journal | Service logs (pruned during normal rotation) |

### ⚠️ Optionally Removed

| Component | Location | Default Behavior |
|-----------|----------|------------------|
| **Backups** | `/var/backup/netbox-offline-installer/` | Prompts user (can keep or delete) |

### Example File Removal

```bash
# Installation directory
/opt/netbox/                          # Entire directory deleted

# Service files
/etc/systemd/system/netbox.service    # Deleted
/etc/systemd/system/netbox-rq.service # Deleted

# Nginx configuration
/etc/nginx/conf.d/netbox.conf         # Deleted

# PostgreSQL
netbox database                       # Dropped
netbox user                           # Dropped
```

---

## What Gets Preserved

### ⚠️ Shared Services (Not Removed)

These services may be used by other applications and are **not removed**:

| Service | Why Preserved | How to Remove |
|---------|---------------|---------------|
| **PostgreSQL** | May host other databases | `sudo dnf remove postgresql*` |
| **Redis** | May be used by other apps | `sudo dnf remove redis` |
| **Nginx** | May host other websites | `sudo dnf remove nginx` |
| **Python** | System-wide interpreter | `sudo dnf remove python3` |

### ⚠️ System Packages (Not Removed)

RPM packages installed during installation remain:

```bash
# List NetBox-related packages
sudo dnf list installed | grep -E '(python3|nginx|postgresql|redis)'

# Remove manually if desired
sudo dnf remove python3-pip python3-devel gcc postgresql15-server redis nginx
```

### ⚠️ Installer Package (Not Removed)

The offline installer package directory remains:

```bash
# Example locations
/tmp/netbox-offline-rhel9-v4.4.9/
/root/netbox-offline-rhel9-v4.4.9/

# Remove manually if desired
rm -rf /tmp/netbox-offline-rhel9-v4.4.9/
```

---

## Step-by-Step Uninstall Process

### Step 1: Pre-Uninstall Checklist

```bash
# 1. Create final backup
sudo ./netbox-installer.sh backup

# 2. Export important data (optional)
# Via web interface: Admin → System → Export

# 3. Document configuration
sudo cp /opt/netbox/netbox/netbox/configuration.py ~/netbox-config.backup

# 4. Check shared services
sudo -u postgres psql -c "\l"  # Other databases?
ls -la /etc/nginx/conf.d/      # Other sites?
```

### Step 2: Run Uninstall Command

```bash
# Navigate to installer directory
cd /path/to/netbox-installer

# Run uninstall
sudo ./netbox-installer.sh uninstall
```

### Step 3: Answer Prompts

```
Create a final backup before uninstalling? (y/n): y
[INFO] Creating final backup...
[SUCCESS] Backup created: backup-20260111-143022-pre-uninstall

Are you sure you want to uninstall NetBox? (yes/no): yes

Delete NetBox backups? (y/n): n
[INFO] Backups preserved in /var/backup/netbox-offline-installer/
```

### Step 4: Verify Removal

```bash
# Check installation directory
ls -la /opt/netbox
# Expected: "No such file or directory"

# Check services
systemctl status netbox
# Expected: "Unit netbox.service could not be found"

# Check database
sudo -u postgres psql -c "\l" | grep netbox
# Expected: No output

# Check system user
id netbox
# Expected: "id: 'netbox': no such user"

# Check Nginx config
ls -la /etc/nginx/conf.d/netbox.conf
# Expected: "No such file or directory"
```

### Step 5: Optional Cleanup

```bash
# Remove shared services if no longer needed
sudo systemctl stop postgresql-15 redis nginx
sudo systemctl disable postgresql-15 redis nginx
sudo dnf remove postgresql15-server redis nginx

# Remove Python packages
sudo dnf remove python3-pip python3-devel gcc

# Remove backups (if not done during uninstall)
sudo rm -rf /var/backup/netbox-offline-installer/

# Remove installer package
rm -rf /tmp/netbox-offline-rhel9-v4.4.9/
```

---

## Selective Removal

### Remove Only NetBox (Keep Database)

**Use case:** Reinstall NetBox but keep existing data.

**Manual steps:**

```bash
# Stop services
sudo systemctl stop netbox netbox-rq

# Remove installation directory
sudo rm -rf /opt/netbox/

# Remove service files
sudo rm /etc/systemd/system/netbox.service
sudo rm /etc/systemd/system/netbox-rq.service
sudo systemctl daemon-reload

# Remove Nginx config
sudo rm /etc/nginx/conf.d/netbox.conf
sudo systemctl reload nginx

# Remove system user
sudo userdel netbox

# Database and backups are preserved
```

**To reinstall:**

```bash
# Install with existing database
sudo ./netbox-installer.sh install

# When prompted, use existing database credentials
```

### Remove Only Database (Keep Files)

**Use case:** Start fresh with new database.

**Manual steps:**

```bash
# Stop services
sudo systemctl stop netbox netbox-rq

# Drop database and user
sudo -u postgres psql -c "DROP DATABASE netbox;"
sudo -u postgres psql -c "DROP USER netbox;"

# NetBox files remain in /opt/netbox

# Reinstall database
sudo ./netbox-installer.sh install
# Will detect existing files and recreate database only
```

### Remove Backups Only

**Use case:** Free up disk space.

```bash
# List backups
sudo ./netbox-installer.sh list-backups

# Remove specific backup
sudo rm -rf /var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-*

# Remove all backups
sudo rm -rf /var/backup/netbox-offline-installer/
```

---

## Troubleshooting Uninstall

### Problem: "NetBox not installed"

**Error message:**
```
[ERROR] NetBox does not appear to be installed
[ERROR] Installation directory not found: /opt/netbox
```

**Cause:** NetBox already removed or never installed.

**Solution:**

If you still have remnants:

```bash
# Manually remove services
sudo systemctl stop netbox netbox-rq 2>/dev/null
sudo systemctl disable netbox netbox-rq 2>/dev/null
sudo rm -f /etc/systemd/system/netbox*.service
sudo systemctl daemon-reload

# Manually remove database
sudo -u postgres psql -c "DROP DATABASE IF EXISTS netbox;"
sudo -u postgres psql -c "DROP USER IF EXISTS netbox;"

# Manually remove Nginx config
sudo rm -f /etc/nginx/conf.d/netbox.conf
sudo systemctl reload nginx

# Manually remove system user
sudo userdel netbox 2>/dev/null
```

---

### Problem: Service won't stop

**Symptoms:**
```
[ERROR] Failed to stop netbox service
Job for netbox.service canceled
```

**Solution:**

```bash
# Force kill NetBox processes
sudo pkill -f gunicorn
sudo pkill -f netbox

# Force stop service
sudo systemctl kill netbox
sudo systemctl kill netbox-rq

# Wait a moment
sleep 5

# Retry uninstall
sudo ./netbox-installer.sh uninstall
```

---

### Problem: Database won't drop

**Error message:**
```
ERROR:  database "netbox" is being accessed by other users
DETAIL:  There are 2 other sessions using the database
```

**Solution:**

```bash
# Terminate all connections to the database
sudo -u postgres psql -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname='netbox';"

# Retry database drop
sudo -u postgres psql -c "DROP DATABASE netbox;"
sudo -u postgres psql -c "DROP USER netbox;"
```

---

### Problem: Permission denied removing files

**Error message:**
```
[ERROR] rm: cannot remove '/opt/netbox/...': Permission denied
```

**Cause:** SELinux or file permissions blocking removal.

**Solution:**

```bash
# Temporarily set SELinux to permissive
sudo setenforce 0

# Change ownership to root (if needed)
sudo chown -R root:root /opt/netbox/

# Remove directory
sudo rm -rf /opt/netbox/

# Re-enable SELinux
sudo setenforce 1
```

---

### Problem: Nginx fails to reload

**Error message:**
```
nginx: [emerg] open() "/etc/nginx/conf.d/netbox.conf" failed
```

**Cause:** Nginx config removed but service still references it.

**Solution:**

```bash
# Test Nginx configuration
sudo nginx -t

# If errors about missing files, reload anyway
sudo systemctl reload nginx

# Or restart Nginx
sudo systemctl restart nginx
```

---

### Problem: Backups won't delete

**Error message:**
```
[ERROR] Failed to remove backups directory
rm: cannot remove '/var/backup/...': Directory not empty
```

**Solution:**

```bash
# Force removal
sudo rm -rf /var/backup/netbox-offline-installer/

# Or remove files first
sudo find /var/backup/netbox-offline-installer/ -type f -delete
sudo find /var/backup/netbox-offline-installer/ -type d -delete
```

---

## Post-Uninstall Verification

After uninstalling, verify complete removal:

### Verification Checklist

```bash
# 1. Installation directory
[[ ! -d /opt/netbox ]] && echo "✓ Installation removed" || echo "✗ Files still present"

# 2. Services
systemctl list-units | grep netbox || echo "✓ Services removed"

# 3. Database
sudo -u postgres psql -c "\l" | grep netbox || echo "✓ Database removed"

# 4. System user
id netbox 2>&1 | grep -q "no such user" && echo "✓ User removed"

# 5. Nginx config
[[ ! -f /etc/nginx/conf.d/netbox.conf ]] && echo "✓ Nginx config removed"

# 6. Web access
curl -I http://localhost 2>&1 | grep -q "Connection refused\|404\|403" && echo "✓ Web access disabled"
```

### Expected Output

```
✓ Installation removed
✓ Services removed
✓ Database removed
✓ User removed
✓ Nginx config removed
✓ Web access disabled
```

---

## Reinstalling After Uninstall

### Fresh Installation

```bash
# Extract offline package
tar -xzf netbox-offline-rhel9-v4.4.9.tar.gz
cd netbox-offline-rhel9-v4.4.9

# Install (will prompt for configuration)
sudo ./netbox-installer.sh install
```

### Restore from Backup

```bash
# Extract offline package
tar -xzf netbox-offline-rhel9-v4.4.9.tar.gz
cd netbox-offline-rhel9-v4.4.9

# List available backups
sudo ./netbox-installer.sh list-backups

# Restore from pre-uninstall backup
sudo ./netbox-installer.sh rollback -b backup-20260111-143022-pre-uninstall
```

**Note:** Rollback command automatically reinstalls NetBox and restores data.

---

## Uninstall Checklist

Use this checklist to ensure complete removal:

- [ ] Create final backup
- [ ] Export important data
- [ ] Document configuration
- [ ] Check shared service dependencies
- [ ] Run uninstall command
- [ ] Verify installation directory removed
- [ ] Verify services removed
- [ ] Verify database removed
- [ ] Verify system user removed
- [ ] Verify Nginx config removed
- [ ] Verify web access disabled
- [ ] Optionally remove shared services
- [ ] Optionally remove system packages
- [ ] Optionally remove installer package
- [ ] Keep or delete backups

---

## Related Documentation

- **[Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide)** - Reinstalling NetBox
- **[Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Backup-and-Restore)** - Using backups to restore
- **[API Reference](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-API-Reference)** - Uninstall command details
- **[Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/09-%E2%80%90-Troubleshooting)** - General troubleshooting

---

**Need help?** Open an issue on [GitHub](https://github.com/kismetgerald/netbox-offline-installer/issues).

