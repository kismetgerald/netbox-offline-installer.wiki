# Security Hardening

**Purpose:** Understand the security features built into the NetBox installer

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)

---

## Table of Contents

- [Overview](#overview)
- [SELinux Configuration](#selinux-configuration)
- [FAPolicyD Integration](#fapolicyd-integration)
- [Credential Management](#credential-management)
- [SSL/TLS Support](#ssltls-support)
- [System User Security](#system-user-security)
- [Network Security](#network-security)
- [Audit and Compliance](#audit-and-compliance)
- [Related Pages](#related-pages)

---

## Overview

Security hardening means making a system more secure by reducing its attack surface and implementing defense-in-depth strategies. The NetBox installer automatically applies multiple layers of security during installation.

### Security Philosophy

**Defense in Depth:** Multiple layers of security, so if one layer fails, others still protect you.

**Automatic by Default:** Security features are automatically configured during installation - you don't need to be a security expert.

**Compliance Ready:** Designed to work on STIG-hardened RHEL systems used in government and military environments.

### Security Layers

```mermaid
graph TB
    subgraph "Security Layers"
        Network[Network Security<br/>Firewall, ALLOWED_HOSTS]
        SELinux[Mandatory Access Control<br/>SELinux Policies]
        FAPolicyD[Application Whitelisting<br/>FAPolicyD Trust Rules]
        Permissions[File Permissions<br/>Least Privilege]
        Credentials[Credential Security<br/>Strong Passwords, No Plaintext]
        Audit[Audit Logging<br/>Syslog Compliance]
    end

    Network --> SELinux
    SELinux --> FAPolicyD
    FAPolicyD --> Permissions
    Permissions --> Credentials
    Credentials --> Audit
```

**What this means:** An attacker would need to bypass ALL these layers to compromise NetBox.

---

## SELinux Configuration

### What is SELinux?

**SELinux (Security-Enhanced Linux)** is a security feature built into RHEL that restricts what programs can do, even if they're running as root.

**Think of it like this:**
- **Normal Linux:** If a program is compromised, it can do anything the user can do
- **SELinux:** Even compromised programs are restricted by security policies

**Example:** If NetBox is hacked, SELinux prevents the attacker from:
- Reading files outside NetBox directories
- Writing to system directories
- Opening network connections to unexpected ports
- Accessing other applications' data

### How the Installer Handles SELinux

#### 1. Detection

The installer automatically detects SELinux status:

```bash
[INFO] Current SELinux mode: Enforcing
```

**Three possible modes:**
- **Enforcing** - SELinux actively blocks violations (most secure)
- **Permissive** - SELinux logs violations but allows them (testing mode)
- **Disabled** - SELinux not active

**What the installer does:**
- If **Enforcing**: Configures policies automatically ✅
- If **Permissive**: Configures policies, logs reminder to switch to Enforcing ⚠️
- If **Disabled**: Skips SELinux configuration, logs warning ⚠️

#### 2. File Contexts

SELinux uses "contexts" (labels) on files to control access. The installer applies these contexts:

| Directory | Context | Purpose |
|-----------|---------|---------|
| `/opt/netbox/netbox/static/` | `httpd_sys_content_t` | Nginx can read static files (CSS, JS, images) |
| `/opt/netbox/netbox/media/` | `httpd_sys_rw_content_t` | Nginx and NetBox can read/write user uploads |
| `/opt/netbox/netbox/scripts/` | `httpd_sys_script_exec_t` | NetBox can execute custom scripts |

**What this means:**
- NetBox can only access its own files
- Nginx can only serve files from approved directories
- Custom scripts can only run in designated areas

#### 3. Network Connectivity

SELinux restricts network connections. The installer configures:

```bash
# Allow nginx to connect to NetBox backend (Gunicorn)
setsebool -P httpd_can_network_connect on
```

**What this means:** Nginx can forward web requests to NetBox, but is still restricted from making arbitrary network connections.

### Verifying SELinux Configuration

Check SELinux is working:

```bash
# Check SELinux mode
getenforce
# Should show: Enforcing

# Check NetBox file contexts
ls -Z /opt/netbox/netbox/static/ | head -5
# Should show: httpd_sys_content_t

# Check boolean settings
getsebool httpd_can_network_connect
# Should show: httpd_can_network_connect --> on
```

### Troubleshooting SELinux Issues

#### Problem: Services Won't Start After Installation

**Symptom:**
```bash
systemctl status netbox
# Shows: Permission denied errors
```

**Possible cause:** SELinux denying access

**Check SELinux denials:**
```bash
# View recent denials
ausearch -m AVC -ts recent

# More user-friendly view (requires setroubleshoot)
sealert -a /var/log/audit/audit.log
```

**Common solutions:**

1. **Restore file contexts:**
   ```bash
   restorecon -Rv /opt/netbox/
   ```

2. **Check if SELinux boolean needs adjusting:**
   ```bash
   # List all httpd-related booleans
   getsebool -a | grep httpd

   # If needed, enable specific boolean:
   setsebool -P httpd_can_network_connect on
   ```

3. **Generate custom policy module** (advanced):
   ```bash
   # Collect denials and generate policy
   ausearch -m AVC -ts recent | audit2allow -M my-netbox-policy
   semodule -i my-netbox-policy.pp
   ```

**When to contact support:** If denials persist after restoring contexts, you may have a custom SELinux policy that needs adjustment.

---

## FAPolicyD Integration

### What is FAPolicyD?

**FAPolicyD (File Access Policy Daemon)** is an application whitelisting system that only allows trusted programs to execute.

**Think of it like this:**
- **Without FAPolicyD:** Any program can run
- **With FAPolicyD:** Only explicitly trusted programs can run

**Example:** If malware is downloaded to the system, FAPolicyD prevents it from executing.

### How the Installer Handles FAPolicyD

#### 1. Detection

The installer checks if FAPolicyD is installed and running:

```bash
[INFO] FAPolicyD detected and active
```

**What the installer does:**
- If **installed and active**: Configures trust rules automatically ✅
- If **not installed**: Skips FAPolicyD configuration ℹ️

#### 2. Trust Rules

The installer creates trust rules for NetBox components:

**Rule file:** `/etc/fapolicyd/rules.d/50-netbox.rules`

**What's trusted:**
```bash
# NetBox installation directory
/opt/netbox/

# Python interpreter (used by NetBox)
/usr/bin/python3
/usr/bin/python3.11
/usr/bin/python3.12

# System libraries NetBox depends on
/usr/lib64/
/lib64/
```

**What this means:**
- NetBox and its dependencies can execute
- Anything else trying to run is blocked by FAPolicyD
- Attackers can't run malicious code, even if they upload it

#### 3. Service Restart

After adding rules, the installer restarts FAPolicyD:

```bash
[INFO] Restarting FAPolicyD to apply NetBox trust rules
```

### Verifying FAPolicyD Configuration

Check FAPolicyD is working:

```bash
# Check FAPolicyD status
systemctl status fapolicyd
# Should show: active (running)

# View NetBox trust rules
cat /etc/fapolicyd/rules.d/50-netbox.rules

# Check FAPolicyD database
fapolicyd-cli --list | grep netbox
```

### Troubleshooting FAPolicyD Issues

#### Problem: NetBox Services Won't Start

**Symptom:**
```bash
systemctl start netbox
# Fails with: Permission denied or Operation not permitted
```

**Possible cause:** FAPolicyD blocking Python or NetBox files

**Check FAPolicyD denials:**
```bash
# View recent FAPolicyD denials
journalctl -u fapolicyd -n 50 | grep -i denied

# Check syslog
tail -100 /var/log/messages | grep fapolicyd
```

**Common solutions:**

1. **Update FAPolicyD database:**
   ```bash
   # Rebuild trust database
   fapolicyd-cli --update
   systemctl restart fapolicyd
   ```

2. **Verify trust rules exist:**
   ```bash
   # Check if NetBox rules file exists
   ls -la /etc/fapolicyd/rules.d/50-netbox.rules

   # If missing, reinstall NetBox (rules will be recreated)
   ```

3. **Add manual trust rules:**
   ```bash
   # Edit rules file
   vi /etc/fapolicyd/rules.d/50-netbox.rules

   # Add line for denied file (get path from denial message):
   allow perm=any all : path=/path/to/denied/file

   # Restart FAPolicyD
   systemctl restart fapolicyd
   ```

---

## Credential Management

### Password Security

The installer implements strict password security:

#### 1. Strong Password Generation

**Automatic generation** for database passwords and SECRET_KEY:

```bash
# Configuration file:
DB_PASSWORD="<generate>"
SECRET_KEY="<generate>"
```

**What `<generate>` does:**
- Creates cryptographically secure random string
- 32 characters long
- Uses uppercase, lowercase, numbers, special characters
- Different every installation
- **Impossible to guess** (2^256 possible combinations)

**Example generated password:**
```
tGUmjHywNt/OU$8=&O4as*L*Qx(1QHj:
```

#### 2. User-Prompted Passwords

**Manual entry** for superuser password:

```bash
# Configuration file:
SUPERUSER_PASSWORD="<prompt>"
```

**What `<prompt>` does:**
- Asks you to enter password during installation
- Shows asterisks (****) instead of actual characters (shoulder-surfing protection)
- Validates minimum length (8 characters for Django)
- Retries if password too weak

**Best practices for superuser passwords:**
- ✅ At least 12 characters
- ✅ Mix of uppercase, lowercase, numbers, symbols
- ✅ No dictionary words
- ✅ No personal information (name, birthday, etc.)
- ❌ Don't use: "Password123", "Admin2024", "netbox"

#### 3. Never Stored in Plaintext

**Database passwords:**
- Generated during installation
- Passed directly to PostgreSQL
- Stored in NetBox configuration.py (readable only by netbox user)
- **Never written to logs**

**Superuser passwords:**
- Entered during installation
- Passed directly to Django
- Stored as bcrypt hash in database (one-way encryption)
- Original password **never** stored anywhere

#### 4. Log Sanitization

The installer automatically removes sensitive data from logs:

**Example:**
```bash
# Command run:
psql -U netbox -d netbox --password=SuperSecret123

# What appears in log:
psql -U netbox -d netbox --password=***REDACTED***
```

**Sanitized patterns:**
- Password fields
- SECRET_KEY values
- Database connection strings
- API tokens

#### 5. Memory Clearing

When the installer exits, it clears sensitive variables:

```bash
unset DB_PASSWORD
unset SUPERUSER_PASSWORD
unset SECRET_KEY
```

**What this means:** Even if someone gains access to the system after installation, they can't extract passwords from process memory.

### SECRET_KEY Importance

**What is SECRET_KEY?**

Django's SECRET_KEY is used to:
- Encrypt session cookies
- Sign password reset tokens
- Generate CSRF tokens (prevent cross-site request forgery)
- Encrypt sensitive database fields

**What happens if SECRET_KEY is compromised:**
- ❌ Attacker can forge session cookies (impersonate users)
- ❌ Attacker can generate valid password reset links
- ❌ Attacker can bypass CSRF protection
- ❌ Attacker may decrypt sensitive fields

**How the installer protects SECRET_KEY:**
- Generates 50-character random string using `secrets` module
- Stored only in /opt/netbox/netbox/netbox/configuration.py
- File permissions: 640 (readable only by netbox user)
- Never logged
- Never transmitted over network

---

## SSL/TLS Support

### What is SSL/TLS?

**SSL/TLS** encrypts data between the user's browser and NetBox, preventing eavesdropping.

**Without SSL/TLS:**
```
Browser  ----[username: admin, password: secret123]----> NetBox
         (anyone on the network can read this)
```

**With SSL/TLS:**
```
Browser  ----[encrypted gibberish]----> NetBox
         (interceptors only see encrypted data)
```

### SSL/TLS Modes

The installer supports two SSL/TLS modes:

#### 1. Self-Signed Certificates (Testing Only)

**What it is:** Installer automatically generates a certificate

**When to use:**
- Testing NetBox in a lab
- Internal development
- Non-production environments

**⚠️ Limitations:**
- Browser shows security warning ("Not Secure")
- Certificate not trusted by browsers
- **DO NOT use in production**

**Configuration:**
```bash
# In config/install.conf:
NGINX_ENABLE_SSL="yes"
NGINX_SSL_MODE="self-signed"
```

**What the installer does:**
- Generates 2048-bit RSA key
- Creates self-signed certificate valid for 365 days
- Configures nginx to use HTTPS (port 443)
- HTTP (port 80) redirects to HTTPS

#### 2. User-Provided Certificates (Production)

**What it is:** You provide a certificate from a trusted Certificate Authority (CA)

**When to use:**
- Production deployments
- Public-facing NetBox
- When browser security warnings are unacceptable

**Configuration:**
```bash
# In config/install.conf:
NGINX_ENABLE_SSL="yes"
NGINX_SSL_MODE="user-provided"
NGINX_SSL_CERT_PATH="/path/to/certificate.crt"
NGINX_SSL_KEY_PATH="/path/to/private.key"
```

**What the installer does:**
- Copies your certificate and key to nginx config directory
- Sets proper file permissions (600 for private key)
- Configures nginx to use HTTPS
- HTTP redirects to HTTPS

### Obtaining Production Certificates

**Option A: Free Certificates (Let's Encrypt)**

Let's Encrypt provides free, automated SSL certificates:

```bash
# Install certbot
sudo dnf install certbot python3-certbot-nginx

# Obtain certificate (requires internet and DNS configured)
sudo certbot --nginx -d netbox.example.com

# Auto-renewal (certbot sets up cron job automatically)
sudo certbot renew --dry-run
```

**Option B: Commercial Certificates**

Purchase from Certificate Authorities:
- DigiCert
- GlobalSign
- Sectigo
- GoDaddy

Typical process:
1. Generate Certificate Signing Request (CSR)
2. Submit CSR to CA
3. Verify domain ownership
4. Download certificate files
5. Install using installer's `user-provided` mode

**Option C: Internal CA (Organizations)**

Your organization may have an internal CA:
1. Request certificate from IT department
2. Provide server hostname/IP
3. Receive certificate and key files
4. Install using installer's `user-provided` mode

### SSL/TLS Best Practices

**Certificate Renewal:**
- Certificates expire (typically 90 days to 1 year)
- Set calendar reminder to renew before expiration
- Test renewal process in advance

**Private Key Security:**
- Never share private key
- Store with restricted permissions (600)
- Generate new key/certificate if compromised

**Strong Cipher Suites:**
- Installer configures modern, secure ciphers by default
- TLS 1.2 and 1.3 enabled
- Weak ciphers (SSLv3, TLS 1.0, TLS 1.1) disabled

---

## System User Security

### NetBox System User

The installer creates a dedicated system user for NetBox:

**User:** `netbox`
**Group:** `netbox`
**Home directory:** `/home/netbox` (or none)
**Shell:** `/sbin/nologin` (cannot log in)

**Why a dedicated user?**

**Principle of Least Privilege:** NetBox only has permissions it needs, nothing more.

**Example:**
- ✅ NetBox user can read/write `/opt/netbox/`
- ✅ NetBox user can connect to PostgreSQL database
- ❌ NetBox user **cannot** read `/etc/shadow` (system passwords)
- ❌ NetBox user **cannot** access other users' files
- ❌ NetBox user **cannot** install system packages

### File Permissions

The installer applies strict permissions:

| Path | Owner | Permissions | Purpose |
|------|-------|-------------|---------|
| `/opt/netbox/` | netbox:netbox | Directories: 755, Files: 644 | NetBox can read/execute, others can read |
| `/opt/netbox/netbox/configuration.py` | netbox:netbox | 640 | Only netbox user can read (contains secrets) |
| `/opt/netbox/venv/` | netbox:netbox | 755/644 | Python virtual environment |
| `/opt/netbox/netbox/media/` | netbox:netbox | 775/664 | NetBox and nginx can write user uploads |

**Permission notation explained:**
- **755** = Owner: rwx (read/write/execute), Group: r-x, Others: r-x
- **644** = Owner: rw- (read/write), Group: r--, Others: r--
- **640** = Owner: rw-, Group: r--, Others: --- (no access)

**Real-time permission setting:**

During installation, you'll see progress:

```
[INFO] Setting File Permissions (NetBox Installation)
[INFO] Setting ownership: netbox:netbox
[INFO] Setting directory permissions (755)...
[INFO] Processed 100 directories...
[INFO] Processed 200 directories...
[INFO] Total: 315 directories processed
[INFO] Setting file permissions (644)...
[INFO] Processed 1000 files...
[INFO] Processed 2000 files...
[INFO] Total: 2847 files processed
```

### Privilege Escalation Protection

**What is privilege escalation?**

An attacker compromises a low-privilege account (like netbox) and tries to gain root access.

**How the installer prevents it:**

1. **No sudo access:** netbox user is not in sudoers
2. **No SUID binaries:** No files in `/opt/netbox/` have SUID bit (can't run as root)
3. **Read-only system files:** netbox user cannot modify system configuration
4. **Service user:** Uses systemd service with restricted capabilities

**Example attack scenario:**
```
Attacker compromises NetBox → tries to gain root → BLOCKED
- Cannot write to /etc/ (system config)
- Cannot modify system services
- Cannot install backdoors
- Cannot access other users' data
```

---

## Network Security

### Firewall Configuration

**Note:** The installer does **not** automatically configure firewall rules.

**Why?** Your organization may have specific firewall policies. Automatic changes could conflict with security requirements.

**Manual firewall configuration:**

```bash
# Allow HTTP (port 80)
sudo firewall-cmd --permanent --add-service=http

# Allow HTTPS (port 443)
sudo firewall-cmd --permanent --add-service=https

# Reload firewall
sudo firewall-cmd --reload

# Verify rules
sudo firewall-cmd --list-all
```

**Alternative (specific ports):**
```bash
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```

### ALLOWED_HOSTS

**What is ALLOWED_HOSTS?**

Django's ALLOWED_HOSTS setting lists hostnames/IPs that can access NetBox.

**Why?** Prevents HTTP Host header attacks.

**Attack example (without ALLOWED_HOSTS):**
```
Attacker sends: Host: evil.com
NetBox generates: http://evil.com/password-reset?token=...
User clicks link → attacker steals token
```

**With ALLOWED_HOSTS:**
```
Attacker sends: Host: evil.com
NetBox rejects: "Invalid Host header"
```

### Auto-Detection

The installer automatically detects and configures:

```python
ALLOWED_HOSTS = [
    '*',                              # Wildcard for testing
    '10.0.10.177',                    # IPv4 address
    'rh96netbox',                     # Short hostname
    'rh96netbox.wgsdac.net',          # FQDN
    'localhost',                      # Local access
    '127.0.0.1',                      # Loopback
]
```

**What's detected:**
- Server's primary IP address
- Short hostname (from `hostname -s`)
- Fully qualified domain name (from `hostname -f`)
- Additional IP addresses (from `hostname -I`)
- Localhost/loopback addresses

**Wildcard (`*`):** Allows any hostname (convenient for testing, slightly less secure for production)

### Production Recommendations

**For production, restrict ALLOWED_HOSTS:**

```python
# In /opt/netbox/netbox/netbox/configuration.py:
ALLOWED_HOSTS = [
    'netbox.company.com',      # Production FQDN
    '10.0.10.177',             # Production IP
    'localhost',               # Keep for local management
]
# Remove wildcard (*)
```

**After editing:**
```bash
sudo systemctl restart netbox netbox-rq
```

---

## Audit and Compliance

### Syslog-Compliant Logging

The installer generates logs in syslog format:

```
2026-01-10 04:02:47 EST [INFO] NetBox Offline Installer v0.0.1
2026-01-10 04:02:47 EST [INFO] Starting offline package build for NetBox v4.4.9
2026-01-10 04:05:32 EST [SUCCESS] Package created successfully
```

**Format components:**
- **Timestamp:** ISO 8601 format with timezone
- **Log level:** INFO, WARN, ERROR, SUCCESS, DEBUG
- **Message:** Human-readable description

**Why syslog format?**
- Standard format used by compliance tools
- Can be parsed by SIEM systems (Splunk, ELK, etc.)
- Meets RMF/JSIG logging requirements

### Log Locations

| Log File | Contents | Retention |
|----------|----------|-----------|
| `/var/log/netbox-installer/netbox-installer-YYYYMMDD-HHMMSS.log` | Installer operations | Manual cleanup |
| `/opt/netbox/netbox/netbox.log` | NetBox application | Logrotate managed |
| `/var/log/nginx/access.log` | Web server access | Logrotate managed |
| `/var/log/nginx/error.log` | Web server errors | Logrotate managed |
| `/var/log/messages` | System messages | Logrotate managed |

**Example filenames:**
```
/var/log/netbox-installer/netbox-installer-20260110-040247.log
/var/log/netbox-installer/netbox-installer-20260110-142752.log
```

### Log Rotation

NetBox application logs are automatically rotated:

```bash
# Logrotate config: /etc/logrotate.d/netbox
/opt/netbox/netbox/netbox.log {
    daily
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 netbox netbox
    sharedscripts
    postrotate
        systemctl reload netbox
    endscript
}
```

**What this means:**
- Logs rotated daily
- Keep last 14 days (2 weeks)
- Old logs compressed with gzip
- Empty logs not rotated
- Installer logs **not** auto-rotated (manual cleanup if needed)

### RMF/JSIG Compliance

The installer supports Risk Management Framework (RMF) and Joint Special Access Program Implementation Guide (JSIG) compliance:

**Audit Trail:**
- All operations logged with timestamps
- User actions recorded
- Success/failure status captured
- Sensitive data sanitized

**Accountability:**
- Installer runs as specific user (logged in system)
- Operations performed as `root` or `netbox` user (tracked)
- Changes attributable to installation events

**Non-Repudiation:**
- Logs cannot be modified by netbox user (written as root)
- Timestamps prevent disputes about timing
- Log aggregation preserves evidence

**For detailed STIG compliance:** See [08 ‐ STIG Compliance](/kismetgerald/netbox-offline-installer/wiki/08-%E2%80%90-STIG-Compliance)

---

## Related Pages

### Getting Started
- [01 ‐ Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide) - Initial installation procedures
- [02 ‐ Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference) - Configuration options

### Security & Compliance
- [08 ‐ STIG Compliance](/kismetgerald/netbox-offline-installer/wiki/08-%E2%80%90-STIG-Compliance) - DISA STIG assessment and RMF requirements
- [07 ‐ Database Modes](/kismetgerald/netbox-offline-installer/wiki/07-%E2%80%90-Database-Modes) - Database security considerations

### Troubleshooting
- [10 ‐ Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-Troubleshooting) - Security-related issues and solutions
- [12 ‐ Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System) - Log analysis and debugging

### Reference
- [03 ‐ API Reference](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-API-Reference) - Command-line interface reference
- [13 ‐ FAQs](/kismetgerald/netbox-offline-installer/wiki/13-%E2%80%90-FAQs) - Security-related questions

---

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)
