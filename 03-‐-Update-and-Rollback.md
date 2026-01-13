# Update and Rollback

**Purpose:** Learn how to safely update NetBox to newer versions and rollback if needed

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)

---

## Table of Contents

- [Overview](#overview)
- [Update Process](#update-process)
  - [Pre-Update Checklist](#pre-update-checklist)
  - [Building the New Version](#building-the-new-version)
  - [Running the Update](#running-the-update)
  - [Post-Update Verification](#post-update-verification)
  - [Update Troubleshooting](#update-troubleshooting)
- [Rollback Process](#rollback-process)
  - [When to Rollback](#when-to-rollback)
  - [Listing Available Backups](#listing-available-backups)
  - [Running a Rollback](#running-a-rollback)
  - [Post-Rollback Verification](#post-rollback-verification)
- [Version Compatibility](#version-compatibility)
- [Related Pages](#related-pages)

---

## Overview

NetBox releases updates regularly with new features, bug fixes, and security patches. This page explains how to safely update your NetBox installation and rollback to a previous version if something goes wrong.

### What is an Update?

**An update** means replacing your current NetBox version with a newer version while preserving all your data (IP addresses, devices, cables, etc.).

**Example:** Updating from NetBox v4.4.8 to v4.4.9

### What is a Rollback?

**A rollback** means restoring a previous backup to undo an update. This brings NetBox back to exactly how it was before the update.

**Example:** If v4.4.9 has problems, rollback to v4.4.8

### How Updates Work

```
Current State: NetBox v4.4.8
       ↓
   (Automatic backup created)
       ↓
Update Process: Install v4.4.9
       ↓
New State: NetBox v4.4.9 (data preserved)
       ↓
   (If problems occur...)
       ↓
Rollback: Restore from backup
       ↓
Back to: NetBox v4.4.8
```

### Safety Features

The installer includes automatic safety features:

1. **Pre-update backup** - Created automatically before every update
2. **Pre-rollback backup** - Created before rollback (so you can undo the rollback)
3. **Source backup protection** - The backup you're rolling back to cannot be deleted
4. **Version detection** - Prevents incompatible updates
5. **Service verification** - Ensures NetBox is working before finishing

---

## Update Process

### Pre-Update Checklist

Before updating NetBox, complete these steps:

#### 1. Check Current Version

Find out what version you're currently running:

```bash
cd /opt/netbox
python3 netbox/manage.py version
```

**Example output:**
```
4.4.8
```

**What this means:** You're running NetBox version 4.4.8

#### 2. Review Release Notes

Check what's new in the version you want to install:

- **GitHub Releases:** https://github.com/netbox-community/netbox/releases
- **Upgrade Guide:** https://docs.netbox.dev/en/stable/installation/upgrading/

**Look for:**
- 🆕 New features
- 🐛 Bug fixes
- 🔒 Security patches
- ⚠️ Breaking changes
- 📋 Prerequisites

#### 3. Create Manual Backup (Optional but Recommended)

Even though the installer creates automatic backups, it's smart to create a manual backup before major updates:

```bash
cd /path/to/installer
sudo ./netbox-installer.sh backup -m
```

**Why do this?** Manual backups don't get automatically deleted by retention policy. You keep this backup as long as you want.

#### 4. Verify System Health

Make sure NetBox is working correctly before updating:

```bash
# Check all services are running
systemctl status netbox netbox-rq nginx postgresql redis

# Test HTTP access
curl -I http://localhost/

# Check disk space (need at least 2GB free)
df -h /opt /var
```

**All services should show:** `active (running)`
**HTTP should return:** `HTTP/1.1 302 Found`
**Disk space:** At least 2GB free on both `/opt` and `/var`

#### 5. Plan Maintenance Window

**How long does an update take?**
- Small updates (4.4.8 → 4.4.9): About 7-10 minutes
- Major updates (4.3.x → 4.4.x): About 15-20 minutes

**When to schedule:**
- During low-traffic hours
- When you have time to monitor and troubleshoot
- When you can rollback if needed

---

### Building the New Version

You need to build a new offline package with the version you want to install.

**Important:** Build the package on a system that **matches your target OS version**:
- For RHEL 8 targets: Build on RHEL 8
- For RHEL 9 targets: Build on RHEL 9

#### On Your Build System (with internet):

```bash
# Transfer the installer code to your build system
cd /path/to/netbox-offline-installer

# Build the new version package
sudo NETBOX_VERSION="4.4.9" ./netbox-installer.sh build
```

**What does NETBOX_VERSION do?**
- Without it: Builds latest NetBox version available
- With it: Builds the specific version you want (e.g., "4.4.9")

#### Example Build Output:

```
[INFO] NetBox Offline Installer v0.0.1
[INFO] Starting offline package build for NetBox v4.4.9 (RHEL 9)...
[INFO] Detected RHEL version: 9
[INFO] Detected RHEL Full Version: 9.6
[INFO] Target Python version: 3.11 (enforced for consistency)
...
[SUCCESS] Package created: ./dist/netbox-offline-rhel9-v4.4.9.tar.gz
[SUCCESS] SHA256: 2a276d506b77164a832718efc3c2eddb589e400183aa04da2f5901c3d05ba51e
```

#### Transfer to Air-Gapped System:

```bash
# From build system to target system:
scp ./dist/netbox-offline-rhel9-v4.4.9.tar.gz user@target-server:/tmp/
```

---

### Running the Update

Now that you have the new package on your air-gapped system, run the update.

#### 1. Extract the Package

```bash
cd /tmp
tar -xzf netbox-offline-rhel9-v4.4.9.tar.gz
cd netbox-offline-rhel9-v4.4.9
```

#### 2. Run Update Command

**Interactive mode (recommended for first-time users):**

```bash
sudo ./netbox-installer.sh update
```

The installer will:
- Detect your current version (e.g., v4.4.8)
- Detect the new version (e.g., v4.4.9)
- Show you what will happen
- Ask for confirmation before proceeding

**Silent mode (for automation):**

```bash
sudo ./netbox-installer.sh update --yes
```

Skips all confirmation prompts.

#### 3. What Happens During Update

You'll see these stages (example from v4.4.8 → v4.4.9):

```
[INFO] Current version: v4.4.8
[INFO] New version:     v4.4.9
[INFO] Update type:     upgrade

[INFO] Creating pre-update backup...
[SUCCESS] Backup created: backup-20260110-040712-pre-update

[INFO] Stopping NetBox services...
[SUCCESS] All services stopped

[INFO] Updating Python dependencies (105 packages)...
[INFO] This may take 1-2 minutes...
[SUCCESS] Python dependencies updated

[INFO] Updating NetBox files...
[SUCCESS] NetBox files updated

[INFO] Running database migrations (may take 2-5 minutes)...
[SUCCESS] Database migrations completed

[INFO] Collecting static files...
[SUCCESS] Static files updated

[INFO] Setting File Permissions (NetBox Update)...
[SUCCESS] Permissions updated

[INFO] Starting NetBox services...
[SUCCESS] All services started

[INFO] Verifying HTTP connectivity...
[SUCCESS] NetBox is accessible

[SUCCESS] Update completed: v4.4.8 → v4.4.9
[SUCCESS] Total time: 6 minutes 55 seconds
```

**Timeline breakdown:**
- Pre-update backup: 30 seconds
- Service stop: 10 seconds
- Python dependencies: 1-2 minutes
- Database migrations: 2-5 minutes
- Static files: 30 seconds
- Permissions: 2-3 minutes
- Service start: 30 seconds
- Verification: 10 seconds

#### 4. Automatic Pre-Update Backup

**The installer automatically creates a backup before updating.** This backup includes:

- Your database (all your IP addresses, devices, cables, etc.)
- Configuration files (settings, passwords)
- Installation files

**Backup location:** `/var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-pre-update`

**Example:**
```
/var/backup/netbox-offline-installer/backup-20260110-040712-pre-update
```

**Why this matters:** If the update fails or causes problems, you can rollback to this backup and get back to exactly how things were.

---

### Post-Update Verification

After the update completes, verify everything is working:

#### 1. Check Version

```bash
cd /opt/netbox
python3 netbox/manage.py version
```

**Expected output:** Should show the new version (e.g., `4.4.9`)

#### 2. Check Services

```bash
systemctl status netbox netbox-rq nginx
```

**All should show:** `active (running)` in green

#### 3. Test Web Access

```bash
curl -I http://localhost/
```

**Expected output:**
```
HTTP/1.1 302 Found
Server: nginx
```

#### 4. Log In via Browser

1. Open your browser
2. Go to: `http://your-netbox-server/`
3. Log in with your superuser account
4. Click **About** in the top-right corner

**Verify:**
- Version number matches what you installed (e.g., "4.4.9")
- Python version shows correctly
- Database shows as connected

#### 5. Spot-Check Your Data

Click around NetBox and verify your data is intact:

- **IPAM → IP Addresses** - Check some IP addresses
- **DCIM → Devices** - Check some devices
- **DCIM → Cables** - Check some cables

**Everything should look exactly like it did before the update.**

---

### Update Troubleshooting

#### Problem: Update Shows "same" Version

```
[INFO] Current version: v4.4.9
[INFO] New version:     v4.4.9
[INFO] Update type:     same
```

**What this means:** You're trying to "update" to the version already installed.

**Solutions:**

1. **Check if you actually need to update:**
   ```bash
   cd /opt/netbox
   python3 netbox/manage.py version
   ```

2. **If you want to force reinstall the same version:**
   - This can fix corrupted files
   - The installer allows same-version updates
   - All your data is preserved

3. **If you want a newer version:**
   - Build a package with a higher version number
   - Example: If on v4.4.9, build v4.5.0 or higher

#### Problem: Migration Errors

```
[ERROR] Database migrations failed
```

**Possible causes:**

1. **Database is not running:**
   ```bash
   systemctl status postgresql
   # If not running:
   systemctl start postgresql
   ```

2. **Database connection error:**
   ```bash
   # Check database settings
   cat /opt/netbox/netbox/netbox/configuration.py | grep -A 10 "^DATABASES"

   # Test connection
   sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox -c "SELECT version();"
   ```

3. **Disk full:**
   ```bash
   df -h /var
   # If low, clean up old backups:
   ls -lh /var/backup/netbox-offline-installer/
   ```

**Solution:** Check the log file for detailed error messages:

```bash
tail -100 /var/log/netbox-installer/netbox-installer-YYYYMMDD-HHMMSS.log | grep -i error
```

#### Problem: Services Won't Start After Update

```
[ERROR] Failed to start netbox service
```

**Troubleshooting steps:**

1. **Check service status:**
   ```bash
   systemctl status netbox
   journalctl -u netbox -n 50
   ```

2. **Check configuration syntax:**
   ```bash
   cd /opt/netbox
   sudo -u netbox python3 netbox/manage.py check
   ```

3. **Check Python dependencies:**
   ```bash
   cd /opt/netbox
   source venv/bin/activate
   pip list | grep -i netbox
   ```

4. **Try manual service start:**
   ```bash
   systemctl start netbox
   systemctl status netbox
   ```

**If services still won't start:** Consider rolling back to the pre-update backup (see [Rollback Process](#rollback-process))

#### Problem: Web Interface Shows Errors

**Symptoms:**
- 500 Internal Server Error
- Pages load but show error messages
- Missing features or broken functionality

**Troubleshooting:**

1. **Check NetBox logs:**
   ```bash
   # Application errors
   tail -100 /opt/netbox/netbox/netbox.log

   # Web server errors
   tail -100 /var/log/nginx/error.log
   ```

2. **Check for missing static files:**
   ```bash
   cd /opt/netbox
   sudo -u netbox python3 netbox/manage.py collectstatic --no-input
   ```

3. **Restart services:**
   ```bash
   systemctl restart netbox netbox-rq nginx
   ```

**If web interface is broken:** Rollback to the pre-update backup

---

## Rollback Process

### When to Rollback

Consider rolling back if:

- ❌ Update failed with errors
- ❌ Services won't start after update
- ❌ Web interface is broken or showing errors
- ❌ Critical functionality is missing or broken
- ❌ Performance is significantly worse
- ❌ You discover a major bug in the new version

**Good news:** Rolling back is safe and automated. The installer handles all the complexity.

---

### Listing Available Backups

Before rolling back, see what backups are available:

```bash
cd /path/to/installer
sudo ./netbox-installer.sh list-backups
```

**Example output:**

```
Available NetBox Backups:

1. backup-20260110-040712-pre-update
   Date:    2026-01-10 04:07:44 EST
   Size:    106M
   Version: v4.4.8

2. backup-20260110-040247-manual
   Date:    2026-01-10 04:02:47 EST
   Size:    106M
   Version: v4.4.8

3. backup-20260110-033009-initial
   Date:    2026-01-10 03:30:09 EST
   Size:    106M
   Version: v4.4.8
```

**What to look for:**

- **Backup name** - Shows when created and type (pre-update, manual, initial)
- **Date** - When the backup was created
- **Size** - How much disk space it uses
- **Version** - What NetBox version is in this backup

**Which backup should I use?**

- **To undo an update:** Use the `pre-update` backup
- **To go back further:** Use a `manual` or `initial` backup

---

### Running a Rollback

#### 1. Choose Your Target Backup

From the list above, decide which backup to restore. Usually, you want the `pre-update` backup.

**Example:** Let's rollback to `backup-20260110-040712-pre-update` (v4.4.8)

#### 2. Run Rollback Command

```bash
cd /path/to/installer
sudo ./netbox-installer.sh rollback -b backup-20260110-040712-pre-update
```

**What the `-b` flag does:** Specifies which backup to restore

#### 3. Confirm Rollback

The installer will show you what will happen:

```
[WARN] Rollback will restore NetBox to v4.4.8 from backup:
[WARN] backup-20260110-040712-pre-update (2026-01-10 04:07:44 EST)
[WARN] Current NetBox version v4.4.9 will be replaced
[WARN] All data created after backup will be lost
Do you want to continue? (yes/no):
```

Type `yes` and press Enter.

**⚠️ Important:** Any data you added/changed **after** the backup was created will be lost. This is why the pre-update backup is usually the right choice - it has everything from right before the update.

#### 4. What Happens During Rollback

```
[INFO] Creating pre-rollback safety backup...
[SUCCESS] Safety backup created: backup-20260110-042732-pre-rollback

[INFO] Stopping NetBox services...
[SUCCESS] All services stopped

[INFO] Restoring database from backup...
[SUCCESS] Database restored (740K)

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

[SUCCESS] Rollback completed: Restored from backup-20260110-040712-pre-update
[SUCCESS] Total time: 10 minutes 34 seconds
```

**Timeline breakdown:**
- Pre-rollback backup: 1 minute
- Service stop: 10 seconds
- Database restore: 2-3 minutes
- File restore: 1-2 minutes
- Permissions: 2-3 minutes
- Service start: 30 seconds
- Verification: 10 seconds

#### 5. Pre-Rollback Safety Backup

**The installer automatically creates a backup before rolling back.** This backup contains your current state (v4.4.9).

**Why?** If you change your mind or the rollback causes problems, you can rollback **to this backup** and get back to v4.4.9.

**Backup location:** `/var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-pre-rollback`

**Example:**
```
/var/backup/netbox-offline-installer/backup-20260110-042732-pre-rollback
```

---

### Post-Rollback Verification

After rollback completes, verify everything is working:

#### 1. Check Version

```bash
cd /opt/netbox
python3 netbox/manage.py version
```

**Expected output:** Should show the version from the backup (e.g., `4.4.8`)

#### 2. Check Services

```bash
systemctl status netbox netbox-rq nginx
```

**All should show:** `active (running)` in green

#### 3. Test Web Access

```bash
curl -I http://localhost/
```

**Expected output:**
```
HTTP/1.1 302 Found
Server: nginx
```

#### 4. Log In and Verify Data

1. Open your browser
2. Go to: `http://your-netbox-server/`
3. Log in with your superuser account
4. Verify version in **About** page matches backup version
5. Spot-check your data (IP addresses, devices, cables)

**Everything should look exactly like it did when the backup was created.**

---

## Version Compatibility

### Upgrade Paths

**Can I skip versions?**

Generally, yes. NetBox supports upgrading from older versions directly to newer versions.

**Examples of valid upgrades:**
- ✅ 4.4.8 → 4.4.9 (patch update)
- ✅ 4.4.8 → 4.5.0 (minor update)
- ✅ 4.3.0 → 4.5.0 (skipping minor versions)
- ✅ 3.7.0 → 4.5.0 (major version jump)

**However:**
- Always read the **Release Notes** for breaking changes
- Check the **Upgrade Guide** for special instructions
- Test in a non-production environment first for major jumps

### Downgrade Limitations

**Can I rollback to any older version?**

⚠️ **Only if you have a backup from that version.**

**Examples:**

✅ **Rollback works:**
```
You're on: v4.4.9
You have: backup-20260110-040712-pre-update (v4.4.8)
Result: Can rollback to v4.4.8
```

❌ **Rollback doesn't work:**
```
You're on: v4.4.9
You want: v4.4.7
You have: No backup from v4.4.7
Result: Cannot rollback to v4.4.7
```

**Solution:** Always create manual backups before major updates if you want to keep the option to rollback later.

### Database Migration Reversibility

**What are database migrations?**

Migrations are changes to your database structure (tables, columns, relationships). When you update NetBox, migrations run automatically to update the database.

**Are migrations reversible?**

⚠️ **Not directly.** You cannot "undo" migrations individually.

**However:**

✅ **Rollback restores your entire database** from the backup, which effectively "reverses" all migrations from the update.

**Example:**
```
Before update: Database has 202 migrations
After update: Database has 215 migrations (13 new)
After rollback: Database back to 202 migrations
```

**Why this matters:** You don't need to worry about "reversing" migrations manually. Rollback handles it automatically by restoring the backup.

---

## Related Pages

### Getting Started
- [01 ‐ Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide) - Initial installation procedures
- [02 ‐ Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference) - Configuration options

### Managing NetBox
- [05 ‐ Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/05-%E2%80%90-Backup-and-Restore) - Backup strategies and restoration
- [11 ‐ Uninstall Process](/kismetgerald/netbox-offline-installer/wiki/11-%E2%80%90-Uninstall-Process) - Removing NetBox

### Troubleshooting
- [09 ‐ Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/09-%E2%80%90-Troubleshooting) - Common issues and solutions
- [12 ‐ Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System) - Log file locations and analysis

### Reference
- [10 ‐ API Reference](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-API-Reference) - Command-line interface reference
- [14 ‐ Release Notes](/kismetgerald/netbox-offline-installer/wiki/14-%E2%80%90-Release-Notes) - Version history and changes

---

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)
