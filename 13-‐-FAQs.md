# 13 - FAQs (Frequently Asked Questions)

Common questions and answers about the NetBox Offline Installer.

## Table of Contents

1. [General Questions](#general-questions)
2. [Installation Questions](#installation-questions)
3. [Update Questions](#update-questions)
4. [Security Questions](#security-questions)
5. [Backup Questions](#backup-questions)
6. [Troubleshooting Questions](#troubleshooting-questions)

---

## General Questions

### What is NetBox?

**Answer:**

NetBox is an open-source tool for managing and documenting computer networks. It's used by network engineers and system administrators to track:

- **IP addresses and subnets** (IP Address Management - IPAM)
- **Network devices** (routers, switches, firewalls)
- **Cables and connections** (structured cabling documentation)
- **Data center equipment** (servers, racks, power distribution)
- **Virtualization** (VMs, clusters, hypervisors)
- **Circuits** (ISP links, WAN connections)

Think of it as a "source of truth" database for everything network-related in your organization.

**Official website:** https://netboxlabs.com/oss/netbox/

---

### Why use this installer instead of manual installation?

**Answer:**

This installer provides several advantages over manual installation:

**1. Air-gapped/offline installation:**
- Works on systems with no internet access
- Common in secure government and corporate environments
- All dependencies bundled into a single package

**2. Automated configuration:**
- Handles complex PostgreSQL setup
- Configures Nginx reverse proxy automatically
- Applies SELinux and FAPolicyD security policies

**3. STIG compliance:**
- Pre-configured for DISA STIG requirements
- Security hardening applied automatically
- Audit trail logging built-in

**4. Lifecycle management:**
- Update to new NetBox versions
- Create backups and restore from them
- Rollback to previous versions
- Complete uninstall process

**5. Consistency:**
- Identical installation every time
- No missed steps or configuration errors
- Reproducible across multiple systems

**Manual installation typically takes 2-4 hours and requires deep Linux expertise. This installer completes the same tasks in 20 minutes with minimal user interaction.**

---

### What's included in the offline package?

**Answer:**

The offline package includes everything needed to install NetBox on an air-gapped RHEL system:

**System packages (RPMs):**
- Python 3.11 (RHEL 8/9) or Python 3.12 (RHEL 10)
- PostgreSQL 15 (RHEL 8/9) or PostgreSQL 16 (RHEL 10)
- Redis (key-value store for caching)
- Nginx (web server / reverse proxy)
- Development tools (gcc, git, make, etc.)
- PostgreSQL development libraries
- System utilities (total: ~103-120 RPMs)

**Python packages (wheels):**
- Django web framework
- NetBox application code
- Database drivers (psycopg2)
- All NetBox dependencies (total: ~105 packages)

**Configuration files:**
- PostgreSQL database configuration
- Nginx reverse proxy configuration
- Systemd service files
- SELinux policy modules
- FAPolicyD trust rules

**Installer scripts:**
- Installation orchestration
- Update and rollback logic
- Backup and restore functionality
- Security hardening automation

**Package sizes:**
- RHEL 8: ~203 MB
- RHEL 9: ~191 MB
- RHEL 10: TBD (pending DISA STIG availability)

---

### How large is the package?

**Answer:**

| Platform | Package Size | Disk Space Required |
|----------|--------------|---------------------|
| **RHEL 8.10** | 203 MB compressed | ~5 GB free disk space |
| **RHEL 9.x** | 191 MB compressed | ~5 GB free disk space |
| **RHEL 10** | TBD | ~5 GB free disk space |

**Disk space breakdown:**
- Package extraction: ~500 MB
- NetBox installation: ~1.2 GB
- PostgreSQL data: ~100 MB (initial, grows with data)
- Logs and backups: ~2-3 GB (over time)
- Working space: ~1 GB (for updates and operations)

**Recommendation:** Ensure at least **5-10 GB free disk space** in the `/` partition (or `/opt` if separate).

---

### Can I customize NetBox after installation?

**Answer:**

**Yes!** NetBox is highly customizable. After installation, you can:

**1. Configuration file (`/opt/netbox/netbox/netbox/configuration.py`):**
- Change ALLOWED_HOSTS
- Add custom logging
- Configure authentication backends
- Set time zones and localization
- Add custom fields and validators

**2. Web interface (Admin panel):**
- Create custom fields for devices, sites, etc.
- Define custom links and reports
- Configure webhooks for automation
- Set up user permissions and roles

**3. Plugins:**
- Install NetBox plugins from the community
- Add features like topology maps, device lifecycle tracking, etc.
- See: https://netboxlabs.com/community/netbox-plugins/

**4. API and scripts:**
- Automate tasks with NetBox's REST API
- Write custom scripts in the NetBox Scripts feature
- Integrate with network automation tools (Ansible, Terraform, etc.)

**Important:** After modifying `configuration.py`, restart NetBox services:
```bash
sudo systemctl restart netbox netbox-rq
```

See [Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference) for all available settings.

---

## Installation Questions

### Do I need internet access to install NetBox?

**Answer:**

**Short answer:** No internet access needed on the target system.

**Two-phase process:**

**Phase 1: Build (requires internet):**
- Build the offline package on a RHEL system with internet access
- Downloads all RPMs and Python packages
- Creates a single compressed tarball
- **Duration:** ~2-5 minutes
- **Location:** Any RHEL 8/9/10 system with internet

**Phase 2: Install (no internet required):**
- Transfer the package to your air-gapped system
- Extract and run the installer
- Everything needed is in the package
- **Duration:** ~20 minutes
- **Location:** Air-gapped RHEL 8/9/10 system

**Transfer methods:**
- USB drive
- SCP/SFTP from intermediate system
- CD/DVD burn (if package fits on media)
- Removable hard drive

See [Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide) for detailed steps.

---

### Can I install on CentOS, Rocky Linux, or AlmaLinux?

**Answer:**

**Current support:**
- ✅ **RHEL 8.10** - Fully supported and tested
- ✅ **RHEL 9.x** - Fully supported and tested
- 📅 **RHEL 10** - Deferred (pending DISA STIG profile availability)

**Future support (planned):**
- ⏳ **AlmaLinux 8/9/10** - Planned (Phase 1.6)
- ⏳ **Rocky Linux 8/9/10** - Planned (Phase 1.6)
- ❌ **CentOS Stream** - Not planned (rolling release, no STIG profiles)

**Why RHEL-only currently?**
- RHEL 8/9 have published DISA STIG profiles
- Installer integrates with STIG-specific security features
- Testing validated on RHEL systems
- RHEL binary compatibility ensures package consistency

**Will it work anyway?**

Maybe. RHEL-compatible distributions (AlmaLinux, Rocky) are binary-compatible, so the installer *might* work, but:
- ⚠️ Not tested or supported
- ⚠️ Package dependencies may differ
- ⚠️ STIG compliance not guaranteed
- ⚠️ FAPolicyD may not be available

**Recommendation:** Use RHEL 8.10 or RHEL 9.x for production deployments requiring STIG compliance.

See [CLAUDE.md](https://github.com/kismetgerald/netbox-offline-installer/blob/master/CLAUDE.md) for roadmap details.

---

### Do I need to build the package on the same OS version as the target system?

**Answer:**

**Yes, absolutely!** You must build on the same RHEL major version as your target system.

**Why this matters:**

| Build System | Target System | Result |
|--------------|---------------|--------|
| RHEL 8 | RHEL 8 | ✅ Works perfectly |
| RHEL 9 | RHEL 9 | ✅ Works perfectly |
| RHEL 8 | RHEL 9 | ❌ **FAILS** - Package rejected during installation |
| RHEL 9 | RHEL 8 | ❌ **FAILS** - Package rejected during installation |

**Technical reasons:**
- Different Python versions (RHEL 8: 3.11, RHEL 9: 3.11, RHEL 10: 3.12)
- Different PostgreSQL versions (RHEL 8/9: 15, RHEL 10: 16)
- Different system libraries and dependencies
- Binary compatibility breaks across major versions

**Package validation:**
The installer checks the OS version during installation and rejects mismatched packages:
```
[ERROR] Package OS version mismatch
[ERROR] Package built for: RHEL 9
[ERROR] Target system is: RHEL 8
[ERROR] Please build package on RHEL 8 system
```

**Minor version differences (OK):**
- Building on RHEL 9.3 for RHEL 9.6 target: ✅ Works
- Building on RHEL 8.8 for RHEL 8.10 target: ✅ Works

**Bottom line:** Always build on the same RHEL major version as your deployment target.

---

### Can I skip SELinux or FAPolicyD configuration?

**Answer:**

**Short answer:** Not recommended, especially for STIG-compliant environments.

**SELinux (Security-Enhanced Linux):**

**Can you skip it?**
- Technically yes, by setting `setenforce 0` before installation
- **Not recommended** for production systems
- Required for DISA STIG compliance

**What happens if skipped:**
- NetBox may not function correctly (file access denied)
- Web interface may fail to load static files
- Database connections may be blocked
- STIG compliance validation will fail

**Recommendation:** Keep SELinux enabled (enforcing mode). The installer configures all necessary contexts automatically.

---

**FAPolicyD (File Access Policy Daemon):**

**Can you skip it?**
- Yes, if FAPolicyD is not installed or not required by policy
- Installer detects FAPolicyD and configures it automatically
- If not present, installer skips this step without errors

**What happens if skipped:**
- Python interpreter may be blocked from executing
- NetBox services may fail to start
- STIG compliance validation will fail

**Recommendation:**
- **RHEL 8/9 with STIG hardening:** Keep FAPolicyD enabled
- **Development/testing systems:** FAPolicyD optional
- Installer handles FAPolicyD automatically if present

---

**Summary:**

| Security Feature | Can Skip? | Recommended? | STIG Requirement? |
|------------------|-----------|--------------|-------------------|
| **SELinux** | ⚠️ Yes (not advised) | ✅ Keep enabled | ✅ Required |
| **FAPolicyD** | ✅ Yes (if not installed) | ✅ Keep enabled if present | ✅ Required |

For STIG-compliant production systems: **Do not skip either security feature.**

See [Security Hardening](/kismetgerald/netbox-offline-installer/wiki/05-%E2%80%90-Security-Hardening) for details.

---

### How long does installation take?

**Answer:**

**Typical installation time: 15-25 minutes**

**Time breakdown:**

| Phase | Duration | What's Happening |
|-------|----------|------------------|
| **Pre-flight checks** | 30 seconds | OS validation, disk space check, dependency verification |
| **System packages** | 2-3 minutes | Install Python, PostgreSQL, Redis, Nginx, dev tools |
| **Python environment** | 1-2 minutes | Create virtual environment, install 105 Python packages |
| **Database setup** | 1-2 minutes | Initialize PostgreSQL, create database and user |
| **Database migrations** | 5-8 minutes | Apply 202+ Django migrations to database schema |
| **Configuration** | 1-2 minutes | Generate SECRET_KEY, configure Django settings |
| **File permissions** | 8-12 minutes | Set ownership and permissions on ~35,000 files |
| **Security hardening** | 2-3 minutes | Configure SELinux contexts, FAPolicyD rules |
| **Service startup** | 30 seconds | Start netbox, netbox-rq, nginx services |

**Factors affecting speed:**
- ✅ **Faster:** SSD storage, more CPU cores, more RAM
- ⏱️ **Slower:** HDD storage, single CPU, limited RAM, VM overhead

**Comparison with other operations:**

| Operation | Typical Duration |
|-----------|------------------|
| **Fresh installation** | 15-25 minutes |
| **Update (minor version)** | 7-10 minutes |
| **Update (major version)** | 10-15 minutes |
| **Rollback** | 10-15 minutes |
| **Backup creation** | 1-3 minutes |
| **Full uninstall** | 2-5 minutes |

**Progress visibility:**
The installer provides real-time progress updates so you know what's happening and can estimate remaining time.

---

## Update Questions

### How do I update NetBox to a new version?

**Answer:**

**Process overview:**

1. **Build new version package** (on internet-connected RHEL system)
2. **Transfer to target system** (via USB, SCP, etc.)
3. **Run update command**
4. **Verify success**

**Step-by-step:**

**Step 1: Build the new version package**
```bash
# On RHEL build system with internet
NETBOX_VERSION="4.5.0" ./netbox-installer.sh build
```

**Step 2: Transfer to target system**
```bash
# Transfer the package
scp dist/netbox-offline-rhel9-v4.5.0.tar.gz target-system:/tmp/
```

**Step 3: Extract and update**
```bash
# On target system
cd /tmp
tar -xzf netbox-offline-rhel9-v4.5.0.tar.gz
cd netbox-offline-rhel9-v4.5.0

# Run update
sudo ./netbox-installer.sh update
```

**Step 4: Verify**
```bash
# Check NetBox version
curl -s http://localhost/api/ | jq -r '.netbox-version'

# Check services
sudo systemctl status netbox netbox-rq nginx
```

**What happens during update:**
- ✅ Automatic pre-update backup created
- ✅ Python packages upgraded
- ✅ Database migrations applied
- ✅ Static files updated
- ✅ Services restarted
- ✅ Configuration preserved

**Duration:** 7-15 minutes (depending on version difference)

See [Update and Rollback](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-Update-and-Rollback) for complete guide.

---

### Can I skip NetBox versions during updates?

**Answer:**

**Generally yes, but with caution.**

**NetBox's update policy:**
- NetBox supports updates from any version to any newer version
- No requirement to install intermediate versions
- Database migrations run sequentially regardless of starting version

**Examples:**

| From Version | To Version | Supported? | Notes |
|--------------|------------|------------|-------|
| v4.4.8 | v4.4.9 | ✅ Yes | Patch update (safest) |
| v4.4.0 | v4.4.9 | ✅ Yes | Minor version skip |
| v4.0.0 | v4.4.9 | ✅ Yes | Major version skip |
| v3.7.0 | v4.4.9 | ⚠️ Risky | Large version gap |

**Risks of skipping multiple versions:**
- ⚠️ More database migrations to apply (longer downtime)
- ⚠️ Higher chance of migration failures
- ⚠️ Potential data model incompatibilities
- ⚠️ Plugin compatibility issues

**Best practices:**

**Recommended (low risk):**
- Update to next minor version (4.4.8 → 4.4.9)
- Update within same major version (4.0.x → 4.4.x)

**Acceptable (medium risk):**
- Skip 1-2 minor versions (4.2.0 → 4.4.9)
- Update across one major version (3.7.x → 4.4.x)

**Not recommended (high risk):**
- Skip multiple major versions (3.0.x → 4.4.x)
- Update from very old versions (2.x → 4.x)

**If you must skip many versions:**
1. ✅ Create backup before update
2. ✅ Test update in development environment first
3. ✅ Read NetBox release notes for breaking changes
4. ✅ Plan for longer downtime (more migrations)
5. ✅ Be prepared to rollback if issues occur

**NetBox release notes:** https://github.com/netbox-community/netbox/releases

---

### What if the update fails?

**Answer:**

**The installer provides automatic protection:**

**1. Pre-update backup (automatic):**
Every update creates a backup before making changes:
```
[INFO] Creating pre-update backup...
[SUCCESS] Backup created: backup-20260111-143022-pre-update
```

**2. Update failure detection:**
If any step fails, the installer stops immediately:
```
[ERROR] Database migration failed with exit code 1
[ERROR] Update aborted - system state preserved
```

**3. Rollback capability:**
If the update fails, you can rollback to the pre-update state:
```bash
# List backups
sudo ./netbox-installer.sh list-backups

# Rollback to pre-update backup
sudo ./netbox-installer.sh rollback -b backup-20260111-143022-pre-update
```

**Common failure scenarios:**

**Scenario 1: Database migration fails**
```
[ERROR] django.db.utils.OperationalError: could not connect to server
```

**Solution:**
```bash
# Check PostgreSQL service
sudo systemctl status postgresql-15

# Restart if needed
sudo systemctl restart postgresql-15

# Retry update
sudo ./netbox-installer.sh update
```

---

**Scenario 2: Python package installation fails**
```
[ERROR] Could not find a version that satisfies the requirement Pillow==10.4.0
```

**Solution:**
```bash
# Rollback to previous version
sudo ./netbox-installer.sh rollback -b backup-20260111-143022-pre-update

# Rebuild package with correct Python version
NETBOX_VERSION="4.5.0" ./netbox-installer.sh build

# Retry update
sudo ./netbox-installer.sh update
```

---

**Scenario 3: Service fails to start after update**
```
[ERROR] Service failed to start: netbox.service
```

**Solution:**
```bash
# Check service logs
sudo journalctl -u netbox -n 50

# Common fixes:
# - Fix configuration syntax error in /opt/netbox/netbox/netbox/configuration.py
# - Check file permissions
# - Verify database connectivity

# Or rollback if issue unclear
sudo ./netbox-installer.sh rollback -b backup-20260111-143022-pre-update
```

---

**Recovery steps (in order):**

1. **Check logs:** `/var/log/netbox-offline-installer.log` and `journalctl -u netbox`
2. **Attempt fix:** Correct the specific issue (service restart, config fix, etc.)
3. **Retry update:** Run `./netbox-installer.sh update` again
4. **Rollback if needed:** Use pre-update backup to restore previous working state

**Important:** The pre-update backup is automatically protected from deletion during rollback operations.

See [Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/09-%E2%80%90-Troubleshooting) for detailed error solutions.

---

### How do I rollback to a previous NetBox version?

**Answer:**

**Use the rollback command with a backup:**

```bash
# Step 1: List available backups
sudo ./netbox-installer.sh list-backups

# Output:
# 1. backup-20260110-040544-pre-update
#    Date:    2026-01-10 04:05:44 EST
#    Size:    106M
#    Version: v4.4.8
#
# 2. backup-20260111-143022-pre-update
#    Date:    2026-01-11 14:30:22 EST
#    Size:    106M
#    Version: v4.4.9

# Step 2: Rollback to desired version
sudo ./netbox-installer.sh rollback -b backup-20260110-040544-pre-update
```

**What happens during rollback:**

1. **Safety backup created** - Current state saved before rollback
2. **Database dropped and recreated** - Fresh database from backup
3. **Database restored** - Backup database dump loaded
4. **Files restored** - NetBox installation directory replaced
5. **Configuration restored** - Settings from backup applied
6. **Services restarted** - netbox, netbox-rq, nginx restarted
7. **Verification** - HTTP connectivity test performed

**Duration:** 10-15 minutes

**Important notes:**

- ⚠️ **Data loss:** Any data created after the backup will be lost
- ✅ **Safety backup:** Rollback creates a safety backup of current state first
- ✅ **Source protection:** The backup you're restoring from is protected from deletion
- ⚠️ **Irreversible:** Database is completely replaced (not merged)

**Best practice:**
Before rollback, notify users that NetBox will be unavailable and any recent changes will be lost.

**Alternative to rollback:**
If you only want to fix a specific issue (not full rollback), consider:
- Manual database restore
- Configuration file restoration
- Selective file recovery

See [Update and Rollback](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-Update-and-Rollback) for complete details.

---

## Security Questions

### How are passwords stored?

**Answer:**

**The installer uses multiple security layers for password protection:**

**1. Configuration file (`/opt/netbox/netbox/netbox/configuration.py`):**

**PostgreSQL database password:**
```python
DATABASE = {
    'USER': 'netbox',
    'PASSWORD': 'your-generated-password-here',  # Plain text (protected by file permissions)
    ...
}
```

**File permissions:** `600` (readable only by root)
```bash
-rw------- 1 root root 4.2K Jan 11 04:30 configuration.py
```

**SECRET_KEY (for Django encryption):**
```python
SECRET_KEY = 'randomly-generated-50-character-string'  # Plain text (protected by file permissions)
```

**2. Django superuser password:**
- **NOT stored in configuration file**
- Stored in PostgreSQL database as a **bcrypt hash**
- Cannot be reverse-engineered to plain text
- Industry-standard password hashing (PBKDF2-SHA256)

**Example database storage:**
```
pbkdf2_sha256$600000$abcdef123456$XYZ...  ← Hashed password (irreversible)
```

**3. Log file sanitization:**
All passwords automatically redacted in logs:
```
# Before sanitization:
Command: psql -U netbox --password=MySecretP@ssw0rd

# After sanitization:
Command: psql -U netbox --password=***REDACTED***
```

**4. Interactive password prompting:**
Passwords entered during installation show asterisks:
```
Enter NetBox superuser password: ************
Confirm password: ************
```

---

**Security best practices:**

✅ **Do:**
- Restrict configuration file access (`chmod 600`)
- Use strong, randomly-generated passwords
- Rotate passwords periodically
- Store backups in secure locations

❌ **Don't:**
- Share configuration file contents
- Use default or weak passwords
- Store passwords in version control
- Email or chat passwords in plain text

**Where to find passwords after installation:**
```bash
# Database password
sudo grep "PASSWORD" /opt/netbox/netbox/netbox/configuration.py

# SECRET_KEY
sudo grep "SECRET_KEY" /opt/netbox/netbox/netbox/configuration.py

# Note: Superuser password cannot be retrieved (only reset)
```

**How to reset superuser password:**
```bash
cd /opt/netbox
source venv/bin/activate
cd netbox
python3 manage.py changepassword <username>
```

See [Security Hardening](/kismetgerald/netbox-offline-installer/wiki/05-%E2%80%90-Security-Hardening) for comprehensive security guide.

---

### Is the installation STIG-compliant?

**Answer:**

**Yes, when installed on STIG-hardened RHEL systems.**

**What is STIG compliance?**
STIG (Security Technical Implementation Guide) is a set of cybersecurity standards published by DISA (Defense Information Systems Agency) for U.S. Department of Defense systems.

**STIG compliance layers:**

**1. Base OS (your responsibility):**
- Start with STIG-hardened RHEL 8/9 (using Evaluate-STIG or manual hardening)
- Installer preserves existing STIG settings
- Does not weaken OS security posture

**2. Installer security features (automatic):**
- ✅ SELinux contexts applied correctly
- ✅ FAPolicyD trust rules configured
- ✅ File permissions set restrictively (640/750/755)
- ✅ Service accounts use non-login shells
- ✅ Logging with audit trail
- ✅ Password complexity enforced (Django)

**3. Application-level security:**
- ✅ Strong SECRET_KEY generation (cryptographically secure random)
- ✅ Database authentication (no anonymous access)
- ✅ HTTPS capable (Nginx configured for SSL/TLS)
- ✅ Session management (secure cookies, timeouts)

**STIG Assessment:**
The installer includes Evaluate-STIG assessment tools in `.hardening-tools/`:
```bash
# Run STIG assessment (requires Windows Evaluate-STIG tool)
# See .hardening-tools/README.md for usage
```

**STIG findings (expected):**
After NetBox installation, you may see findings related to:
- Web server configuration (Nginx)
- Application-level settings (NetBox Django)
- Network services (PostgreSQL listening port)

**Most findings are false positives** because STIG rules are generic and don't account for application-specific requirements.

**STIG compliance summary:**

| Component | STIG Status | Notes |
|-----------|-------------|-------|
| **RHEL Base OS** | ✅ Compliant | If hardened before installation |
| **SELinux** | ✅ Compliant | Enforcing mode maintained |
| **FAPolicyD** | ✅ Compliant | Trust rules properly configured |
| **File Permissions** | ✅ Compliant | Restrictive permissions applied |
| **PostgreSQL** | ⚠️ Partial | Local access only (compliant), remote requires additional hardening |
| **Nginx** | ⚠️ Partial | HTTP by default, HTTPS requires SSL certificate setup |
| **NetBox Application** | ⚠️ Partial | Application-level settings may require tuning |

**Bottom line:** The installer provides a strong security foundation. Additional hardening may be required based on your organization's specific STIG interpretation and RMF requirements.

See [STIG Compliance](/kismetgerald/netbox-offline-installer/wiki/08-%E2%80%90-STIG-Compliance) for detailed assessment and remediation guide.

---

### Can I use external SSL certificates?

**Answer:**

**Yes!** The installer configures HTTP by default, but you can easily add SSL/TLS certificates for HTTPS.

**Step-by-step SSL certificate setup:**

**Step 1: Obtain SSL certificate files**

You need three files:
- `server.crt` - Server certificate (public)
- `server.key` - Private key (secret)
- `ca-bundle.crt` - Certificate Authority chain (optional)

**How to obtain:**
- **Internal CA:** Request from your organization's PKI/CA team
- **Public CA:** Purchase from DigiCert, Let's Encrypt, etc.
- **Self-signed:** Generate for testing (not for production)

**Step 2: Copy certificates to the server**
```bash
# Create certificate directory
sudo mkdir -p /etc/pki/tls/certs
sudo mkdir -p /etc/pki/tls/private

# Copy certificate files (from your workstation)
sudo scp server.crt root@netbox-server:/etc/pki/tls/certs/netbox.crt
sudo scp server.key root@netbox-server:/etc/pki/tls/private/netbox.key
sudo scp ca-bundle.crt root@netbox-server:/etc/pki/tls/certs/netbox-ca-bundle.crt

# Set correct permissions
sudo chmod 644 /etc/pki/tls/certs/netbox.crt
sudo chmod 600 /etc/pki/tls/private/netbox.key
sudo chmod 644 /etc/pki/tls/certs/netbox-ca-bundle.crt
```

**Step 3: Update Nginx configuration**
```bash
# Edit Nginx config
sudo vi /etc/nginx/conf.d/netbox.conf
```

**Add SSL configuration:**
```nginx
server {
    listen 80;
    server_name netbox.example.com;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name netbox.example.com;

    # SSL certificate files
    ssl_certificate /etc/pki/tls/certs/netbox.crt;
    ssl_certificate_key /etc/pki/tls/private/netbox.key;
    ssl_trusted_certificate /etc/pki/tls/certs/netbox-ca-bundle.crt;

    # SSL protocols and ciphers (STIG-compliant)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers on;

    # SSL session cache
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # HSTS (optional but recommended)
    add_header Strict-Transport-Security "max-age=31536000" always;

    # Existing NetBox proxy configuration (keep as-is)
    location /static/ {
        alias /opt/netbox/netbox/static/;
    }

    location / {
        proxy_pass http://127.0.0.1:8001;
        # ... (rest of existing proxy config)
    }
}
```

**Step 4: Test and reload Nginx**
```bash
# Test configuration syntax
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

**Step 5: Update NetBox configuration**
```bash
# Edit NetBox configuration
sudo vi /opt/netbox/netbox/netbox/configuration.py
```

**Add HTTPS settings:**
```python
# Force HTTPS
SECURE_SSL_REDIRECT = True

# Cookies only over HTTPS
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
```

**Step 6: Restart NetBox**
```bash
sudo systemctl restart netbox netbox-rq
```

**Step 7: Verify HTTPS access**
```bash
# Test HTTPS
curl -I https://netbox.example.com

# Expected output:
# HTTP/2 200
# server: nginx
# ...
```

**Troubleshooting SSL:**
```bash
# Check certificate expiration
openssl x509 -in /etc/pki/tls/certs/netbox.crt -noout -dates

# Verify certificate chain
openssl s_client -connect netbox.example.com:443 -showcerts

# Check Nginx error log
sudo tail -f /var/log/nginx/error.log
```

**Self-signed certificate (testing only):**
```bash
# Generate self-signed certificate (valid for 1 year)
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/pki/tls/private/netbox-selfsigned.key \
  -out /etc/pki/tls/certs/netbox-selfsigned.crt \
  -subj "/CN=netbox.example.com"

# Use in Nginx config
ssl_certificate /etc/pki/tls/certs/netbox-selfsigned.crt;
ssl_certificate_key /etc/pki/tls/private/netbox-selfsigned.key;
```

See [Security Hardening](/kismetgerald/netbox-offline-installer/wiki/05-%E2%80%90-Security-Hardening) for complete SSL/TLS configuration guide.

---

### How do I integrate NetBox with LDAP or Active Directory?

**Answer:**

**LDAP/AD integration is planned for Phase 2.5 (future enhancement).**

**Current status:**
- ❌ Not yet implemented in the installer
- ✅ NetBox supports LDAP/AD natively (via django-auth-ldap)
- 📅 Planned for future release (LDAP/AD and OIDC/Keycloak integration)

**Manual LDAP integration (advanced users):**

If you need LDAP/AD authentication now, you can configure it manually:

**Step 1: Install django-auth-ldap**
```bash
cd /opt/netbox
source venv/bin/activate
pip install django-auth-ldap python-ldap
```

**Step 2: Configure NetBox**
```bash
# Edit configuration
sudo vi /opt/netbox/netbox/netbox/configuration.py
```

**Add LDAP settings:**
```python
import ldap
from django_auth_ldap.config import LDAPSearch, GroupOfNamesType

# LDAP server configuration
AUTH_LDAP_SERVER_URI = "ldaps://dc.example.com"

# Bind credentials
AUTH_LDAP_BIND_DN = "CN=netbox-bind,OU=Service Accounts,DC=example,DC=com"
AUTH_LDAP_BIND_PASSWORD = "bind-account-password"

# User search
AUTH_LDAP_USER_SEARCH = LDAPSearch(
    "OU=Users,DC=example,DC=com",
    ldap.SCOPE_SUBTREE,
    "(sAMAccountName=%(user)s)"
)

# Attribute mapping
AUTH_LDAP_USER_ATTR_MAP = {
    "first_name": "givenName",
    "last_name": "sn",
    "email": "mail"
}

# Group-based permissions (optional)
AUTH_LDAP_GROUP_SEARCH = LDAPSearch(
    "OU=Groups,DC=example,DC=com",
    ldap.SCOPE_SUBTREE,
    "(objectClass=group)"
)

AUTH_LDAP_GROUP_TYPE = GroupOfNamesType()

# Map LDAP groups to Django groups
AUTH_LDAP_REQUIRE_GROUP = "CN=NetBox Users,OU=Groups,DC=example,DC=com"

# Auto-create user accounts
AUTH_LDAP_ALWAYS_UPDATE_USER = True

# Enable LDAP authentication backend
REMOTE_AUTH_BACKEND = 'django_auth_ldap.backend.LDAPBackend'
```

**Step 3: Restart NetBox**
```bash
sudo systemctl restart netbox netbox-rq
```

**Step 4: Test LDAP login**
- Navigate to NetBox web interface
- Log in with Active Directory username and password
- User account should be auto-created on first login

**Troubleshooting LDAP:**
```bash
# Enable LDAP debug logging
# Edit /opt/netbox/netbox/netbox/configuration.py
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'class': 'logging.FileHandler',
            'filename': '/var/log/netbox/ldap.log',
        },
    },
    'loggers': {
        'django_auth_ldap': {
            'handlers': ['file'],
            'level': 'DEBUG',
        },
    },
}

# Check logs
sudo tail -f /var/log/netbox/ldap.log
```

**Phase 2.5 plans:**
When implemented, the installer will:
- ✅ Prompt for LDAP/AD settings during installation
- ✅ Auto-install django-auth-ldap package
- ✅ Generate configuration automatically
- ✅ Support both interactive and config file modes
- ✅ Validate LDAP connectivity during setup
- ✅ Support OIDC/Keycloak as alternative (20% priority)

**Official NetBox LDAP documentation:**
https://netboxlabs.com/docs/netbox/en/stable/administration/authentication/ldap/

See [CLAUDE.md](https://github.com/kismetgerald/netbox-offline-installer/blob/master/CLAUDE.md) for roadmap and planned features.

---

## Backup Questions

### Where are backups stored?

**Answer:**

**Default backup location:**
```
/var/backup/netbox-offline-installer/
```

**Backup directory structure:**
```
/var/backup/netbox-offline-installer/
├── backup-20260110-040224-manual/
│   ├── metadata.txt                    # Backup information
│   ├── database/
│   │   └── database.sql.gz             # Compressed database dump (76K)
│   └── installation/
│       └── netbox-installation.tar.gz  # Installation directory tarball (106M)
├── backup-20260110-040544-pre-update/
│   ├── metadata.txt
│   ├── database/
│   │   └── database.sql.gz
│   └── installation/
│       └── netbox-installation.tar.gz
└── backup-20260111-143022-pre-rollback/
    ├── metadata.txt
    ├── database/
    │   └── database.sql.gz
    └── installation/
        └── netbox-installation.tar.gz
```

**Backup naming convention:**
```
backup-YYYYMMDD-HHMMSS-<type>

Examples:
- backup-20260110-040224-manual          (created manually)
- backup-20260110-040544-pre-update      (created before update)
- backup-20260110-143022-pre-uninstall   (created before uninstall)
- backup-20260111-043915-pre-rollback    (created before rollback)
```

**Metadata file contents:**
```
Backup Date: 2026-01-10 04:02:47 EST
NetBox Version: v4.4.9
Database Name: netbox
Database Size: 768 KB
Backup Size: 106 MB
Backup Type: manual
Created By: root
Hostname: rh9netbox
```

**Permissions:**
```bash
drwxr-x--- 2 root root 4.0K Jan 11 04:38 /var/backup/netbox-offline-installer/
```

**Why this location?**
- Standard Linux backup directory (`/var/backup/`)
- Persistent across reboots
- Separate from application files
- Protected by file permissions

**Disk space requirements:**
- Each backup: ~100-150 MB (varies with data size)
- Default retention: 3 backups
- Total: ~300-450 MB typical

---

### How large are backups?

**Answer:**

**Backup size breakdown:**

| Component | Typical Size | Compressed |
|-----------|--------------|------------|
| **Database dump** | 500-1500 KB | 50-150 KB (gzip) |
| **Installation directory** | 1.2 GB | 100-110 MB (tar.gz) |
| **Metadata file** | 1 KB | N/A |
| **Total per backup** | ~1.2 GB | ~100-110 MB |

**Size factors:**

**Database size:**
- Fresh installation: ~500 KB
- Small network (100 devices): ~2 MB
- Medium network (1,000 devices): ~50 MB
- Large network (10,000 devices): ~500 MB
- Compression ratio: ~10:1 (500 KB → 50 KB)

**Installation directory:**
- NetBox application: ~300 MB
- Python packages: ~600 MB
- Static files: ~100 MB
- Logs: ~50 MB (varies)
- Media uploads: 0-500 MB (varies with user uploads)
- Compression ratio: ~12:1 (1.2 GB → 100 MB)

**Growth over time:**

| Timeframe | Backups | Total Size |
|-----------|---------|------------|
| **Fresh installation** | 1 | ~100 MB |
| **After 1 week** | 3 | ~300 MB |
| **After 1 month** | 3 (retention limit) | ~330 MB (data grew) |
| **After 6 months** | 3 (retention limit) | ~450 MB (data grew) |

**Backup retention policy:**
- Default: Keep last **3 backups**
- Oldest backups automatically deleted when limit exceeded
- Exception: Source backup protected during rollback operations

**Disk space planning:**
```bash
# Check current backup disk usage
du -sh /var/backup/netbox-offline-installer/

# Example output:
312M    /var/backup/netbox-offline-installer/

# Recommendation: Reserve 500 MB - 1 GB for backups
```

**If backups consume too much space:**
```bash
# Delete old backups manually
sudo rm -rf /var/backup/netbox-offline-installer/backup-20260101-*

# Or adjust retention policy (future feature)
# Currently: Manual deletion only
```

See [Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Backup-and-Restore) for backup management details.

---

### Can I backup to external storage?

**Answer:**

**Short answer:** Not directly, but you can copy backups to external storage after creation.

**Current limitation:**
The installer creates backups locally at `/var/backup/netbox-offline-installer/`. There's no built-in option to backup directly to:
- Network file shares (NFS, CIFS/SMB)
- Cloud storage (S3, Azure Blob, etc.)
- Remote servers (SFTP, rsync)

**Workaround (manual copy):**

**Option 1: Copy to NFS share**
```bash
# Mount NFS share
sudo mount -t nfs backup-server:/exports/netbox /mnt/backup

# Create backup
sudo ./netbox-installer.sh backup

# Copy to NFS
sudo cp -r /var/backup/netbox-offline-installer/* /mnt/backup/

# Unmount
sudo umount /mnt/backup
```

**Option 2: Copy via SCP**
```bash
# Create backup
sudo ./netbox-installer.sh backup

# Copy to remote server
sudo scp -r /var/backup/netbox-offline-installer/backup-* \
  backup-user@backup-server:/backup/netbox/
```

**Option 3: Rsync to remote server**
```bash
# Create backup
sudo ./netbox-installer.sh backup

# Sync to remote server (incremental)
sudo rsync -avz --progress \
  /var/backup/netbox-offline-installer/ \
  backup-user@backup-server:/backup/netbox/
```

**Option 4: Automated script**
```bash
#!/bin/bash
# /usr/local/bin/netbox-backup-to-remote.sh

# Create backup
/path/to/netbox-installer.sh backup

# Copy to remote storage
rsync -avz --delete \
  /var/backup/netbox-offline-installer/ \
  backup-user@backup-server:/backup/netbox/

# Optional: Clean up local backups older than 7 days
find /var/backup/netbox-offline-installer/ -type d -mtime +7 -name "backup-*" -exec rm -rf {} \;
```

**Schedule with cron:**
```bash
# Add to root's crontab
sudo crontab -e

# Daily backup at 2 AM with remote copy
0 2 * * * /usr/local/bin/netbox-backup-to-remote.sh >> /var/log/netbox-backup.log 2>&1
```

**Best practices:**
- ✅ Keep at least one local backup for fast recovery
- ✅ Copy backups to remote storage for disaster recovery
- ✅ Test backup restoration periodically
- ✅ Encrypt backups if transferred over untrusted networks

**Future enhancement (Phase 2.6+):**
Planned support for:
- Direct backup to NFS/CIFS shares
- S3-compatible object storage
- Automatic rotation and retention on remote storage

See [Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Backup-and-Restore) for complete backup strategies.

---

### How do I restore a backup?

**Answer:**

**Use the rollback command:**

```bash
# Step 1: List available backups
sudo ./netbox-installer.sh list-backups

# Output:
# 1. backup-20260110-040224-manual
#    Date:    2026-01-10 04:02:24 EST
#    Size:    106M
#    Version: v4.4.8
#
# 2. backup-20260111-143022-pre-update
#    Date:    2026-01-11 14:30:22 EST
#    Size:    106M
#    Version: v4.4.9

# Step 2: Rollback to desired backup
sudo ./netbox-installer.sh rollback -b backup-20260110-040224-manual
```

**What gets restored:**

✅ **Database:**
- All NetBox data (devices, IP addresses, cables, etc.)
- User accounts and permissions
- Configuration stored in database
- Restored from compressed database dump

✅ **Installation directory:**
- NetBox application files
- Python virtual environment
- Configuration file (`configuration.py`)
- Static files (CSS, JavaScript, images)
- Media uploads (user-uploaded files)

✅ **Services:**
- Services restarted automatically
- No manual intervention needed

**What does NOT get restored:**

❌ **System packages:**
- PostgreSQL, Redis, Nginx remain as-is
- Python system packages unchanged

❌ **Systemd service files:**
- Service files remain in place
- No changes to systemd configuration

❌ **Nginx configuration:**
- Nginx config preserved
- Only NetBox application files restored

**Restoration process:**

1. **Pre-rollback safety backup** - Current state saved (in case you change your mind)
2. **Database drop** - Existing `netbox` database deleted
3. **Database recreate** - Fresh empty database created
4. **Database restore** - Backup dump loaded into database
5. **File restoration** - Installation directory replaced with backup
6. **Permission setting** - Correct ownership and permissions applied
7. **Service restart** - All NetBox services restarted
8. **Verification** - HTTP connectivity test

**Duration:** 10-15 minutes

**Important warnings:**

⚠️ **Data loss:** Any changes made after the backup will be lost
⚠️ **Downtime:** NetBox will be offline during restoration
⚠️ **Irreversible:** Database is completely replaced (not merged)

**Before restoration:**
1. Notify users of downtime
2. Verify backup timestamp (ensure you're restoring the right version)
3. Check disk space (need ~1 GB free for temporary files)

**After restoration:**
```bash
# Verify NetBox version
curl -s http://localhost/api/ | jq -r '.netbox-version'

# Check services
sudo systemctl status netbox netbox-rq

# Test web access
curl -I http://localhost
```

**Restore from external storage:**

If you copied backups to remote storage:

```bash
# Step 1: Copy backup back to local system
sudo scp -r backup-user@backup-server:/backup/netbox/backup-20260110-040224-manual \
  /var/backup/netbox-offline-installer/

# Step 2: Rollback as normal
sudo ./netbox-installer.sh rollback -b backup-20260110-040224-manual
```

See [Backup and Restore](/kismetgerald/netbox-offline-installer/wiki/04-%E2%80%90-Backup-and-Restore) for complete restoration procedures.

---

## Troubleshooting Questions

### Where are the logs?

**Answer:**

**Primary log file:**
```
/var/log/netbox-offline-installer.log
```

**This file contains:**
- All installer operations (install, update, backup, rollback, uninstall)
- Timestamped entries with log levels (INFO, WARN, ERROR)
- Command execution details
- Error messages and stack traces

**Additional log locations:**

**NetBox application logs:**
```bash
# Systemd journal (service logs)
sudo journalctl -u netbox -n 100

# Systemd journal (request queue)
sudo journalctl -u netbox-rq -n 100

# Follow logs in real-time
sudo journalctl -u netbox -f
```

**Nginx logs:**
```bash
# Access log (HTTP requests)
/var/log/nginx/access.log

# Error log (Nginx errors)
/var/log/nginx/error.log

# NetBox-specific access log
/var/log/nginx/netbox.access.log
```

**PostgreSQL logs:**
```bash
# PostgreSQL log directory
/var/lib/pgsql/15/data/log/

# Or via systemd journal
sudo journalctl -u postgresql-15 -n 100
```

**How to view logs:**

**Installer log:**
```bash
# View entire log
sudo less /var/log/netbox-offline-installer.log

# Show last 100 lines
sudo tail -100 /var/log/netbox-offline-installer.log

# Follow log in real-time
sudo tail -f /var/log/netbox-offline-installer.log

# Search for errors
sudo grep ERROR /var/log/netbox-offline-installer.log

# Search for specific session (by date)
sudo grep "2026-01-11" /var/log/netbox-offline-installer.log
```

**Service logs:**
```bash
# NetBox service (last 50 lines)
sudo journalctl -u netbox -n 50

# NetBox service (since today)
sudo journalctl -u netbox --since today

# NetBox service (errors only)
sudo journalctl -u netbox -p err

# NetBox service (follow in real-time)
sudo journalctl -u netbox -f
```

**Log rotation:**
The installer log file uses logrotate to prevent unlimited growth:
```bash
# Logrotate configuration
/etc/logrotate.d/netbox-offline-installer

# Rotated logs
/var/log/netbox-offline-installer.log.1        # Yesterday
/var/log/netbox-offline-installer.log.2.gz     # 2 days ago (compressed)
/var/log/netbox-offline-installer.log.3.gz     # 3 days ago (compressed)
```

See [Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System) for complete logging documentation.

---

### How do I enable debug logging?

**Answer:**

**Set the `LOG_LEVEL` environment variable to `DEBUG`:**

```bash
# Method 1: One-time debug logging
LOG_LEVEL=DEBUG sudo ./netbox-installer.sh install

# Method 2: Export for multiple commands
export LOG_LEVEL=DEBUG
sudo -E ./netbox-installer.sh install
sudo -E ./netbox-installer.sh update

# Method 3: Add to configuration file
echo 'LOG_LEVEL="DEBUG"' >> config/install.conf
sudo ./netbox-installer.sh install -c config/install.conf
```

**What debug logging shows:**

**Function entry/exit:**
```
DEBUG [2026-01-11 04:16:52] Entering function: install_python_packages
DEBUG [2026-01-11 04:18:07] Exiting function: install_python_packages (success)
```

**Command execution details:**
```
DEBUG [2026-01-11 04:16:53] Command: /opt/netbox/venv/bin/pip install --upgrade --force-reinstall --no-index --find-links=/tmp/netbox-offline-rhel9-v4.4.9/packages/wheels -r requirements.txt
DEBUG [2026-01-11 04:18:07] Command succeeded
```

**Variable values:**
```
DEBUG [2026-01-11 04:16:45] Manifest Python version: 3.11
DEBUG [2026-01-11 04:16:45] System Python version: 3.11.10
DEBUG [2026-01-11 04:16:45] Version match: yes
```

**Conditional logic:**
```
DEBUG [2026-01-11 04:25:30] Checking PostgreSQL service status
DEBUG [2026-01-11 04:25:30] Service postgresql-15 is active: yes
DEBUG [2026-01-11 04:25:30] Skipping service start (already running)
```

**When to use debug logging:**

✅ **Use DEBUG for:**
- Installation fails with unclear error messages
- Services start but web interface doesn't work
- Update or rollback behaves unexpectedly
- Investigating performance issues
- Reporting bugs to developers

❌ **Don't use DEBUG for:**
- Normal production installations (too much output)
- Automated deployments (slows down operations)
- Systems with limited disk space (large log files)

**Performance impact:**
- Installation time increases by ~5-10%
- Log file size increases by 3-5x (2 MB → 10 MB typical)
- More disk I/O during operation

**After troubleshooting:**
```bash
# Disable debug logging
unset LOG_LEVEL

# Or remove from config file
sed -i '/LOG_LEVEL/d' config/install.conf
```

See [Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System) for complete debug logging guide.

---

### What if NetBox services won't start?

**Answer:**

**Common causes and solutions:**

**1. Check service status:**
```bash
# Check all NetBox services
sudo systemctl status netbox
sudo systemctl status netbox-rq
sudo systemctl status nginx
sudo systemctl status postgresql-15
sudo systemctl status redis
```

**Look for:**
- `Active: failed` - Service failed to start
- `Active: inactive` - Service not running
- Exit codes and error messages

---

**2. Check service logs:**
```bash
# NetBox service logs (most recent)
sudo journalctl -u netbox -n 50

# Look for common errors:
# - ModuleNotFoundError (Python package missing)
# - OperationalError (database connection failed)
# - PermissionError (file permissions incorrect)
# - ImportError (configuration syntax error)
```

---

**3. Common issues and fixes:**

**Issue: Configuration syntax error**
```
ModuleNotFoundError: No module named 'netbox.configuration'
```

**Solution:**
```bash
# Test Python syntax
sudo python3 -m py_compile /opt/netbox/netbox/netbox/configuration.py

# Check for syntax errors
# Fix any reported issues
sudo vi /opt/netbox/netbox/netbox/configuration.py

# Restart service
sudo systemctl restart netbox
```

---

**Issue: Database connection failed**
```
django.db.utils.OperationalError: could not connect to server: Connection refused
```

**Solution:**
```bash
# Check PostgreSQL service
sudo systemctl status postgresql-15

# Start if stopped
sudo systemctl start postgresql-15

# Test database connection
sudo -u netbox psql -h 127.0.0.1 -U netbox -d netbox -c "SELECT 1;"

# Check database password in configuration
sudo grep PASSWORD /opt/netbox/netbox/netbox/configuration.py

# Restart NetBox
sudo systemctl restart netbox
```

---

**Issue: File permissions incorrect**
```
PermissionError: [Errno 13] Permission denied: '/opt/netbox/...'
```

**Solution:**
```bash
# Fix ownership
sudo chown -R netbox:netbox /opt/netbox

# Fix permissions
sudo find /opt/netbox -type d -exec chmod 755 {} \;
sudo find /opt/netbox -type f -exec chmod 640 {} \;

# Fix executable scripts
sudo chmod 755 /opt/netbox/venv/bin/*

# Restart NetBox
sudo systemctl restart netbox
```

---

**Issue: Port already in use**
```
OSError: [Errno 98] Address already in use
```

**Solution:**
```bash
# Check what's using port 8001
sudo netstat -tlnp | grep 8001

# Or
sudo lsof -i :8001

# Kill conflicting process
sudo kill <PID>

# Restart NetBox
sudo systemctl restart netbox
```

---

**Issue: SELinux blocking execution**
```
avc: denied { execute } for comm="gunicorn" ...
```

**Solution:**
```bash
# Check SELinux denials
sudo ausearch -m avc -ts recent

# Fix SELinux contexts
sudo restorecon -Rv /opt/netbox

# Apply custom policy if needed
sudo semanage fcontext -a -t httpd_sys_script_exec_t "/opt/netbox/venv/bin/.*"
sudo restorecon -Rv /opt/netbox/venv/bin

# Restart NetBox
sudo systemctl restart netbox
```

---

**4. Full service restart sequence:**
```bash
# Stop all services
sudo systemctl stop netbox netbox-rq nginx

# Start dependencies
sudo systemctl start postgresql-15 redis

# Start NetBox services
sudo systemctl start netbox
sudo systemctl start netbox-rq
sudo systemctl start nginx

# Check status
sudo systemctl status netbox netbox-rq nginx
```

---

**5. Reset to known-good state:**

If all else fails, rollback to a working backup:

```bash
# List backups
sudo ./netbox-installer.sh list-backups

# Rollback to last known-good backup
sudo ./netbox-installer.sh rollback -b backup-YYYYMMDD-HHMMSS-<type>
```

See [Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/09-%E2%80%90-Troubleshooting) for comprehensive service troubleshooting.

---

### How do I uninstall NetBox?

**Answer:**

**Use the uninstall command:**

```bash
# Navigate to installer directory
cd /path/to/netbox-installer

# Run uninstall
sudo ./netbox-installer.sh uninstall
```

**Interactive prompts:**
```
Create a final backup before uninstalling? (y/n): y
[INFO] Creating final backup...
[SUCCESS] Backup created: backup-20260111-143022-pre-uninstall

Are you sure you want to uninstall NetBox? (yes/no): yes

Delete NetBox backups? (y/n): n
[INFO] Backups preserved in /var/backup/netbox-offline-installer/
```

**What gets removed:**
- ✅ NetBox installation directory (`/opt/netbox/`)
- ✅ PostgreSQL `netbox` database and user
- ✅ System user `netbox`
- ✅ Systemd service files
- ✅ Nginx configuration
- ✅ SELinux contexts
- ✅ FAPolicyD trust rules

**What gets preserved:**
- ⚠️ PostgreSQL, Redis, Nginx services (may be used by other apps)
- ⚠️ System packages (python3, gcc, etc.)
- ⚠️ Installer package directory
- ⚠️ Backups (optional - you can choose to keep or delete)

**Duration:** 2-5 minutes

**Verification after uninstall:**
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
```

**Reinstalling after uninstall:**

**Fresh installation:**
```bash
sudo ./netbox-installer.sh install
```

**Restore from pre-uninstall backup:**
```bash
sudo ./netbox-installer.sh rollback -b backup-20260111-143022-pre-uninstall
```

**Silent uninstall (scripted):**
```bash
# No prompts, keep backups
yes | sudo ./netbox-installer.sh uninstall --keep-backups

# No prompts, delete backups
yes | sudo ./netbox-installer.sh uninstall
```

See [Uninstall Process](/kismetgerald/netbox-offline-installer/wiki/11-%E2%80%90-Uninstall-Process) for complete uninstall guide.

---

## Related Documentation

- **[Home](/kismetgerald/netbox-offline-installer/wiki/Home)** - Project overview and quick start
- **[Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide)** - Complete installation instructions
- **[Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/09-%E2%80%90-Troubleshooting)** - Common issues and solutions
- **[API Reference](/kismetgerald/netbox-offline-installer/wiki/03-%E2%80%90-API-Reference)** - Command-line interface documentation

---

**Still have questions?** Open an issue on [GitHub](https://github.com/kismetgerald/netbox-offline-installer/issues).
