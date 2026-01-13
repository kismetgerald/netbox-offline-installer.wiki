# Troubleshooting

This guide helps you diagnose and resolve common issues with the NetBox Offline Installer.

**Quick Links:**
- [Build Issues](#build-issues)
- [Installation Issues](#installation-issues)
- [Access Issues](#access-issues)
- [Update Issues](#update-issues)
- [Backup/Restore Issues](#backuprestore-issues)
- [Log Analysis](#log-analysis)
- [System Diagnostics](#system-diagnostics)

---

## Table of Contents

- [Build Issues](#build-issues)
  - [yumdownloader: command not found](#problem-yumdownloader-command-not-found)
  - [Python wheel download failures](#problem-python-wheel-download-failures)
  - [/tmp mounted noexec](#problem-tmp-mounted-noexec)
  - [DVD repository detection issues](#problem-dvd-repository-detection-issues)
  - [Python version mismatch](#problem-python-version-mismatch)
- [Installation Issues](#installation-issues)
  - [PostgreSQL initialization failures](#problem-postgresql-initialization-failures)
  - [Database creation errors](#problem-database-creation-errors)
  - [NetBox service won't start](#problem-netbox-service-wont-start)
  - [Nginx configuration errors](#problem-nginx-configuration-errors)
  - [SELinux denials](#problem-selinux-denials)
  - [FAPolicyD blocking execution](#problem-fapolicyd-blocking-execution)
  - [Permission denied errors](#problem-permission-denied-errors)
- [Access Issues](#access-issues)
  - [Cannot access web interface](#problem-cannot-access-web-interface)
  - [Firewall blocking connections](#problem-firewall-blocking-connections)
  - [Nginx 502 Bad Gateway](#problem-nginx-502-bad-gateway)
  - [SSL certificate errors](#problem-ssl-certificate-errors)
  - [ALLOWED_HOSTS configuration](#problem-allowed_hosts-configuration)
- [Update Issues](#update-issues)
  - [Version detection failures](#problem-version-detection-failures)
  - [Migration errors](#problem-migration-errors)
  - [Dependency conflicts](#problem-dependency-conflicts)
  - [Configuration not preserved](#problem-configuration-not-preserved)
  - [Service restart failures](#problem-service-restart-failures)
- [Backup/Restore Issues](#backuprestore-issues)
  - [Database backup failures](#problem-database-backup-failures)
  - [Permission denied on /var/backup](#problem-permission-denied-on-varbackup)
  - [Insufficient disk space](#problem-insufficient-disk-space)
  - [Corrupted backups](#problem-corrupted-backups)
  - [Restoration failures](#problem-restoration-failures)
- [Log Analysis](#log-analysis)
- [System Diagnostics](#system-diagnostics)

---

## Build Issues

### Problem: "yumdownloader: command not found"

**Error message:**
```
[ERROR] yumdownloader: command not found
[ERROR] Failed to download RPM packages
```

**Cause:** The `yum-utils` package (which provides `yumdownloader`) is not installed.

**Solution:**

```bash
# RHEL 8/9
sudo dnf install -y yum-utils

# Retry the build
sudo ./netbox-installer.sh build
```

**Why this happens:** The installer uses `yumdownloader` to download RPM packages without installing them. RHEL doesn't include this tool by default in minimal installations.

---

### Problem: Python wheel download failures

**Error message:**
```
[ERROR] Failed to download Python wheel: netbox==4.4.9
[ERROR] Could not find a version that satisfies the requirement netbox==4.4.9
```

**Cause:** No internet connectivity or PyPI servers are unreachable.

**Solution A - Check internet connectivity:**

```bash
# Test general connectivity
ping -c 3 8.8.8.8

# Test PyPI access
curl -I https://pypi.org

# Test DNS resolution
nslookup pypi.org
```

**Solution B - Use proxy if required:**

```bash
# Set proxy environment variables
export http_proxy="http://proxy.example.com:8080"
export https_proxy="http://proxy.example.com:8080"
export no_proxy="localhost,127.0.0.1"

# Retry build
sudo -E ./netbox-installer.sh build
```

**Solution C - Check firewall rules:**

```bash
# Check if outbound HTTPS (port 443) is allowed
sudo firewall-cmd --list-all

# Add temporary rule if needed (not recommended for production)
sudo firewall-cmd --add-port=443/tcp --zone=public
```

---

### Problem: "/tmp mounted noexec"

**Error message:**
```
[ERROR] Cannot execute Python scripts in /tmp
[ERROR] /tmp is mounted with noexec flag
```

**Cause:** The `/tmp` directory is mounted with the `noexec` option (common in hardened systems), preventing Python wheel builds.

**Solution A - Use /var/tmp instead:**

```bash
# Edit build configuration
vi config/build.conf

# Change:
BUILD_WORKSPACE="/tmp/netbox-build"
# To:
BUILD_WORKSPACE="/var/tmp/netbox-build"

# Retry build
sudo ./netbox-installer.sh build
```

**Solution B - Temporarily remount /tmp with exec (requires root):**

```bash
# Check current mount options
mount | grep /tmp

# Remount with exec (temporary, lost on reboot)
sudo mount -o remount,exec /tmp

# Run the build
sudo ./netbox-installer.sh build

# Remount with noexec after build completes
sudo mount -o remount,noexec /tmp
```

**Permanent Solution:**

Edit `/etc/fstab` to change `/tmp` mount options permanently (requires system reboot).

---

### Problem: DVD repository detection issues

**Error message:**
```
[WARN] No DVD device found at /dev/sr0
[WARN] Skipping local repository configuration
```

**Symptoms:**
- Build process downloads packages from internet instead of using DVD
- Slower build times in air-gapped environments

**Cause:** RHEL installation DVD not mounted or detected.

**Solution A - Mount DVD manually:**

```bash
# Create mount point
sudo mkdir -p /mnt/rhel-dvd

# Mount the DVD (adjust device path as needed)
sudo mount /dev/sr0 /mnt/rhel-dvd

# Verify contents
ls /mnt/rhel-dvd/BaseOS
ls /mnt/rhel-dvd/AppStream

# Edit build configuration to use this path
vi config/build.conf
# Set: DVD_MOUNT_PATH="/mnt/rhel-dvd"
```

**Solution B - Mount ISO file:**

```bash
# If you have an ISO file instead of physical DVD
sudo mkdir -p /mnt/rhel-iso

sudo mount -o loop /path/to/rhel-8.10-x86_64-dvd.iso /mnt/rhel-iso

# Edit build configuration
vi config/build.conf
# Set: DVD_MOUNT_PATH="/mnt/rhel-iso"
```

**Solution C - Use network repositories:**

```bash
# Register system with Red Hat (requires subscription)
sudo subscription-manager register
sudo subscription-manager attach --auto

# Build will use online repositories
sudo ./netbox-installer.sh build
```

---

### Problem: Python version mismatch

**Error message:**
```
[ERROR] Python 3.11 required, but Python 3.12 found
[ERROR] Package manifest specifies Python 3.11
```

**Cause:** Attempting to install a package built for a different Python version.

**Solution:**

The installer enforces Python version consistency. You must build on the same RHEL version as the target:

| Build System | Target System | Python Version | Compatible? |
|--------------|---------------|----------------|-------------|
| RHEL 8 | RHEL 8 | 3.11 | ✅ Yes |
| RHEL 9 | RHEL 9 | 3.11 | ✅ Yes |
| RHEL 10 | RHEL 10 | 3.12 | ✅ Yes |
| RHEL 8 | RHEL 9 | Mismatch | ❌ No |
| RHEL 9 | RHEL 8 | Mismatch | ❌ No |

**Correct approach:**

```bash
# Rebuild package on the same RHEL version as target
# Example: For RHEL 8 targets, build on RHEL 8 system

# On RHEL 8 build system:
sudo ./netbox-installer.sh build

# Transfer to RHEL 8 target system:
scp dist/netbox-offline-rhel8-v4.4.9.tar.gz target-server:/tmp/
```

---

## Installation Issues

### Problem: PostgreSQL initialization failures

**Error message:**
```
[ERROR] Failed to initialize PostgreSQL database cluster
[ERROR] Data directory /var/lib/pgsql/15/data already exists
```

**Cause A:** PostgreSQL data directory already exists from previous installation.

**Solution A - Fresh installation (⚠️ DESTROYS EXISTING DATA):**

```bash
# Stop PostgreSQL
sudo systemctl stop postgresql-15

# Remove existing data directory
sudo rm -rf /var/lib/pgsql/15/data

# Retry installation
sudo ./netbox-installer.sh install
```

**Cause B:** Insufficient disk space for database initialization.

**Solution B - Check disk space:**

```bash
# Check available space
df -h /var

# PostgreSQL initialization requires at least 500MB free
# Clean up if needed:
sudo journalctl --vacuum-size=100M
sudo dnf clean all
```

**Cause C:** SELinux preventing PostgreSQL initialization.

**Solution C - Check SELinux denials:**

```bash
# Check for denials
sudo ausearch -m avc -ts recent | grep postgres

# If denials found, temporarily set to permissive mode
sudo setenforce 0

# Retry installation
sudo ./netbox-installer.sh install

# Re-enable enforcing mode
sudo setenforce 1
```

---

### Problem: Database creation errors

**Error message:**
```
[ERROR] Could not create database "netbox"
ERROR:  database "netbox" already exists
```

**Cause:** NetBox database already exists from previous installation.

**Solution A - Use existing database (if data should be preserved):**

This typically means NetBox is already installed. Consider using `update` instead of `install`.

**Solution B - Fresh installation (⚠️ DESTROYS EXISTING DATA):**

```bash
# Drop the existing database
sudo -u postgres psql -c "DROP DATABASE netbox;"
sudo -u postgres psql -c "DROP USER netbox;"

# Retry installation
sudo ./netbox-installer.sh install
```

**Solution C - Use cleanup script for testing:**

```bash
# For test environments only (⚠️ DESTROYS ALL DATA)
cd utils
sudo ./cleanup-test-env.sh --force

# Retry installation
cd ..
sudo ./netbox-installer.sh install
```

---

### Problem: NetBox service won't start

**Error message:**
```
[ERROR] NetBox service failed to start
[ERROR] See 'systemctl status netbox' and 'journalctl -xe' for details
```

**Diagnostic steps:**

```bash
# Check service status
sudo systemctl status netbox

# Check recent logs
sudo journalctl -u netbox -n 50 --no-pager

# Check NetBox application logs
sudo tail -n 100 /opt/netbox/netbox/netbox.log

# Check Gunicorn worker logs
sudo journalctl -u netbox -f
```

**Common causes and solutions:**

#### Cause A: Configuration file syntax error

**Symptoms:**
```
ModuleNotFoundError: No module named 'netbox.configuration'
```

**Solution:**
```bash
# Validate Python syntax
sudo -u netbox /opt/netbox/venv/bin/python -c "import sys; sys.path.insert(0, '/opt/netbox/netbox'); import netbox.configuration"

# If errors found, check configuration
sudo vi /opt/netbox/netbox/netbox/configuration.py
```

#### Cause B: Database connection refused

**Symptoms:**
```
django.db.utils.OperationalError: could not connect to server: Connection refused
```

**Solution:**
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql-15

# Start if stopped
sudo systemctl start postgresql-15

# Check database connectivity
sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox -c "SELECT 1;"
```

#### Cause C: Missing Python dependencies

**Symptoms:**
```
ModuleNotFoundError: No module named 'django'
```

**Solution:**
```bash
# Reinstall Python dependencies
sudo -u netbox /opt/netbox/venv/bin/pip install --force-reinstall \
  --no-index --find-links=/opt/netbox/wheels \
  -r /opt/netbox/requirements.txt
```

---

### Problem: Nginx configuration errors

**Error message:**
```
[ERROR] nginx: configuration file /etc/nginx/nginx.conf test failed
nginx: [emerg] unexpected "}" in /etc/nginx/conf.d/netbox.conf:45
```

**Solution:**

```bash
# Test nginx configuration
sudo nginx -t

# Check syntax of NetBox configuration file
sudo vi /etc/nginx/conf.d/netbox.conf

# Common issues:
# - Missing semicolons
# - Mismatched braces { }
# - Incorrect indentation

# After fixing, test again
sudo nginx -t

# Reload nginx
sudo systemctl reload nginx
```

**RHEL 8-specific issue:**

On RHEL 8, the default `/etc/nginx/nginx.conf` may have conflicting `default_server` directives. The installer automatically fixes this, but if you see errors:

```bash
# Check for default_server conflicts
grep "default_server" /etc/nginx/nginx.conf

# Remove default_server from main config
sudo sed -i 's/listen       80 default_server;/listen       80;/' /etc/nginx/nginx.conf
sudo sed -i 's/listen       \[::\]:80 default_server;/listen       [::]:80;/' /etc/nginx/nginx.conf

# Reload nginx
sudo nginx -t && sudo systemctl reload nginx
```

---

### Problem: SELinux denials

**Error message:**
```
[ERROR] Permission denied: '/opt/netbox/netbox/static/'
```

**Symptoms:**
- 403 Forbidden errors in web browser
- Nginx cannot read NetBox static files
- NetBox cannot write to media directory

**Diagnostic steps:**

```bash
# Check for SELinux denials
sudo ausearch -m avc -ts recent

# Analyze specific denials
sudo ausearch -m avc -ts recent | audit2why

# Check current SELinux contexts
ls -Z /opt/netbox/netbox/static
ls -Z /opt/netbox/netbox/media
```

**Solution - Reapply correct contexts:**

```bash
# Restore default contexts
sudo restorecon -Rv /opt/netbox/

# Or manually set contexts
sudo semanage fcontext -a -t httpd_sys_content_t "/opt/netbox/netbox/static(/.*)?"
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/opt/netbox/netbox/media(/.*)?"
sudo restorecon -Rv /opt/netbox/

# Allow HTTP connections if needed
sudo setsebool -P httpd_can_network_connect 1
```

**Temporary workaround (testing only):**

```bash
# Set SELinux to permissive mode temporarily
sudo setenforce 0

# Test if issue is resolved
# If yes, it's an SELinux policy issue

# Re-enable enforcing mode
sudo setenforce 1
```

---

### Problem: FAPolicyD blocking execution

**Error message:**
```
[ERROR] /opt/netbox/venv/bin/python3: Operation not permitted
```

**Symptoms:**
- Python scripts fail with "Operation not permitted"
- NetBox service fails to start
- Installer cannot execute Python commands

**Diagnostic steps:**

```bash
# Check FAPolicyD status
sudo systemctl status fapolicyd

# Check recent denials
sudo journalctl -u fapolicyd -n 50 --no-pager | grep -i denied

# List trust database
sudo fapolicyd-cli --list
```

**Solution - Add Python to trust database:**

```bash
# Trust Python interpreter
sudo fapolicyd-cli --file add /opt/netbox/venv/bin/python3

# Trust all files in venv
sudo fapolicyd-cli --dir add /opt/netbox/venv

# Update and restart FAPolicyD
sudo fapolicyd-cli --update
sudo systemctl restart fapolicyd

# Verify trust rules
sudo fapolicyd-cli --list | grep netbox
```

**The installer does this automatically during installation, but if you modify Python or add new scripts:**

```bash
# Re-run security hardening
cd /path/to/installer
sudo ./netbox-installer.sh install  # This will detect existing installation and update security settings
```

---

### Problem: Permission denied errors

**Error message:**
```
[ERROR] PermissionError: [Errno 13] Permission denied: '/opt/netbox/netbox/media/image-attachments/'
```

**Cause:** Incorrect file ownership or permissions.

**Solution:**

```bash
# Check current ownership
ls -la /opt/netbox/

# Fix ownership (should be netbox:netbox)
sudo chown -R netbox:netbox /opt/netbox/

# Fix permissions
sudo chmod -R 755 /opt/netbox/
sudo chmod -R 775 /opt/netbox/netbox/media/
sudo chmod -R 775 /opt/netbox/netbox/reports/
sudo chmod -R 775 /opt/netbox/netbox/scripts/

# Restart services
sudo systemctl restart netbox netbox-rq
```

---

## Access Issues

### Problem: Cannot access web interface

**Symptoms:**
- Browser shows "Connection refused" or timeout
- `curl http://localhost` fails

**Diagnostic workflow:**

```mermaid
graph TD
    Start[Cannot Access NetBox] --> LocalTest[Test from localhost]
    LocalTest -->|Works| Remote[Test from remote host]
    LocalTest -->|Fails| Services[Check services]

    Services --> NetBoxStatus[systemctl status netbox]
    Services --> NginxStatus[systemctl status nginx]

    NetBoxStatus -->|Not running| StartNetBox[Start NetBox service]
    NginxStatus -->|Not running| StartNginx[Start Nginx service]

    Remote -->|Fails| Firewall[Check firewall]
    Remote -->|Works| Complete[Access working!]

    Firewall --> AllowHTTP[firewall-cmd --add-service=http]
```

**Step 1 - Test from localhost:**

```bash
# Test HTTP connectivity
curl -I http://localhost

# Expected: HTTP/1.1 302 Found (redirect to /login/)
```

**Step 2 - Check services:**

```bash
# Check all NetBox services
sudo systemctl status netbox
sudo systemctl status netbox-rq
sudo systemctl status nginx
sudo systemctl status postgresql-15
sudo systemctl status redis

# Start any stopped services
sudo systemctl start netbox netbox-rq nginx
```

**Step 3 - Check firewall:**

```bash
# Check firewall status
sudo firewall-cmd --list-all

# Allow HTTP traffic
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# For HTTPS (if configured)
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

**Step 4 - Test from remote host:**

```bash
# From your workstation/laptop
curl -I http://netbox-server-ip

# Or use browser
firefox http://netbox-server-ip
```

---

### Problem: Firewall blocking connections

**Error message (from remote host):**
```
curl: (7) Failed to connect to 10.0.10.177 port 80: No route to host
```

**Solution:**

```bash
# Check current firewall rules
sudo firewall-cmd --list-all

# Allow HTTP (port 80)
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# Verify rule was added
sudo firewall-cmd --list-services

# Expected output should include: http
```

**For HTTPS (port 443):**

```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

**Custom port:**

```bash
# If using non-standard port (e.g., 8080)
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

---

### Problem: Nginx 502 Bad Gateway

**Error message (in browser):**
```
502 Bad Gateway
nginx/1.20.1
```

**Cause:** Nginx cannot communicate with NetBox (Gunicorn) backend.

**Diagnostic steps:**

```bash
# Check if NetBox service is running
sudo systemctl status netbox

# Check if Gunicorn workers are listening
sudo ss -tulpn | grep 8001

# Expected output:
# tcp   LISTEN 0  128   127.0.0.1:8001   *:*   users:(("gunicorn",pid=...))

# Check recent NetBox logs
sudo journalctl -u netbox -n 50 --no-pager
```

**Solution:**

```bash
# Restart NetBox service
sudo systemctl restart netbox

# Wait 10 seconds for workers to start
sleep 10

# Verify workers are running
sudo systemctl status netbox

# Check Nginx can reach backend
curl -I http://127.0.0.1:8001

# Reload Nginx
sudo systemctl reload nginx
```

---

### Problem: SSL certificate errors

**Error message (in browser):**
```
NET::ERR_CERT_AUTHORITY_INVALID
Your connection is not private
```

**Cause:** Using self-signed certificate not trusted by browser.

**Solution A - Accept certificate (testing only):**

In browser, click "Advanced" → "Proceed to site (unsafe)"

**Solution B - Install trusted certificate:**

See [Configuration Reference - SSL/TLS](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference#ssltls-configuration) for configuring SSL with proper certificates.

**Solution C - Disable HTTPS (testing only):**

```bash
# Edit Nginx configuration
sudo vi /etc/nginx/conf.d/netbox.conf

# Change:
# listen 443 ssl;
# To:
# listen 80;

# Comment out SSL directives
# #ssl_certificate /path/to/cert;
# #ssl_certificate_key /path/to/key;

# Test and reload
sudo nginx -t && sudo systemctl reload nginx
```

---

### Problem: ALLOWED_HOSTS configuration

**Error message (in NetBox logs):**
```
DisallowedHost at /
Invalid HTTP_HOST header: '10.0.10.177'. You may need to add '10.0.10.177' to ALLOWED_HOSTS.
```

**Cause:** Trying to access NetBox via hostname/IP not in `ALLOWED_HOSTS` list.

**Solution:**

```bash
# Check current ALLOWED_HOSTS
sudo grep "ALLOWED_HOSTS" /opt/netbox/netbox/netbox/configuration.py

# Edit configuration
sudo vi /opt/netbox/netbox/netbox/configuration.py

# Add missing hostname/IP to list:
ALLOWED_HOSTS = [
    '*',  # Wildcard (insecure, but convenient for testing)
    '10.0.10.177',  # Add your specific IP
    'netbox.example.com',  # Add your hostname
    'localhost',
    '127.0.0.1',
]

# Restart NetBox
sudo systemctl restart netbox netbox-rq
```

**Best practice:**

The installer automatically detects and adds hostnames/IPs during installation. If you change your hostname or IP address after installation, update `ALLOWED_HOSTS` manually.

---

## Update Issues

### Problem: Version detection failures

**Error message:**
```
[ERROR] Could not detect installed NetBox version
[ERROR] NetBox does not appear to be installed
```

**Cause:** `/opt/netbox/netbox/release.yaml` not found or corrupted.

**Solution A - Verify NetBox installation:**

```bash
# Check if NetBox is installed
ls -la /opt/netbox/

# Check for release.yaml
cat /opt/netbox/netbox/release.yaml

# Should show:
# version: "4.4.9"
```

**Solution B - Manually create release.yaml:**

```bash
# If file is missing, recreate it
sudo -u netbox tee /opt/netbox/netbox/release.yaml <<EOF
version: "4.4.9"
EOF

# Retry update
sudo ./netbox-installer.sh update
```

---

### Problem: Migration errors

**Error message:**
```
django.db.migrations.exceptions.InconsistentMigrationHistory: Migration admin.0001_initial is applied before its dependency
```

**Cause:** Database migration state inconsistent with NetBox version.

**Solution A - Check migration status:**

```bash
# List applied migrations
sudo -u netbox /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py showmigrations

# Check for unapplied migrations
sudo -u netbox /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py migrate --check
```

**Solution B - Force migration (⚠️ Use with caution):**

```bash
# Fake the problematic migration
sudo -u netbox /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py migrate --fake admin 0001_initial

# Run normal migrations
sudo -u netbox /opt/netbox/venv/bin/python /opt/netbox/netbox/manage.py migrate
```

**Solution C - Rollback to previous version:**

If migrations are severely broken, rollback to previous version:

```bash
# List available backups
sudo ./netbox-installer.sh list-backups

# Rollback to pre-update backup
sudo ./netbox-installer.sh rollback -b backup-20260110-040544-pre-update
```

---

### Problem: Dependency conflicts

**Error message:**
```
ERROR: pip's dependency resolver does not currently take into account all the packages that are installed.
```

**Cause:** Python package dependencies incompatible between versions.

**Solution - Force reinstall dependencies:**

The installer automatically uses `--force-reinstall` flag during updates (Fix #51), but if you encounter issues:

```bash
# Manually reinstall Python packages
sudo -u netbox /opt/netbox/venv/bin/pip install --upgrade --force-reinstall \
  --no-index --find-links=/opt/netbox/wheels \
  -r /opt/netbox/requirements.txt

# Restart services
sudo systemctl restart netbox netbox-rq
```

---

### Problem: Configuration not preserved

**Symptoms:**
- After update, NetBox shows default settings
- Custom configuration lost
- SECRET_KEY changed (all sessions invalid)

**Cause:** Configuration file not backed up or restored during update.

**Solution:**

The installer automatically preserves configuration (Fix #34), but if lost:

```bash
# Restore from pre-update backup
sudo ./netbox-installer.sh rollback -b backup-20260110-040544-pre-update

# Or manually restore configuration
sudo cp /var/backup/netbox-offline-installer/backup-20260110-040544-pre-update/config/configuration.py \
  /opt/netbox/netbox/netbox/configuration.py

# Fix ownership
sudo chown netbox:netbox /opt/netbox/netbox/netbox/configuration.py

# Restart services
sudo systemctl restart netbox netbox-rq
```

---

### Problem: Service restart failures

**Error message:**
```
[ERROR] Failed to restart netbox service
[ERROR] See 'systemctl status netbox' for details
```

**Solution:**

```bash
# Check service status
sudo systemctl status netbox

# Check for errors in logs
sudo journalctl -u netbox -n 50 --no-pager

# Common issues:
# 1. Configuration syntax error - see "NetBox service won't start" section
# 2. Database connection issue - see "Database connection refused" section
# 3. Permission issue - see "Permission denied errors" section

# After fixing, restart manually
sudo systemctl restart netbox netbox-rq nginx
```

---

## Backup/Restore Issues

### Problem: Database backup failures

**Error message:**
```
[ERROR] pg_dump: error: connection to server failed: FATAL: Ident authentication failed for user "netbox"
```

**Cause:** PostgreSQL authentication method mismatch (installer uses password auth, but ident configured).

**Solution:**

The installer automatically handles this (Fix #47), but if you see errors:

```bash
# Check pg_hba.conf authentication methods
sudo grep "netbox" /var/lib/pgsql/15/data/pg_hba.conf

# Should show:
# host    netbox    netbox    127.0.0.1/32    md5

# If showing "ident", change to "md5"
sudo vi /var/lib/pgsql/15/data/pg_hba.conf

# Reload PostgreSQL
sudo systemctl reload postgresql-15

# Retry backup
sudo ./netbox-installer.sh backup -m
```

---

### Problem: Permission denied on /var/backup

**Error message:**
```
[ERROR] Permission denied: '/var/backup/netbox-offline-installer/backup-20260110-040247-manual/database.sql'
```

**Cause:** Backup directory permissions incorrect.

**Solution:**

The installer automatically fixes this (Fix #46), but if you see errors:

```bash
# Fix /var/backup permissions
sudo chmod 755 /var/backup

# Fix backup directory ownership
sudo chown -R netbox:netbox /var/backup/netbox-offline-installer/

# Retry backup
sudo ./netbox-installer.sh backup -m
```

---

### Problem: Insufficient disk space

**Error message:**
```
[ERROR] Insufficient disk space for backup
[ERROR] Required: 2.5GB, Available: 1.2GB
```

**Solution:**

```bash
# Check disk space
df -h /var/backup

# Clean up old backups
sudo ./netbox-installer.sh list-backups

# Delete old backups manually (be careful!)
sudo rm -rf /var/backup/netbox-offline-installer/backup-YYYYMMDD-HHMMSS-*

# Or clean up system logs
sudo journalctl --vacuum-size=100M
sudo dnf clean all
```

---

### Problem: Corrupted backups

**Symptoms:**
- Restoration fails with "unexpected end of file"
- Database restore shows "invalid compressed data"
- Tarball extraction errors

**Diagnostic steps:**

```bash
# Test backup integrity
cd /var/backup/netbox-offline-installer/

# Test database backup
gunzip -t backup-*/database/database.sql.gz

# Test installation tarball
tar -tzf backup-*/netbox-installation.tar.gz > /dev/null

# If errors appear, backup is corrupted
```

**Solution:**

Corrupted backups cannot be recovered. Use an earlier backup:

```bash
# List all backups
sudo ./netbox-installer.sh list-backups

# Try restoring from older backup
sudo ./netbox-installer.sh rollback -b backup-20260109-194043-pre-rollback
```

**Prevention:**

- Always verify backups after creation
- Store backups on separate storage (not same disk as NetBox)
- Use RAID or redundant storage for backup directory

---

### Problem: Restoration failures

**Error message:**
```
[ERROR] Database restoration failed
[ERROR] Target database must be empty
```

**Cause:** Target database contains data from current installation.

**Solution:**

The installer automatically handles this during rollback, but for manual restoration:

```bash
# Drop and recreate database
sudo -u postgres psql -c "DROP DATABASE netbox;"
sudo -u postgres psql -c "CREATE DATABASE netbox OWNER netbox;"

# Restore from backup
cd /var/backup/netbox-offline-installer/backup-20260110-040544-pre-update/database/
gunzip -c database.sql.gz | sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox

# Restart services
sudo systemctl restart netbox netbox-rq
```

---

## Log Analysis

### Log File Location

**Main installer log:**
```
/var/log/netbox-offline-installer.log
```

**NetBox application logs:**
```
/opt/netbox/netbox/netbox.log
```

**System logs (systemd):**
```bash
# NetBox service logs
sudo journalctl -u netbox -n 100 --no-pager

# Nginx logs
sudo journalctl -u nginx -n 100 --no-pager

# PostgreSQL logs
sudo journalctl -u postgresql-15 -n 100 --no-pager
```

### Syslog Format

The installer uses syslog format for all log messages:

```
Jan 11 04:16:52 rh8netboxtest netbox-installer[12345]: [INFO] Starting NetBox installation
```

**Format breakdown:**
- `Jan 11 04:16:52` - Timestamp
- `rh8netboxtest` - Hostname
- `netbox-installer[12345]` - Process name and PID
- `[INFO]` - Log level
- `Starting NetBox installation` - Message

### Log Levels

| Level | Description | When to use |
|-------|-------------|-------------|
| **DEBUG** | Detailed diagnostic information | Development, troubleshooting |
| **INFO** | General informational messages | Normal operation |
| **WARN** | Warning messages (non-critical) | Potential issues |
| **ERROR** | Error messages (operation failed) | Failures that require attention |
| **SUCCESS** | Operation completed successfully | Confirmation messages |

### Enable Debug Logging

```bash
# Set log level to DEBUG
export LOG_LEVEL="DEBUG"

# Run installer with debug logging
sudo -E ./netbox-installer.sh install

# Or edit configuration file
vi config/install.conf
# Set: LOG_LEVEL="DEBUG"
```

### Common Error Patterns

**Pattern 1: Permission denied**
```
[ERROR] Permission denied: '/opt/netbox/netbox/media/'
```
→ See [Permission denied errors](#problem-permission-denied-errors)

**Pattern 2: Module not found**
```
ModuleNotFoundError: No module named 'django'
```
→ See [NetBox service won't start](#problem-netbox-service-wont-start)

**Pattern 3: Database connection refused**
```
django.db.utils.OperationalError: could not connect to server
```
→ See [Database creation errors](#problem-database-creation-errors)

**Pattern 4: SELinux denial**
```
type=AVC msg=audit(1641916800.123:456): avc:  denied  { read } for pid=12345 comm="nginx"
```
→ See [SELinux denials](#problem-selinux-denials)

---

## System Diagnostics

### Service Status Checks

```bash
# Check all NetBox-related services
sudo systemctl status netbox netbox-rq nginx postgresql-15 redis

# Check if services are enabled (start on boot)
sudo systemctl is-enabled netbox netbox-rq nginx postgresql-15 redis

# Start all services
sudo systemctl start netbox netbox-rq nginx postgresql-15 redis

# Stop all services
sudo systemctl stop netbox netbox-rq nginx

# Restart all services
sudo systemctl restart netbox netbox-rq nginx
```

### Log Inspection

```bash
# Recent logs from NetBox service
sudo journalctl -u netbox -n 50 --no-pager

# Follow logs in real-time
sudo journalctl -u netbox -f

# Logs from specific time
sudo journalctl -u netbox --since "2026-01-11 04:00:00" --until "2026-01-11 05:00:00"

# All logs from today
sudo journalctl -u netbox --since today

# Show errors only
sudo journalctl -u netbox -p err --no-pager
```

### SELinux Audit Logs

```bash
# Search for recent denials
sudo ausearch -m avc -ts recent

# Search for denials related to NetBox
sudo ausearch -m avc -ts today | grep netbox

# Analyze denials and suggest fixes
sudo ausearch -m avc -ts recent | audit2why

# Generate SELinux policy module from denials
sudo ausearch -m avc -ts recent | audit2allow -M netbox-custom

# Install custom policy module (if recommended by audit2allow)
sudo semodule -i netbox-custom.pp
```

### Network Connectivity Tests

```bash
# Check listening ports
sudo ss -tulpn | grep -E '(80|443|8001|5432|6379)'

# Expected output:
# tcp   LISTEN 0  128   0.0.0.0:80      *:*    users:(("nginx",...))
# tcp   LISTEN 0  128   127.0.0.1:8001  *:*    users:(("gunicorn",...))
# tcp   LISTEN 0  128   127.0.0.1:5432  *:*    users:(("postgres",...))
# tcp   LISTEN 0  128   127.0.0.1:6379  *:*    users:(("redis-server",...))

# Test HTTP locally
curl -I http://localhost

# Test from remote host (from your workstation)
curl -I http://netbox-server-ip

# Test PostgreSQL connection
sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox -c "SELECT version();"

# Test Redis connection
redis-cli ping
# Expected: PONG
```

### Disk Space Checks

```bash
# Check overall disk usage
df -h

# Check NetBox installation size
sudo du -sh /opt/netbox/

# Check backup directory size
sudo du -sh /var/backup/netbox-offline-installer/

# Check log file size
sudo du -sh /var/log/netbox-offline-installer.log

# Find largest files in /var
sudo du -ah /var | sort -rh | head -n 20
```

### Memory Usage

```bash
# Check overall memory usage
free -h

# Check NetBox process memory
ps aux | grep -E '(gunicorn|netbox)' | grep -v grep

# Top memory-consuming processes
top -o %MEM
```

### Process Management

```bash
# List all NetBox processes
ps aux | grep netbox | grep -v grep

# Kill stuck Gunicorn workers (if needed)
sudo pkill -f gunicorn

# Restart NetBox service (will spawn new workers)
sudo systemctl restart netbox
```

---

## Related Documentation

- **[Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide)** - Initial installation procedures
- **[Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference)** - All configuration options
- **[Update and Rollback](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-Update-and-Rollback)** - Version management
- **[Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Backup-and-Restore)** - Data protection
- **[Security Hardening](/kismetgerald/netbox-offline-installer/wiki/05-%E2%80%90-Security-Hardening)** - SELinux and FAPolicyD troubleshooting
- **[Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System)** - Detailed logging documentation

---

**Need help?** Open an issue on [GitHub](https://github.com/kismetgerald/netbox-offline-installer/issues).
