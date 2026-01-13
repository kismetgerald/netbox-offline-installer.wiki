# Backup and Restore

**Purpose:** Learn how to protect your NetBox data with backups and restore when needed

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)

---

## Table of Contents

- [Overview](#overview)
- [Backup Types](#backup-types)
- [Backup Contents](#backup-contents)
- [Backup Retention](#backup-retention)
- [Creating Backups](#creating-backups)
- [Listing Backups](#listing-backups)
- [Restoring from Backup](#restoring-from-backup)
- [Backup Best Practices](#backup-best-practices)
- [Related Pages](#related-pages)

---

## Overview

Backups are copies of your NetBox installation at specific points in time. If something goes wrong (failed update, hardware failure, accidental deletion), backups let you restore NetBox to a previous working state.

### What Gets Backed Up?

NetBox backups include:
- **Database** - All your network data (IP addresses, devices, cables, etc.)
- **Configuration** - Settings, passwords, custom configuration
- **Media files** - User-uploaded files (device images, attachments, etc.)
- **Installation directory** - NetBox application files

### When Are Backups Created?

The installer creates backups automatically at key moments:

1. **Initial backup** - Right after first installation
2. **Pre-update backup** - Before updating to a new NetBox version
3. **Pre-rollback backup** - Before rolling back to a previous version

You can also create **manual backups** anytime you want.

### Why Backups Matter

**Example scenario:**
```
Monday: NetBox working perfectly
Tuesday: You update to new version
Wednesday: New version has a bug that breaks your workflow
Thursday: You rollback to Monday's pre-update backup
Result: Back to working perfectly
```

Without backups, you'd have to reinstall NetBox from scratch and manually re-enter all your data.

---

## Backup Types

### 1. Initial Backup

**When created:** Immediately after installing NetBox for the first time

**Purpose:** Capture the "fresh install" state before you add any data

**Location:** `/var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-initial`

**Example:**
```
/var/backup/netbox-offline-installer/backup-20260110-033009-initial
```

**Use case:** If you want to start over with a clean installation without having to run the full installer again.

---

### 2. Pre-Update Backup

**When created:** Automatically before every NetBox update

**Purpose:** Capture working state before updating, so you can rollback if the update causes problems

**Location:** `/var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-pre-update`

**Example:**
```
/var/backup/netbox-offline-installer/backup-20260110-040712-pre-update
```

**Use case:** Rollback to the previous NetBox version if the update fails or introduces bugs.

**Special feature:** Pre-update backups are **protected from automatic deletion** during rollback operations. The installer won't delete the backup you're rolling back to.

---

### 3. Pre-Rollback Backup

**When created:** Automatically before every rollback operation

**Purpose:** Capture current state before rollback, so you can "undo the undo" if needed

**Location:** `/var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-pre-rollback`

**Example:**
```
/var/backup/netbox-offline-installer/backup-20260110-042732-pre-rollback
```

**Use case:** If you rollback to an older version but then change your mind, you can rollback to this pre-rollback backup to get back to the newer version.

---

### 4. Manual Backup

**When created:** Whenever you run the backup command

**Purpose:** Create a backup at any time for any reason (before risky changes, before maintenance, etc.)

**Location:** `/var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-manual`

**Example:**
```
/var/backup/netbox-offline-installer/backup-20260110-040247-manual
```

**Use cases:**
- Before making major configuration changes
- Before testing new features
- Before giving someone else access
- Before hardware maintenance
- Creating weekly/monthly backups for long-term retention

**Important:** Manual backups are **never automatically deleted** by the retention policy. You must delete them manually if you want to free up disk space.

---

## Backup Contents

### 1. Database Dump

**What it is:** Complete copy of the PostgreSQL database containing all your NetBox data

**Format:** SQL dump file, compressed with gzip

**File:** `database/database.sql.gz`

**Size:** Varies based on data (typically 80KB - 10MB+ compressed)

**What's included:**
- IP addresses and subnets
- Devices, racks, and cables
- Circuits and providers
- Users and permissions
- Custom fields and tags
- All other NetBox data

**Example:**
```bash
# Uncompressed: 768KB
# Compressed: 80KB (90% compression ratio)
```

---

### 2. Configuration Files

**What it is:** Copy of critical configuration files

**File:** `config/configuration.py`

**What's included:**
- Database connection settings
- SECRET_KEY (encryption key)
- ALLOWED_HOSTS (permitted server names/IPs)
- Email configuration
- Authentication settings
- All other NetBox configuration

**Why this matters:** Without the SECRET_KEY from your configuration, you won't be able to decrypt passwords or session tokens. Restoring configuration ensures everything works exactly as it did.

---

### 3. Media Files

**What it is:** User-uploaded files (images, attachments, etc.)

**Directory:** `media/`

**What's included:**
- Device photos
- Rack elevation diagrams
- Cable/connection photos
- Any other files uploaded to NetBox

**Size:** Varies based on uploads (typically 0KB - 100MB+)

**Note:** If you haven't uploaded any files yet, this directory will be empty and the backup will note "Media directory is empty, skipping."

---

### 4. Installation Directory Tarball

**What it is:** Complete copy of the NetBox installation folder

**File:** `installation.tar.gz`

**What's included:**
- NetBox application code
- Custom scripts or modifications
- Log files (netbox.log)
- Reports and scripts

**What's excluded** (to save space):
- Python virtual environment (`venv/`) - can be recreated
- Static files (`static/`) - can be regenerated

**Size:** Typically 100-106MB compressed

---

### 5. Metadata File

**What it is:** Information about the backup itself

**File:** `backup-metadata.txt`

**What's included:**
```
Backup Date: 2026-01-10 04:02:47 EST
NetBox Version: v4.4.8
Installation Path: /opt/netbox
Database Name: netbox
Database Host: 127.0.0.1
Backup Type: manual
Created By: NetBox Offline Installer v0.0.1
```

**Why this matters:** When listing backups, the installer reads this file to show you what's in each backup without having to extract the entire backup.

---

## Backup Retention

### Retention Policy

**What is retention?** How long backups are kept before being automatically deleted.

**Default policy:** Keep last 3 backups

**Why only 3?** Balances safety (multiple restore points) with disk space (each backup is ~100-106MB).

### How Retention Works

When a new backup is created:

1. Installer counts existing backups
2. If more than 3 backups exist, delete oldest backup
3. Exception: Never delete manual backups
4. Exception: Never delete the backup being used for rollback

**Example:**
```
Before backup:
- backup-1 (oldest)
- backup-2
- backup-3

Create backup-4 →

After backup:
- backup-2
- backup-3
- backup-4 (newest)
- backup-1 deleted automatically
```

### Configuring Retention

Edit the configuration file before installation:

```bash
# In config/install.conf:
BACKUP_RETENTION=5  # Keep last 5 backups instead of 3
```

**Recommendations:**
- **Testing/development:** 2-3 backups (less disk space used)
- **Production:** 5-10 backups (more safety)
- **Limited disk space:** 1-2 backups (minimum recommended)

### Manual Backup Protection

**Important:** Manual backups are **never** automatically deleted.

**Example:**
```
Existing backups:
- backup-20260110-033009-initial (auto)
- backup-20260110-040247-manual (manual)
- backup-20260110-040712-pre-update (auto)
- backup-20260110-042732-pre-rollback (auto)

Retention policy: Keep last 3
Result: Only the oldest AUTO backup is deleted
Manual backup is always kept
```

**To delete manual backups:**
```bash
sudo rm -rf /var/backup/netbox-offline-installer/backup-20260110-040247-manual
```

### Source Backup Protection

When you run a rollback, the backup you're rolling back **to** is protected from deletion.

**Example:**
```
You rollback to: backup-20260110-040712-pre-update
Retention would normally delete oldest backup
Result: backup-20260110-040712-pre-update is NEVER deleted
         (even if it's the oldest)
```

**Why?** If the rollback fails partway through, you need that backup to retry.

---

## Creating Backups

### Manual Backup Command

Create a backup anytime with the backup command:

```bash
cd /path/to/installer
sudo ./netbox-installer.sh backup -m
```

**The `-m` flag** tells the installer this is a manual backup (won't be auto-deleted by retention policy).

### What Happens During Backup

```
[INFO] Creating manual backup...

[INFO] Backing up database...
[INFO] Database dump size: 768K
[INFO] Compressing database dump...
[INFO] Compressed to: 80K

[INFO] Media directory is empty, skipping

[INFO] Creating installation directory tarball...
[INFO] Installation tarball created: /var/backup/.../installation.tar.gz
[INFO] Tarball size: 106M

[INFO] Generating backup metadata...

[SUCCESS] Backup created: backup-20260110-040247-manual
[SUCCESS] Backup location: /var/backup/netbox-offline-installer/backup-20260110-040247-manual
[SUCCESS] Total time: 1 minute 27 seconds
```

**Timeline:**
- Database dump: 10-30 seconds
- Database compression: 5-10 seconds
- Media files: Varies (0 seconds if empty, 10-60 seconds if large)
- Installation tarball: 30-60 seconds
- Metadata generation: 1 second

**Total time:** Usually 1-2 minutes

### Backup Naming Convention

Backup names follow this pattern:

```
backup-YYYYMMDD-HHMMSS-type

Where:
- YYYYMMDD = Date (e.g., 20260110 = January 10, 2026)
- HHMMSS = Time (e.g., 040247 = 04:02:47 AM)
- type = initial, pre-update, pre-rollback, or manual
```

**Examples:**
```
backup-20260110-033009-initial
backup-20260110-040712-pre-update
backup-20260110-042732-pre-rollback
backup-20260110-040247-manual
```

**Why this format?** Lexicographically sorted (alphabetical order = chronological order), easy to identify date/time at a glance.

### Backup Location

All backups are stored under:

```
/var/backup/netbox-offline-installer/
```

**Directory structure:**
```
/var/backup/netbox-offline-installer/
├── backup-20260110-033009-initial/
│   ├── database/
│   │   └── database.sql.gz
│   ├── config/
│   │   └── configuration.py
│   ├── installation.tar.gz
│   └── backup-metadata.txt
├── backup-20260110-040247-manual/
│   └── (same structure)
└── backup-20260110-040712-pre-update/
    └── (same structure)
```

### Backup Size Estimation

**Typical backup sizes:**

| Component | Uncompressed | Compressed |
|-----------|-------------|------------|
| Database (fresh install) | 768KB | 80KB |
| Database (1 year data) | 50MB | 5-10MB |
| Configuration | 10KB | 3KB |
| Media files | 0KB-500MB+ | 0KB-100MB+ |
| Installation tarball | 300MB | 106MB |
| **Total (fresh install)** | ~300MB | **~106MB** |
| **Total (1 year data)** | ~350MB+ | **~110-120MB** |

**Disk space requirements:**
- **3 backups:** ~318-360MB
- **5 backups:** ~530-600MB
- **10 backups:** ~1.06-1.2GB

---

## Listing Backups

Before restoring or rolling back, you need to see what backups are available.

### List Backups Command

```bash
cd /path/to/installer
sudo ./netbox-installer.sh list-backups
```

### Example Output

```
Available NetBox Backups:

1. backup-20260110-040247-manual
   Date:    2026-01-10 04:02:47 EST
   Size:    106M
   Version: v4.4.8

2. backup-20260110-040712-pre-update
   Date:    2026-01-10 04:07:44 EST
   Size:    106M
   Version: v4.4.8

3. backup-20260110-042732-pre-rollback
   Date:    2026-01-10 04:27:32 EST
   Size:    106M
   Version: v4.4.9
```

### Understanding the Output

**1. Backup name:** The directory name (used in restore/rollback commands)

**2. Date:** When the backup was created (in your local timezone)

**3. Size:** Total backup size on disk

**4. Version:** NetBox version in this backup

**What to look for:**
- **To undo an update:** Use the `pre-update` backup (has old version)
- **To undo a rollback:** Use the `pre-rollback` backup (has newer version)
- **To restore specific data:** Check the Date and Version to find the right backup

---

## Restoring from Backup

### Restore vs Rollback

**What's the difference?**

| Operation | Purpose | When to Use |
|-----------|---------|-------------|
| **Rollback** | Undo an update by restoring a specific backup | After a failed or problematic update |
| **Restore** | Restore from any backup (not just pre-update) | Disaster recovery, testing, data recovery |

**This section covers restore.** For rollback after updates, see [Update and Rollback](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Update-and-Rollback).

### When to Restore

Use restore for:
- **Disaster recovery:** Server crashed, need to restore to last known good state
- **Testing:** Restore a backup to a test system to safely test changes
- **Data recovery:** Accidentally deleted data, restore from before the deletion
- **Migration:** Moving NetBox to new hardware

### Restore Command

Restore uses the same command as rollback:

```bash
cd /path/to/installer
sudo ./netbox-installer.sh rollback -b backup-name
```

**Example:**
```bash
sudo ./netbox-installer.sh rollback -b backup-20260110-040247-manual
```

### What Happens During Restore

```
[WARN] Rollback will restore NetBox to v4.4.8 from backup:
[WARN] backup-20260110-040247-manual (2026-01-10 04:02:47 EST)
[WARN] Current NetBox version v4.4.9 will be replaced
[WARN] All data created after backup will be lost
Do you want to continue? (yes/no):
```

**Type `yes` and press Enter.**

```
[INFO] Creating pre-rollback safety backup...
[SUCCESS] Safety backup created: backup-20260112-101530-pre-rollback

[INFO] Stopping NetBox services...
[SUCCESS] All services stopped

[INFO] Restoring database from backup...
[SUCCESS] Database restored (768K)

[INFO] Restoring installation directory...
[SUCCESS] Installation directory restored

[INFO] Restoring configuration...
[SUCCESS] Configuration restored

[INFO] Setting File Permissions (Rollback Restoration)...
[SUCCESS] Permissions updated

[INFO] Starting NetBox services...
[SUCCESS] All services started

[INFO] Verifying HTTP connectivity...
[SUCCESS] NetBox is accessible

[SUCCESS] Rollback completed: Restored from backup-20260110-040247-manual
[SUCCESS] Total time: 10 minutes 34 seconds
```

### Post-Restore Verification

After restore completes, verify NetBox is working:

#### 1. Check Version

```bash
cd /opt/netbox
python3 netbox/manage.py version
```

**Expected:** Version from backup (e.g., `4.4.8`)

#### 2. Check Services

```bash
systemctl status netbox netbox-rq nginx
```

**All should show:** `active (running)` in green

#### 3. Test Web Access

```bash
curl -I http://localhost/
```

**Expected:**
```
HTTP/1.1 302 Found
Server: nginx
```

#### 4. Log In and Verify Data

1. Open browser to `http://your-server-ip/`
2. Log in with superuser account
3. Check that data looks correct (IP addresses, devices, etc.)
4. Verify version in **About** page matches backup version

---

## Backup Best Practices

### 1. External Backup Storage

**Don't rely only on local backups** - if the server's hard drive fails, you lose both NetBox and its backups.

**Best practice:** Copy backups to external storage

**Options:**

**USB drive or external hard drive:**
```bash
# Copy backup to USB drive
sudo cp -r /var/backup/netbox-offline-installer/backup-20260110-040247-manual \
    /mnt/usb-drive/netbox-backups/
```

**Network file server:**
```bash
# Copy to network share
sudo scp -r /var/backup/netbox-offline-installer/backup-20260110-040247-manual \
    user@fileserver:/backups/netbox/
```

**Organization's backup system:**
```bash
# Include in your organization's backup jobs
# Add /var/backup/netbox-offline-installer/ to backup policy
```

---

### 2. Test Your Backups

**A backup you haven't tested is not a backup.**

**Why?** Backups can be corrupted, incomplete, or missing critical data. The only way to know they work is to test them.

**How to test:**

**Option A: Test restore on the same system**
```bash
# 1. Create manual backup of current state
sudo ./netbox-installer.sh backup -m

# 2. Restore older backup
sudo ./netbox-installer.sh rollback -b backup-20260110-033009-initial

# 3. Verify data restored correctly

# 4. Restore back to current state
sudo ./netbox-installer.sh rollback -b backup-20260112-latest-manual
```

**Option B: Test restore on a separate test VM** (recommended)
```bash
# 1. Build test VM with same RHEL version
# 2. Copy backup to test VM
# 3. Install NetBox from installer
# 4. Restore backup on test VM
# 5. Verify data is intact
```

**How often to test:** At least once every 3 months, or before/after major changes.

---

### 3. Disaster Recovery Planning

**What if the server completely fails?**

**Disaster recovery plan:**

1. **Document your environment:**
   - RHEL version (8.10, 9.6, etc.)
   - Server hostname and IP addresses
   - Network configuration
   - SSL certificate locations (if using custom certs)

2. **Keep installer package offline:**
   - Store copy of `netbox-offline-rhel9-v4.4.9.tar.gz` on external media
   - Ensure it matches the RHEL version you'll rebuild on

3. **Keep latest backups offline:**
   - Copy backups to USB drive weekly
   - Store off-site (different building/location)

4. **Recovery procedure:**
   ```bash
   # On new/rebuilt server:
   1. Install RHEL (same version as original)
   2. Transfer installer package
   3. Extract and run installer
   4. Transfer backup
   5. Restore from backup
   6. Verify web access and data
   ```

**Recovery time objective:** With good preparation, 30-60 minutes from bare metal to working NetBox.

---

### 4. Retention Policy Recommendations

Adjust retention based on your needs:

**Testing/Development:**
```bash
BACKUP_RETENTION=2  # Minimal disk usage
```

**Small Production (low change rate):**
```bash
BACKUP_RETENTION=5  # 5 restore points
```

**Large Production (high change rate):**
```bash
BACKUP_RETENTION=10  # 10 restore points
```

**Compliance/Audit Requirements:**
```bash
# Use manual backups for long-term retention
# Create monthly manual backups and store off-site
sudo ./netbox-installer.sh backup -m
# Label with month: backup-202601-monthly
```

---

### 5. Backup Before Risky Operations

**Always create a manual backup before:**

- Major configuration changes
- Giving admin access to new users
- Testing new features or scripts
- Database schema changes
- SSL/TLS certificate changes
- Integrating with external systems

**Example:**
```bash
# Before making risky change:
sudo ./netbox-installer.sh backup -m

# Make your changes...

# If something breaks:
sudo ./netbox-installer.sh rollback -b backup-20260112-latest-manual

# If everything works:
# Keep the backup for a while, delete manually later if needed
```

---

## Related Pages

### Getting Started
- [01 ‐ Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide) - Initial installation procedures
- [02 ‐ Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference) - Configuration options

### Managing NetBox
- [04 ‐ Update and Rollback](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Update-and-Rollback) - Update NetBox and rollback when needed
- [11 ‐ Uninstall Process](/kismetgerald/netbox-offline-installer/wiki/11-%E2%80%90-Uninstall-Process) - Removing NetBox

### Troubleshooting
- [10 ‐ Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-Troubleshooting) - Common issues and solutions
- [12 ‐ Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System) - Log file locations and analysis

### Reference
- [03 ‐ API Reference](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-API-Reference) - Command-line interface reference
- [14 ‐ Release Notes](/kismetgerald/netbox-offline-installer/wiki/14-%E2%80%90-Release-Notes) - Version history and changes

---

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)
