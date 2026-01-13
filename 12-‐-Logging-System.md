# 12 - Logging System

The NetBox Offline Installer implements a comprehensive logging system that captures all installation, update, and maintenance activities. This page explains the log format, log levels, file locations, and how to use logs for troubleshooting.

## Table of Contents

1. [Overview](#overview)
2. [Log Format](#log-format)
3. [Log Levels](#log-levels)
4. [Log File Location](#log-file-location)
5. [Console Output](#console-output)
6. [Log Rotation](#log-rotation)
7. [Log Sanitization](#log-sanitization)
8. [Debugging](#debugging)
9. [Common Log Patterns](#common-log-patterns)
10. [Log Analysis Examples](#log-analysis-examples)

---

## Overview

The logging system provides:

- **Syslog-compliant format** for integration with centralized logging systems
- **Multiple log levels** for filtering diagnostic information
- **Password sanitization** to prevent credential exposure
- **Real-time console output** with color-coded severity levels
- **Automatic log rotation** to prevent disk space exhaustion
- **Structured timestamps** for chronological analysis

**What is logging?**
Logging is the process of recording what the installer does during installation, updates, and other operations. It creates a text file with timestamped entries showing every action taken, errors encountered, and decisions made.

**Why is logging important?**
- **Troubleshooting**: When something goes wrong, logs tell you exactly what happened and when
- **Auditing**: Logs prove what actions were taken and by whom (important for security compliance)
- **Debugging**: Developers can enable verbose logging to diagnose complex issues
- **Change tracking**: Logs document all configuration changes for future reference

---

## Log Format

### Syslog-Compliant Format

All log entries follow the standard syslog format used by Linux systems:

```
<timestamp> <hostname> <program>[<pid>]: <level> <message>
```

**Format components:**

| Component | Description | Example |
|-----------|-------------|---------|
| **timestamp** | ISO 8601 format with timezone | `2026-01-11T04:16:52-05:00` |
| **hostname** | Short hostname of the system | `rh9netbox` |
| **program** | Script name | `netbox-installer` |
| **pid** | Process ID | `12345` |
| **level** | Log severity level | `INFO`, `WARN`, `ERROR` |
| **message** | Human-readable log message | `Starting NetBox installation` |

### Example Log Entries

```
2026-01-11T04:16:52-05:00 rh9netbox netbox-installer[12345]: INFO Starting NetBox installation
2026-01-11T04:17:15-05:00 rh9netbox netbox-installer[12345]: INFO Python version validated: 3.11.10 matches target 3.11
2026-01-11T04:20:33-05:00 rh9netbox netbox-installer[12345]: WARN PostgreSQL service not running, attempting to start
2026-01-11T04:25:48-05:00 rh9netbox netbox-installer[12345]: INFO All 202 database migrations applied successfully
2026-01-11T04:30:12-05:00 rh9netbox netbox-installer[12345]: ERROR Service failed to start: netbox.service
```

### Timestamp Format (ISO 8601)

**Format:** `YYYY-MM-DDTHH:MM:SS±HH:MM`

**Components:**
- `YYYY-MM-DD` - Date (year, month, day)
- `T` - Separator between date and time
- `HH:MM:SS` - Time (hour, minute, second)
- `±HH:MM` - Timezone offset from UTC

**Example:** `2026-01-11T04:16:52-05:00`
- Date: January 11, 2026
- Time: 4:16:52 AM
- Timezone: UTC-5 (Eastern Standard Time)

**Why ISO 8601?**
- Unambiguous across timezones
- Sortable (chronological order when sorted alphabetically)
- Machine-readable for automated analysis
- International standard

---

## Log Levels

The installer uses four log levels to categorize message severity:

### Log Level Definitions

| Level | Priority | Purpose | When Used |
|-------|----------|---------|-----------|
| **DEBUG** | 0 (lowest) | Detailed diagnostic information | Function entry/exit, variable values, command execution details |
| **INFO** | 1 | General informational messages | Normal operation progress, successful completions |
| **WARN** | 2 | Warning messages (non-fatal) | Recoverable errors, deprecated features, suboptimal conditions |
| **ERROR** | 3 (highest) | Error messages (failures) | Installation failures, service start failures, unrecoverable errors |

**Note:** There's also a **SUCCESS** pseudo-level that behaves like INFO but uses green color for console output.

### Log Level Filtering

The `LOG_LEVEL` environment variable controls which messages appear in logs and console output.

**Priority filtering:**
- `LOG_LEVEL=DEBUG` - Shows all messages (DEBUG, INFO, WARN, ERROR)
- `LOG_LEVEL=INFO` - Shows INFO, WARN, ERROR (hides DEBUG)
- `LOG_LEVEL=WARN` - Shows WARN, ERROR (hides DEBUG, INFO)
- `LOG_LEVEL=ERROR` - Shows only ERROR messages

**Default log level:** `INFO` (recommended for normal installations)

### When to Use Each Level

#### DEBUG Level
Use for detailed troubleshooting when investigating issues:

```bash
LOG_LEVEL=DEBUG ./netbox-installer.sh install
```

**Example DEBUG messages:**
```
DEBUG Entering function: install_python_packages
DEBUG Command: /opt/netbox/venv/bin/pip install --upgrade --no-index --find-links=/tmp/netbox-offline-rhel9-v4.4.9/packages/wheels -r requirements.txt
DEBUG Exiting function: install_python_packages (success)
```

#### INFO Level
Default level for normal operation tracking:

**Example INFO messages:**
```
INFO Installing Python packages from offline wheels
INFO Setting File Permissions (NetBox Installation)
INFO All services started successfully
```

#### WARN Level
Non-fatal issues that don't stop installation but need attention:

**Example WARN messages:**
```
WARN PostgreSQL service not running, attempting to start
WARN Configuration file already exists, preserving existing values
WARN Backup retention policy exceeded, deleting oldest backup
```

#### ERROR Level
Critical failures that prevent operation from completing:

**Example ERROR messages:**
```
ERROR Failed to download RPM packages
ERROR Database migration failed with exit code 1
ERROR Service failed to start: netbox.service
```

---

## Log File Location

### Default Location

```
/var/log/netbox-offline-installer.log
```

**Why this location?**
- Standard Linux log directory (`/var/log/`)
- Persistent across reboots
- Accessible to system administrators
- Compatible with centralized logging tools (rsyslog, syslog-ng)

### File Permissions

```
-rw-r----- 1 root root 2.4M Jan 11 04:30 /var/log/netbox-offline-installer.log
```

**Permissions:** `640` (Owner: read/write, Group: read, Others: none)

**Security benefits:**
- Only root can write to log file (prevents tampering)
- Root group can read logs (allows auditing)
- Other users cannot access logs (protects sensitive info)

### Custom Log Location

You can specify a different log file location using the `LOG_FILE` environment variable:

```bash
LOG_FILE="/root/netbox-install.log" ./netbox-installer.sh install
```

**Use cases for custom location:**
- Testing environments (write to `/tmp/`)
- Per-installation logs (write to package directory)
- Compliance requirements (write to audited storage)

**Example - Development logging:**
```bash
# Write logs to package directory for easy access
LOG_FILE="./netbox-install.log" ./netbox-installer.sh build
```

### Automatic Directory Creation

If the log directory doesn't exist, the installer creates it automatically:

```bash
mkdir -p /var/log  # Creates parent directories if needed
touch /var/log/netbox-offline-installer.log
chmod 640 /var/log/netbox-offline-installer.log
```

---

## Console Output

The installer provides real-time feedback on the console with color-coded log levels and human-readable timestamps.

### Color-Coded Log Levels

Console output uses ANSI color codes to highlight severity:

| Level | Color | ANSI Code | Example |
|-------|-------|-----------|---------|
| **DEBUG** | White | `\033[0;37m` | <span style="color: white;">[DEBUG] Entering function: install_python_packages</span> |
| **INFO** | Cyan (Light Blue) | `\033[0;36m` | <span style="color: cyan;">[INFO] Installing Python packages from offline wheels</span> |
| **SUCCESS** | Green | `\033[0;32m` | <span style="color: green;">[SUCCESS] Installation completed successfully</span> |
| **WARN** | Bright Yellow | `\033[1;33m` | <span style="color: yellow;">[WARN] PostgreSQL service not running, attempting to start</span> |
| **ERROR** | Red | `\033[0;31m` | <span style="color: red;">[ERROR] Service failed to start: netbox.service</span> |

**Why color coding?**
- **Quick visual scanning**: Errors stand out immediately
- **Reduced cognitive load**: No need to read log level prefix
- **Industry standard**: Matches logging conventions in other tools

### Console Timestamp Format

Console output uses a simpler timestamp format for readability:

```
[INFO] [2026-01-11 04:16:52] Starting NetBox installation
```

**Format:** `YYYY-MM-DD HH:MM:SS` (no timezone, no milliseconds)

**Why different from log file?**
- Easier to read at a glance
- Less screen clutter
- Local timezone assumed for interactive use

### Real-Time Progress Feedback

During long-running operations, the installer provides progress updates:

**Permission setting (example):**
```
[INFO] [2026-01-11 04:36:09] Setting File Permissions (NetBox Installation)
[INFO] [2026-01-11 04:36:15] Setting ownership: netbox:netbox
[INFO] [2026-01-11 04:36:16] Setting directory permissions (755)...
[INFO] [2026-01-11 04:36:18]   Processed 100 directories...
[INFO] [2026-01-11 04:36:22]   Processed 200 directories...
[INFO] [2026-01-11 04:36:27]   Processed 300 directories...
[INFO] [2026-01-11 04:40:51]   Total: 4,897 directories processed
[INFO] [2026-01-11 04:40:52] Setting file permissions (640)...
[INFO] [2026-01-11 04:41:05]   Processed 1000 files...
[INFO] [2026-01-11 04:41:23]   Processed 2000 files...
[INFO] [2026-01-11 04:46:15]   Total: 34,128 files processed
```

**Database migrations (example):**
```
[INFO] [2026-01-11 04:30:15] Running database migrations...
Operations to perform:
  Apply all migrations: admin, auth, circuits, contenttypes, dcim, extras, ipam, sessions, tenancy, users, virtualization, wireless
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  ...
  Applying virtualization.0037_vminterface_bridge... OK
[INFO] [2026-01-11 04:35:28] All 202 database migrations applied successfully
```

### Component Context Labels

When multiple operations set permissions (or perform similar tasks), context labels clarify which component is being processed:

```
[INFO] Setting File Permissions (NetBox Installation)
[INFO] Setting File Permissions (Security Hardening)
[INFO] Setting File Permissions (NetBox Update)
[INFO] Setting File Permissions (Rollback Restoration)
```

**Without context labels (confusing):**
```
[INFO] Setting File Permissions
[INFO] Setting File Permissions  ← Which component is this?
```

**With context labels (clear):**
```
[INFO] Setting File Permissions (NetBox Installation)
[INFO] Setting File Permissions (Security Hardening)  ← Now we know!
```

---

## Log Rotation

To prevent the log file from consuming excessive disk space, the installer integrates with Linux's `logrotate` utility.

### What is Log Rotation?

**Log rotation** is the process of:
1. **Archiving** the current log file
2. **Compressing** old logs to save space
3. **Deleting** very old logs based on retention policy
4. **Creating** a new empty log file

**Example:**
```
/var/log/netbox-offline-installer.log          ← Current log (active)
/var/log/netbox-offline-installer.log.1        ← Yesterday's log (uncompressed)
/var/log/netbox-offline-installer.log.2.gz     ← 2 days ago (compressed)
/var/log/netbox-offline-installer.log.3.gz     ← 3 days ago (compressed)
```

### Recommended Logrotate Configuration

Create the file `/etc/logrotate.d/netbox-offline-installer`:

```bash
/var/log/netbox-offline-installer.log {
    # Rotate daily
    daily

    # Keep 30 days of logs
    rotate 30

    # Compress old logs with gzip
    compress

    # Delay compression until next rotation (keep yesterday's log uncompressed)
    delaycompress

    # Don't error if log file is missing
    missingok

    # Don't rotate if log is empty
    notifempty

    # Create new log file with specific permissions after rotation
    create 0640 root root

    # Run after rotation to ensure logging continues
    postrotate
        # Reload rsyslog if using remote logging
        /usr/bin/systemctl reload rsyslog > /dev/null 2>&1 || true
    endscript
}
```

### Configuration Explanation

| Directive | Purpose | Example |
|-----------|---------|---------|
| `daily` | Rotate logs every day | Runs at midnight via cron |
| `rotate 30` | Keep 30 rotated logs | Deletes logs older than 30 days |
| `compress` | Compress old logs | Uses gzip by default |
| `delaycompress` | Keep yesterday's log uncompressed | Easier to read recent logs |
| `missingok` | Don't error if log missing | Prevents logrotate errors |
| `notifempty` | Skip rotation if log empty | Saves disk I/O |
| `create 0640 root root` | Recreate log with permissions | Ensures security |

### Manual Log Rotation

To test logrotate configuration:

```bash
# Test configuration syntax
sudo logrotate -d /etc/logrotate.d/netbox-offline-installer

# Force immediate rotation (testing)
sudo logrotate -f /etc/logrotate.d/netbox-offline-installer
```

### Log Size Monitoring

The installer checks log file size and warns if it exceeds 10MB:

```bash
# Check current log size
ls -lh /var/log/netbox-offline-installer.log

# Output:
-rw-r----- 1 root root 2.4M Jan 11 04:30 /var/log/netbox-offline-installer.log
```

**Threshold:** 10MB (10,485,760 bytes)

**What happens when exceeded:**
- Installer logs a warning message
- Recommends enabling log rotation
- Continues operation normally

### Disk Space Considerations

**Typical log sizes:**
- Fresh installation: ~500KB - 2MB
- Update operation: ~200KB - 500KB
- Debug-level installation: ~5MB - 15MB

**Monthly accumulation (estimated):**
- Daily installations: ~60MB/month (30 installs × 2MB)
- Weekly updates: ~2MB/month (4 updates × 500KB)

**Recommendation:** Keep at least 1GB free in `/var/log` partition for log rotation.

---

## Log Sanitization

The logging system automatically sanitizes sensitive information to prevent credential exposure in log files.

### What is Log Sanitization?

**Log sanitization** is the process of removing or masking sensitive data (passwords, API tokens, secret keys) before writing log entries.

**Why is this important?**
- Log files may be readable by multiple administrators
- Logs might be sent to centralized logging servers
- Compliance requirements (PCI-DSS, HIPAA) mandate credential protection
- Prevents accidental credential leakage

### Sanitized Patterns

The installer automatically redacts the following patterns:

#### 1. Password Parameters

**Pattern:** `password=<value>`, `passwd=<value>`, `pwd=<value>`

**Before sanitization:**
```
Command: psql -U netbox -d netbox --password=MySecretP@ssw0rd
```

**After sanitization:**
```
Command: psql -U netbox -d netbox --password=***REDACTED***
```

#### 2. Environment Variables

**Pattern:** `PASSWORD:<value>`, `PASSWD:<value>`, `PWD:<value>`

**Before sanitization:**
```
DJANGO_SUPERUSER_PASSWORD:MyAdminP@ssw0rd
```

**After sanitization:**
```
DJANGO_SUPERUSER_PASSWORD:***REDACTED***
```

#### 3. Command-Line Flags

**Pattern:** `--password <value>`, `--password=<value>`

**Before sanitization:**
```
pg_dump --username=netbox --password MyDBP@ssw0rd netbox
```

**After sanitization:**
```
pg_dump --username=netbox --password=***REDACTED*** netbox
```

#### 4. Django SECRET_KEY

**Pattern:** `SECRET_KEY = '<value>'`, `secret_key = '<value>'`

**Before sanitization:**
```
SECRET_KEY = 'django-insecure-abc123xyz789!@#$%^&*()'
```

**After sanitization:**
```
SECRET_KEY=***REDACTED***
```

#### 5. Database Connection Strings

**Pattern:** `postgresql://user:password@host/database`

**Before sanitization:**
```
DATABASE_URL=postgresql://netbox:P@ssw0rd123@localhost/netbox
```

**After sanitization:**
```
DATABASE_URL=postgresql://netbox:***REDACTED***@localhost/netbox
```

### Manual Password Masking

When entering passwords interactively, the installer displays asterisks instead of characters:

```bash
Enter NetBox superuser password: ************
Confirm password: ************
```

**Implementation:**
```bash
# Read password character by character
while IFS= read -r -s -n1 char; do
    if [[ $char == $'\0' ]]; then
        break
    elif [[ $char == $'\177' ]]; then  # Backspace
        if [[ ${#password} -gt 0 ]]; then
            password="${password%?}"
            echo -ne '\b \b'  # Erase asterisk from console
        fi
    else
        password+="$char"
        echo -n '*'  # Print asterisk
    fi
done
```

### Limitations of Sanitization

**What is NOT sanitized:**
- Passwords in configuration files (`/opt/netbox/netbox/netbox/configuration.py`)
- Database dumps (contain encrypted password hashes)
- Backups (contain full configuration files)

**Why?**
- Configuration files are protected by file permissions (600 - root only)
- Backups are meant for restoration and must contain real values
- Administrators need access to actual configuration for troubleshooting

**Best practices:**
- Restrict log file access (`chmod 640 /var/log/netbox-offline-installer.log`)
- Don't share full logs publicly (use redacted excerpts)
- Rotate logs regularly to limit exposure window

---

## Debugging

When troubleshooting installation issues, enable debug logging for detailed diagnostic information.

### Enabling Debug Logging

**Method 1: Environment variable**
```bash
LOG_LEVEL=DEBUG ./netbox-installer.sh install
```

**Method 2: Export for session**
```bash
export LOG_LEVEL=DEBUG
./netbox-installer.sh install
./netbox-installer.sh update
```

**Method 3: Configuration file**
```bash
# Add to config/install.conf
LOG_LEVEL="DEBUG"

./netbox-installer.sh install -c config/install.conf
```

### Debug Output Examples

#### Function Entry/Exit Logging

```
DEBUG [2026-01-11 04:16:52] Entering function: install_python_packages
DEBUG [2026-01-11 04:16:53] Command: /opt/netbox/venv/bin/pip install --upgrade --force-reinstall --no-index --find-links=/tmp/netbox-offline-rhel9-v4.4.9/packages/wheels -r requirements.txt
DEBUG [2026-01-11 04:18:07] Command succeeded
DEBUG [2026-01-11 04:18:07] Exiting function: install_python_packages (success)
```

#### Variable Value Inspection

```
DEBUG [2026-01-11 04:16:45] Python version detection started
DEBUG [2026-01-11 04:16:45] Manifest Python version: 3.11
DEBUG [2026-01-11 04:16:45] System Python version: 3.11.10
DEBUG [2026-01-11 04:16:45] Version match: yes
```

#### Conditional Logic Debugging

```
DEBUG [2026-01-11 04:25:30] Checking PostgreSQL service status
DEBUG [2026-01-11 04:25:30] Service postgresql-15 is active: yes
DEBUG [2026-01-11 04:25:30] Skipping service start (already running)
```

### Debug Logging Best Practices

**When to enable DEBUG:**
- Installation fails with unclear error messages
- Services start but web interface doesn't work
- Update or rollback operations behave unexpectedly
- Investigating performance issues

**When NOT to enable DEBUG:**
- Production installations (generates large logs)
- Automated deployments (slows down operations)
- Systems with limited disk space

**Performance impact:**
- DEBUG logging increases installation time by ~5-10%
- Log file size increases by 3-5x (2MB → 10MB typical)
- More disk I/O during operation

### Verbose Output Examples

**Normal installation (INFO level):**
```
[INFO] [2026-01-11 04:16:52] Installing Python packages from offline wheels
[INFO] [2026-01-11 04:18:07] Python packages installed successfully (105 packages)
```

**Debug installation (DEBUG level):**
```
[DEBUG] [2026-01-11 04:16:52] Entering function: install_python_packages
[DEBUG] [2026-01-11 04:16:52] Wheels directory: /tmp/netbox-offline-rhel9-v4.4.9/packages/wheels
[DEBUG] [2026-01-11 04:16:52] Requirements file: /opt/netbox/requirements.txt
[DEBUG] [2026-01-11 04:16:53] Command: /opt/netbox/venv/bin/pip install --upgrade --force-reinstall --no-index --find-links=/tmp/netbox-offline-rhel9-v4.4.9/packages/wheels -r requirements.txt
[DEBUG] [2026-01-11 04:16:53] Pip install started
[DEBUG] [2026-01-11 04:17:12] Installing asgiref-3.8.1-py3-none-any.whl
[DEBUG] [2026-01-11 04:17:15] Installing Django-5.0.10-py3-none-any.whl
[DEBUG] [2026-01-11 04:17:18] Installing sqlparse-0.5.3-py3-none-any.whl
... (100+ more package installs)
[DEBUG] [2026-01-11 04:18:07] Pip install completed with exit code 0
[DEBUG] [2026-01-11 04:18:07] Command succeeded
[DEBUG] [2026-01-11 04:18:07] Exiting function: install_python_packages (success)
[INFO] [2026-01-11 04:18:07] Python packages installed successfully (105 packages)
```

### Combining Debug with Custom Log Location

Save debug output to a separate file for analysis:

```bash
LOG_LEVEL=DEBUG LOG_FILE="/tmp/netbox-debug.log" ./netbox-installer.sh install

# Analyze debug log
grep -i "error" /tmp/netbox-debug.log
grep -i "failed" /tmp/netbox-debug.log
tail -100 /tmp/netbox-debug.log  # Last 100 lines
```

---

## Common Log Patterns

Recognizing common log patterns helps diagnose issues quickly.

### Successful Installation Pattern

```
INFO ==========================================
INFO NetBox Offline Installer - Session Start
INFO Version: 0.0.1
INFO User: root
INFO Hostname: rh9netbox
INFO ==========================================
INFO Starting NetBox installation
INFO Pre-flight checks starting
INFO OS version validated: RHEL 9
INFO Package OS version validated: RHEL 9
INFO Installing system packages
INFO Python 3.11 installed successfully
INFO PostgreSQL 15 installed successfully
INFO Creating Python virtual environment
INFO Installing Python packages from offline wheels
INFO Python packages installed successfully (105 packages)
INFO Configuring PostgreSQL database
INFO Database created successfully: netbox
INFO Running database migrations...
INFO All 202 database migrations applied successfully
INFO Creating NetBox superuser
INFO Superuser created successfully
INFO Configuring Nginx reverse proxy
INFO Setting File Permissions (NetBox Installation)
INFO Setting File Permissions (Security Hardening)
SUCCESS Installation completed successfully
INFO Access NetBox at: http://10.0.10.177
INFO Access NetBox at: http://rh9netbox.example.com
```

**Key indicators:**
- Session start banner
- Pre-flight checks pass
- All packages install successfully
- Database migrations complete
- Services start successfully
- `SUCCESS` message at end
- Access URLs displayed

### Failed Installation Pattern

```
INFO Starting NetBox installation
INFO Pre-flight checks starting
ERROR Pre-flight check failed: Insufficient disk space
ERROR Required: 5GB, Available: 2GB
ERROR Installation aborted
```

**Key indicators:**
- `ERROR` messages before completion
- Specific failure reason stated
- Installation stops (no SUCCESS message)

### Service Startup Failure Pattern

```
INFO Starting NetBox services
INFO Starting service: netbox
ERROR Service failed to start: netbox.service
ERROR systemctl status netbox.service:
ERROR ● netbox.service - NetBox WSGI Service
ERROR    Loaded: loaded (/etc/systemd/system/netbox.service; enabled)
ERROR    Active: failed (Result: exit-code) since Fri 2026-01-11 04:30:12 EST
ERROR   Process: 12345 ExecStart=/opt/netbox/venv/bin/gunicorn ... (code=exited, status=1/FAILURE)
ERROR Main PID: 12345 (code=exited, status=1/FAILURE)
```

**Key indicators:**
- `ERROR Service failed to start`
- systemd status showing `failed` state
- Exit code in process information
- Main PID with failure status

### Database Migration Failure Pattern

```
INFO Running database migrations...
Operations to perform:
  Apply all migrations: admin, auth, circuits, contenttypes, dcim, extras, ipam, sessions, tenancy, users, virtualization, wireless
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying dcim.0001_initial... ERROR
ERROR django.db.utils.OperationalError: could not connect to server: Connection refused
ERROR Database migration failed with exit code 1
```

**Key indicators:**
- Migration starts successfully
- Fails partway through (not at beginning)
- Django error message with exception type
- Non-zero exit code

### Permission Denied Pattern

```
ERROR Cannot create log directory: /var/log
ERROR Permission denied
```

**Key indicators:**
- `Permission denied` in error message
- File or directory path specified
- Typically means not running as root

### Python Package Installation Failure Pattern

```
INFO Installing Python packages from offline wheels
DEBUG Command: /opt/netbox/venv/bin/pip install --upgrade --force-reinstall --no-index --find-links=/tmp/netbox-offline-rhel9-v4.4.9/packages/wheels -r requirements.txt
ERROR Could not find a version that satisfies the requirement Pillow==10.4.0
ERROR No matching distribution found for Pillow==10.4.0
ERROR Python package installation failed
```

**Key indicators:**
- `Could not find a version that satisfies`
- `No matching distribution found`
- Package name and version specified
- Indicates wheel file missing or wrong Python version

---

## Log Analysis Examples

Practical examples of using logs to diagnose and resolve issues.

### Example 1: Finding Error Messages

**Problem:** Installation failed but error wasn't visible on console.

**Solution:** Search log file for ERROR level messages.

```bash
# Show all ERROR messages
grep "ERROR" /var/log/netbox-offline-installer.log

# Example output:
2026-01-11T04:25:48-05:00 rh9netbox netbox-installer[12345]: ERROR Service failed to start: netbox.service
2026-01-11T04:25:49-05:00 rh9netbox netbox-installer[12345]: ERROR systemctl status netbox.service:
2026-01-11T04:25:49-05:00 rh9netbox netbox-installer[12345]: ERROR Main PID: 12345 (code=exited, status=1/FAILURE)
```

**Analysis:** Service failed to start with exit code 1. Check systemd journal for details.

### Example 2: Tracking Installation Progress

**Problem:** Installation seems to hang with no output. Is it still running?

**Solution:** Monitor log file in real-time.

```bash
# Follow log file as it grows (like 'tail -f')
tail -f /var/log/netbox-offline-installer.log

# Example output (updates in real-time):
2026-01-11T04:36:18-05:00 rh9netbox netbox-installer[12345]: INFO   Processed 100 directories...
2026-01-11T04:36:22-05:00 rh9netbox netbox-installer[12345]: INFO   Processed 200 directories...
2026-01-11T04:36:27-05:00 rh9netbox netbox-installer[12345]: INFO   Processed 300 directories...
```

**Analysis:** Installation is still running (processing file permissions).

### Example 3: Identifying When Installation Failed

**Problem:** Installation failed yesterday but I don't remember the exact time.

**Solution:** Search for session start/end markers.

```bash
# Find all installation sessions
grep "Session Start" /var/log/netbox-offline-installer.log

# Example output:
2026-01-10T03:52:15-05:00 rh9netbox netbox-installer[11111]: INFO NetBox Offline Installer - Session Start
2026-01-11T04:16:52-05:00 rh9netbox netbox-installer[12345]: INFO NetBox Offline Installer - Session Start

# Find which session failed
grep -A 5 "Session Start" /var/log/netbox-offline-installer.log | grep -B 5 "ERROR"

# Narrow down to specific session
grep "netbox-installer\[12345\]" /var/log/netbox-offline-installer.log | grep ERROR
```

**Analysis:** Process ID 12345 encountered errors at 04:25:48.

### Example 4: Debugging Python Version Mismatch

**Problem:** Update failed with "ImportError: cannot import name 'DefaultStrategyMissingError'".

**Solution:** Check Python version used during installation vs. update.

```bash
# Find Python version during installation
grep "Python version" /var/log/netbox-offline-installer.log | grep "validated"

# Example output:
2026-01-10T04:00:33-05:00 rh9netbox netbox-installer[11111]: INFO Python version validated: 3.11.10 matches target 3.11

# Find Python version during update
grep "Python version" /var/log/netbox-offline-installer.log | tail -5

# Example output:
2026-01-11T06:12:25-05:00 rh9netbox netbox-installer[13333]: INFO Python version validated: 3.12.1 matches target 3.12
```

**Analysis:** Installation used Python 3.11, update used Python 3.12 (mismatch causing ImportError).

### Example 5: Extracting Database Connection Details

**Problem:** Need to verify which database is being used (useful when debugging remote database issues).

**Solution:** Search for database configuration messages.

```bash
# Find database configuration
grep -i "database" /var/log/netbox-offline-installer.log | grep -E "host|port|name"

# Example output:
2026-01-11T04:20:18-05:00 rh9netbox netbox-installer[12345]: DEBUG Database host: 127.0.0.1
2026-01-11T04:20:18-05:00 rh9netbox netbox-installer[12345]: DEBUG Database port: 5432
2026-01-11T04:20:18-05:00 rh9netbox netbox-installer[12345]: DEBUG Database name: netbox
2026-01-11T04:20:18-05:00 rh9netbox netbox-installer[12345]: DEBUG Database user: netbox
```

**Analysis:** Using local PostgreSQL on default port 5432.

### Example 6: Timeline of Long-Running Operation

**Problem:** Permission setting took 10+ minutes. Which part was slowest?

**Solution:** Extract timestamps for permission-related messages.

```bash
# Find permission setting timeline
grep "Setting File Permissions\|Processed.*directories\|Processed.*files" /var/log/netbox-offline-installer.log

# Example output:
2026-01-11T04:36:09-05:00 rh9netbox netbox-installer[12345]: INFO Setting File Permissions (NetBox Installation)
2026-01-11T04:36:15-05:00 rh9netbox netbox-installer[12345]: INFO Setting ownership: netbox:netbox
2026-01-11T04:36:16-05:00 rh9netbox netbox-installer[12345]: INFO Setting directory permissions (755)...
2026-01-11T04:36:18-05:00 rh9netbox netbox-installer[12345]: INFO   Processed 100 directories...
2026-01-11T04:40:51-05:00 rh9netbox netbox-installer[12345]: INFO   Total: 4,897 directories processed
2026-01-11T04:40:52-05:00 rh9netbox netbox-installer[12345]: INFO Setting file permissions (640)...
2026-01-11T04:41:05-05:00 rh9netbox netbox-installer[12345]: INFO   Processed 1000 files...
2026-01-11T04:46:15-05:00 rh9netbox netbox-installer[12345]: INFO   Total: 34,128 files processed
```

**Analysis:**
- Directories: 04:36:16 → 04:40:51 (4 minutes 35 seconds for 4,897 directories)
- Files: 04:40:52 → 04:46:15 (5 minutes 23 seconds for 34,128 files)
- Total: ~10 minutes for permission setting

### Example 7: Comparing Installation Times

**Problem:** Current installation seems slower than previous ones. How much slower?

**Solution:** Calculate duration between session start and completion.

```bash
# Extract session start/end times
grep -E "Session Start|Installation completed successfully" /var/log/netbox-offline-installer.log

# Example output:
2026-01-10T03:52:15-05:00 rh9netbox netbox-installer[11111]: INFO Session Start
2026-01-10T04:12:27-05:00 rh9netbox netbox-installer[11111]: SUCCESS Installation completed successfully
2026-01-11T04:16:52-05:00 rh9netbox netbox-installer[12345]: INFO Session Start
2026-01-11T04:36:52-05:00 rh9netbox netbox-installer[12345]: SUCCESS Installation completed successfully
```

**Analysis:**
- First installation: 03:52:15 → 04:12:27 (20 minutes 12 seconds)
- Second installation: 04:16:52 → 04:36:52 (20 minutes exactly)
- Similar performance (difference within normal variance)

### Example 8: Identifying Retries and Warnings

**Problem:** Installation succeeded but want to check if there were any warnings or retry attempts.

**Solution:** Search for WARN level messages.

```bash
# Show all warnings
grep "WARN" /var/log/netbox-offline-installer.log

# Example output:
2026-01-11T04:20:33-05:00 rh9netbox netbox-installer[12345]: WARN PostgreSQL service not running, attempting to start
2026-01-11T04:25:15-05:00 rh9netbox netbox-installer[12345]: WARN Configuration file already exists, preserving existing values
```

**Analysis:** Two warnings during installation:
1. PostgreSQL service had to be started (normal on fresh system)
2. Configuration file existed from previous installation (preserved)

Both warnings are non-fatal and expected behavior.

---

## Related Documentation

- **[Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-Troubleshooting)** - Common issues and log-based solutions
- **[API Reference](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-API-Reference)** - Exit codes and error handling
- **[Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide)** - Normal installation workflow
- **[Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference)** - LOG_LEVEL and LOG_FILE settings

---

**Need help?** If you encounter issues not covered here, check the [Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-Troubleshooting) page or enable debug logging for detailed diagnostic output.
