# STIG Compliance

**Purpose:** Understand DISA STIG assessment and RMF compliance features

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)

---

## Table of Contents

- [Overview](#overview)
- [What is STIG?](#what-is-stig)
- [Evaluate-STIG Tool](#evaluate-stig-tool)
- [Integration Setup](#integration-setup)
- [STIG Scan Workflow](#stig-scan-workflow)
- [Report Interpretation](#report-interpretation)
- [RMF/JSIG Compliance](#rmfjsig-compliance)
- [Common STIG Findings](#common-stig-findings)
- [Related Pages](#related-pages)

---

## Overview

The NetBox Offline Installer is designed to work on **STIG-hardened RHEL systems** used in government, military, and high-security environments. It includes optional integration with Evaluate-STIG for automated compliance scanning.

### Why STIG Matters

**Scenario without STIG compliance:**
- IT installs software on production server
- Security auditor finds 200+ vulnerabilities
- System fails security review
- Must remediate all findings before approval
- Weeks of delays

**Scenario with STIG compliance:**
- IT installs on STIG-hardened baseline
- Automated scan shows 10-20 findings (normal for any installation)
- Security team reviews findings
- Minor remediations completed quickly
- System approved in days

### Installer's STIG Features

```mermaid
graph TB
    Baseline[STIG Baseline Scan<br/>Before Installation]
    Install[NetBox Installation<br/>On STIG-Hardened RHEL]
    Post[Post-Install STIG Scan<br/>After Installation]
    Compare[Comparison Report<br/>New Findings Only]
    Review[Security Review<br/>Assess New Findings]

    Baseline --> Install
    Install --> Post
    Baseline --> Compare
    Post --> Compare
    Compare --> Review
```

**What this means:** You can prove that NetBox installation didn't break existing STIG compliance.

---

## What is STIG?

### STIG Definition

**STIG (Security Technical Implementation Guide)** is a configuration standard developed by DISA (Defense Information Systems Agency) to secure information systems.

**Think of STIG like this:**
- **Without STIG:** Admin configures system based on experience → inconsistent security
- **With STIG:** Admin follows checklist of 300+ security requirements → consistent, proven security

### STIG Categories

Findings are categorized by severity:

| Category | Severity | Description | Example |
|----------|----------|-------------|---------|
| **CAT I** | High | Vulnerabilities that allow immediate system compromise | Default passwords, unnecessary services exposed |
| **CAT II** | Medium | Vulnerabilities that could lead to compromise | Weak permissions, missing logging |
| **CAT III** | Low | Vulnerabilities that reduce defense-in-depth | Missing security banners, outdated documentation |

### RHEL STIG Versions

| RHEL Version | STIG Version | Status |
|--------------|--------------|--------|
| RHEL 8.10 | v1r13 | ✅ Available (sunset pending) |
| RHEL 9.x | v2r1+ | ✅ Available |
| RHEL 10.x | Not released | ⏳ Pending DISA release |

**Important:** RHEL 10 support is deferred until DISA releases STIG profiles (typically 3-6 months after OS release).

### STIG Hardening Process

**Typical workflow:**

1. **Install RHEL** (minimal installation)
2. **Apply DISA STIG profile** using:
   - OpenSCAP (automated)
   - Ansible playbooks
   - Manual remediation scripts
3. **Verify compliance** with Evaluate-STIG
4. **Install applications** (like NetBox)
5. **Re-scan** to assess impact
6. **Document exceptions** for security team

**Example STIG requirements:**
- Password complexity (min 15 characters, complexity rules)
- Account lockout after 3 failed attempts
- SELinux must be Enforcing
- FAPolicyD must be enabled
- No unnecessary services running
- All packages from trusted repositories
- Audit logging enabled
- File permissions follow least privilege

---

## Evaluate-STIG Tool

### What is Evaluate-STIG?

**Evaluate-STIG** is DISA's official tool for assessing STIG compliance. It:

- ✅ Scans system configuration
- ✅ Compares against STIG checklist
- ✅ Generates detailed compliance reports
- ✅ Identifies findings by category (CAT I/II/III)
- ✅ Provides remediation guidance

**What is Evaluate-STIG NOT?**
- ❌ Not a remediation tool (only assesses, doesn't fix)
- ❌ Not a vulnerability scanner (checks configuration, not vulnerabilities)
- ❌ Not a replacement for security reviews (assists, doesn't replace human judgment)

### Why Not Bundled with Installer?

**Licensing restrictions:**
- Evaluate-STIG has U.S. Government distribution restrictions
- Must be downloaded directly from DISA (requires CAC/ECA or approval)
- Cannot be redistributed in open-source projects

**How to obtain:**
1. Visit: https://public.cyber.mil/stigs/
2. Navigate to: **Automation** → **STIG Viewer & Evaluate-STIG**
3. Download for your platform (Linux x64)
4. Extract to a location (e.g., `/opt/evaluate-stig/`)

### Evaluate-STIG Structure

After extraction:

```
/opt/evaluate-stig/
├── Evaluate-STIG          # Main executable
├── StigViewer.jar         # GUI viewer
├── StigLibrary/           # STIG definitions
│   ├── RHEL_8_STIG.xml
│   ├── RHEL_9_STIG.xml
│   └── ...
└── Documentation/         # User guides
```

### Testing Evaluate-STIG

Verify it works:

```bash
cd /opt/evaluate-stig
sudo ./Evaluate-STIG --help

# Should show:
Evaluate-STIG CLI version X.X
Usage: Evaluate-STIG [options]
...
```

---

## Integration Setup

### Configuration Options

The installer supports three STIG scanning modes:

#### 1. Automatic Mode (`auto`)

**Recommended for most users**

```bash
# In config/install.conf:
EVALUATE_STIG_PATH="/opt/evaluate-stig"
ENABLE_STIG_SCAN="auto"
STIG_REPORT_DIR="/var/backup/netbox-offline-installer/stig-reports"
```

**What happens:**
- Installer checks if Evaluate-STIG exists at specified path
- If found: Runs baseline scan → installs NetBox → runs post-install scan → generates comparison
- If not found: Logs info message, continues without scanning

**Best for:**
- ✅ Systems where Evaluate-STIG may or may not be installed
- ✅ Automated deployments across multiple systems
- ✅ Testing environments

#### 2. Enabled Mode (`yes`)

**Strict compliance required**

```bash
EVALUATE_STIG_PATH="/opt/evaluate-stig"
ENABLE_STIG_SCAN="yes"
STIG_REPORT_DIR="/var/backup/netbox-offline-installer/stig-reports"
```

**What happens:**
- Installer checks if Evaluate-STIG exists
- If found: Runs scans as normal
- If not found: **Installation aborts with error**

**Best for:**
- ✅ Production systems with mandatory STIG compliance
- ✅ Environments where STIG scanning is policy requirement
- ✅ When you want to enforce scanning

#### 3. Disabled Mode (`no`)

**Skip all STIG scanning**

```bash
ENABLE_STIG_SCAN="no"
```

**What happens:**
- Installer skips all STIG-related operations
- No baseline scan, no post-install scan
- Installation proceeds normally

**Best for:**
- ✅ Non-STIG environments (commercial, home lab)
- ✅ Development/testing where compliance not needed
- ✅ When Evaluate-STIG not available

### Default Paths

If you don't specify paths, the installer uses:

```bash
# Defaults in config/defaults.conf:
EVALUATE_STIG_PATH="/opt/evaluate-stig"
ENABLE_STIG_SCAN="auto"
STIG_REPORT_DIR="/var/backup/netbox-offline-installer/stig-reports"
```

---

## STIG Scan Workflow

### When Scans Run

STIG scans happen at two key points:

1. **Baseline scan** - Before NetBox installation
2. **Post-install scan** - After NetBox installation completes

### Baseline Scan

**Purpose:** Capture current STIG compliance state before changes

**When:** During installation pre-flight checks

**Output:**
```
[INFO] STIG compliance scanning enabled
[INFO] Evaluate-STIG found at: /opt/evaluate-stig
[INFO] Running baseline STIG scan...
[INFO] This may take 5-10 minutes...
[INFO] Baseline scan in progress...
[SUCCESS] Baseline scan complete
[INFO] Baseline report: /var/backup/.../stig-baseline-20260112-140530.xml
```

**What's captured:**
- All STIG checks (300+ requirements)
- Current system configuration
- Existing compliance issues
- Existing security posture

### Post-Install Scan

**Purpose:** Assess STIG compliance after NetBox installation

**When:** After NetBox installation, before final success message

**Output:**
```
[INFO] Running post-installation STIG scan...
[INFO] This may take 5-10 minutes...
[INFO] Post-install scan in progress...
[SUCCESS] Post-install scan complete
[INFO] Post-install report: /var/backup/.../stig-postinstall-20260112-160745.xml
```

**What's captured:**
- All STIG checks again
- Changes introduced by NetBox installation
- New findings (if any)
- Updated security posture

### Comparison Report

**Purpose:** Show ONLY the findings introduced by NetBox installation

**Generated:** Automatically after post-install scan

**Output:**
```
[INFO] Generating STIG comparison report...
[SUCCESS] Comparison report generated
[INFO] Report location: /var/backup/.../stig-comparison-20260112-160800.txt

STIG Scan Summary:
- Baseline findings: 15
- Post-install findings: 18
- New findings: 3 (caused by NetBox installation)
- Resolved findings: 0

New findings should be reviewed with security team.
```

**What's in comparison report:**
- List of new findings (what NetBox changed)
- Finding IDs and descriptions
- Severity categories
- Recommendations for remediation

### Report Storage

All reports stored in structured directory:

```
/var/backup/netbox-offline-installer/stig-reports/
├── stig-baseline-20260112-140530.xml
├── stig-postinstall-20260112-160745.xml
├── stig-comparison-20260112-160800.txt
└── stig-summary.log
```

**File descriptions:**
- **baseline XML:** Full STIG checklist before installation
- **postinstall XML:** Full STIG checklist after installation
- **comparison TXT:** Human-readable summary of changes
- **summary LOG:** Installation summary with key metrics

### Scan Duration

**How long do scans take?**

Typical durations:
- RHEL 8: 5-8 minutes per scan
- RHEL 9: 4-6 minutes per scan
- RHEL 10: 5-7 minutes per scan (when available)

**Factors affecting duration:**
- System performance (CPU, disk speed)
- Number of STIG checks (varies by RHEL version)
- SELinux status (enforcing vs permissive)

**Installation timeline with STIG:**
```
Total installation: ~40 minutes (was ~20 without STIG)
├── Pre-flight checks: 2 min
├── Baseline STIG scan: 6 min
├── System packages: 2 min
├── PostgreSQL setup: 3 min
├── NetBox installation: 8 min
├── Database migrations: 5 min
├── Security hardening: 6 min
├── Post-install STIG scan: 6 min
└── Final verification: 2 min
```

---

## Report Interpretation

### Reading Comparison Reports

Example comparison report:

```
=================================================================
STIG Compliance Comparison Report
Generated: 2026-01-12 16:08:00 EST
=================================================================

BASELINE SCAN (Before NetBox Installation)
Scan Date: 2026-01-12 14:05:30 EST
Total Findings: 15
  - CAT I (High):   0
  - CAT II (Medium): 12
  - CAT III (Low):   3

POST-INSTALL SCAN (After NetBox Installation)
Scan Date: 2026-01-12 16:07:45 EST
Total Findings: 18
  - CAT I (High):   0
  - CAT II (Medium): 14
  - CAT III (Low):   4

=================================================================
NEW FINDINGS (Introduced by NetBox Installation)
=================================================================

[CAT II] RHEL-09-432010
Title: RHEL 9 must restrict access to the kernel message buffer
Current: Non-privileged users can access kernel logs via dmesg
Recommended: Restrict dmesg to privileged users only
Status: OPEN
NetBox Impact: NetBox does not require dmesg access

[CAT II] RHEL-09-651010
Title: RHEL 9 must have a system firewall enabled
Current: firewalld not configured for nginx ports
Recommended: Allow ports 80/443 in firewall
Status: OPEN
NetBox Impact: NetBox accessible but firewall not updated

[CAT III] RHEL-09-213040
Title: RHEL 9 must display security banner on login
Current: /etc/issue missing security notice
Recommended: Add DoD security banner
Status: OPEN
NetBox Impact: NetBox does not affect login banners

=================================================================
RECOMMENDATIONS
=================================================================

1. Review new findings with security team
2. Document exceptions for findings that cannot be remediated
3. Implement recommendations for CAT I and CAT II findings
4. Update system documentation with changes

For detailed remediation guidance, see:
/var/backup/netbox-offline-installer/stig-reports/stig-postinstall-20260112-160745.xml
```

### Understanding Finding IDs

**Format:** `RHEL-09-XXXXXX`

- `RHEL-09` = RHEL 9 STIG
- `XXXXXX` = Unique finding ID

**ID ranges:**
- `1XXXXX` - General security
- `2XXXXX` - Account management
- `3XXXXX` - Audit and logging
- `4XXXXX` - System configuration
- `5XXXXX` - File permissions
- `6XXXXX` - Network configuration

### Common NetBox-Related Findings

#### Finding: Firewall Not Configured

**Finding ID:** RHEL-09-651010

**Description:** NetBox requires HTTP/HTTPS ports open, but firewall not updated

**Remediation:**
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

**Exception justification:** "HTTP/HTTPS ports required for NetBox web interface accessibility. Network access controlled by ALLOWED_HOSTS configuration."

#### Finding: Additional System User Created

**Finding ID:** RHEL-09-231015

**Description:** New system user `netbox` created outside baseline

**Remediation:** Document as expected

**Exception justification:** "System user 'netbox' required for NetBox application to run with least privilege. User has restricted permissions (no sudo, no login shell)."

#### Finding: New Services Installed

**Finding ID:** RHEL-09-252010

**Description:** systemd services (netbox, netbox-rq, nginx, postgresql) not in baseline

**Remediation:** Document as expected

**Exception justification:** "Services required for NetBox operation. All services run as non-privileged users with appropriate security contexts (SELinux, FAPolicyD)."

---

## RMF/JSIG Compliance

### Risk Management Framework (RMF)

**RMF** is the DoD's process for integrating security into systems.

**Six RMF Steps:**

1. **Categorize** - Determine system impact level (Low/Moderate/High)
2. **Select** - Choose security controls based on impact level
3. **Implement** - Apply security controls (this installer helps here)
4. **Assess** - Verify controls work (STIG scans help here)
5. **Authorize** - Get ATO (Authority to Operate) from security team
6. **Monitor** - Continuous monitoring (logging helps here)

### How Installer Supports RMF

**Implement Step:**
- ✅ Installs NetBox with security hardening
- ✅ Applies SELinux policies
- ✅ Configures FAPolicyD trust rules
- ✅ Sets file permissions appropriately
- ✅ Generates strong passwords
- ✅ Enables audit logging

**Assess Step:**
- ✅ Runs baseline STIG scan
- ✅ Runs post-install STIG scan
- ✅ Generates comparison reports
- ✅ Documents configuration changes

**Monitor Step:**
- ✅ Syslog-compliant logging
- ✅ Audit trail of all actions
- ✅ Log retention for review

### Documentation for ATO Package

The installer generates artifacts useful for ATO packages:

**Installation Logs:**
```
/var/log/netbox-installer/netbox-installer-YYYYMMDD-HHMMSS.log
```
- Timestamped operations
- Configuration changes
- Security settings applied

**STIG Reports:**
```
/var/backup/netbox-offline-installer/stig-reports/
```
- Baseline compliance state
- Post-install compliance state
- Comparison showing impact

**Configuration Files:**
```
/opt/netbox/netbox/netbox/configuration.py
```
- NetBox settings
- Database configuration
- Security settings (SECRET_KEY, ALLOWED_HOSTS)

**Service Definitions:**
```
/etc/systemd/system/netbox.service
/etc/systemd/system/netbox-rq.service
```
- Service configurations
- User/group settings
- Security restrictions

### JSIG Compliance

**JSIG (Joint Special Access Program Implementation Guide)** adds requirements beyond standard RMF.

**Additional JSIG requirements typically include:**
- Enhanced audit logging (installer provides)
- No external network connections during install (installer is offline)
- All software from approved sources (offline packages verified)
- Detailed documentation (logs provide)
- Non-repudiation (timestamps and user tracking)

**Installer features supporting JSIG:**
- ✅ Completely offline operation (no internet required)
- ✅ All packages bundled and checksummed
- ✅ Comprehensive logging with timestamps
- ✅ User accountability (actions logged)
- ✅ Immutable logs (written as root, netbox can't modify)

---

## Common STIG Findings

### Findings That Are Expected

These findings are **normal and acceptable** after NetBox installation:

#### New System User

**Finding:** Additional user account created (`netbox`)

**Why it happens:** NetBox runs as dedicated system user (least privilege)

**Remediation:** Document as intended behavior

**Documentation template:**
```
Exception Request: New System User 'netbox'

Justification:
- Required for NetBox application operation
- Follows principle of least privilege
- User has no login shell (/sbin/nologin)
- User has no sudo privileges
- User restricted to /opt/netbox/ directory

Risk: LOW - User cannot be used for unauthorized access
```

#### New Services

**Finding:** systemd services not in baseline

**Why it happens:** NetBox, Gunicorn, nginx services added

**Remediation:** Document as intended behavior

**Documentation template:**
```
Exception Request: New Services (netbox, netbox-rq, nginx)

Justification:
- Required for NetBox web application
- Services run as non-privileged user (netbox)
- SELinux policies applied
- FAPolicyD trust rules configured
- Services managed by systemd (logging, restart policies)

Risk: LOW - Services properly secured and monitored
```

#### Firewall Configuration

**Finding:** Firewall rules missing for HTTP/HTTPS

**Why it happens:** Installer doesn't modify firewall (organization policy may vary)

**Remediation:** Add firewall rules manually

**Commands:**
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

### Findings That Need Attention

These findings **should be remediated:**

#### PostgreSQL Not Hardened

**Finding:** PostgreSQL configuration doesn't follow STIG guidance

**Why it happens:** Default PostgreSQL settings prioritize functionality over security

**Remediation:** Apply PostgreSQL STIG settings

**Actions:**
1. Review PostgreSQL STIG (separate from RHEL STIG)
2. Adjust postgresql.conf settings
3. Tighten pg_hba.conf rules
4. Enable PostgreSQL audit logging

#### SELinux Contexts Missing

**Finding:** Some files missing SELinux contexts

**Why it happens:** Timing issue or incomplete policy application

**Remediation:** Restore contexts

**Commands:**
```bash
restorecon -Rv /opt/netbox/
```

#### Weak SSL/TLS Configuration

**Finding:** Using self-signed certificate or weak ciphers

**Why it happens:** Self-signed mode is for testing only

**Remediation:** Use production certificate and strong ciphers

**Actions:**
1. Obtain certificate from approved CA
2. Configure user-provided SSL mode
3. Verify strong cipher suites enabled

---

## Related Pages

### Security & Compliance
- [06 ‐ Security Hardening](/kismetgerald/netbox-offline-installer/wiki/06-%E2%80%90-Security-Hardening) - Security features overview
- [07 ‐ Database Modes](/kismetgerald/netbox-offline-installer/wiki/07-%E2%80%90-Database-Modes) - Database security

### Getting Started
- [01 ‐ Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide) - Initial installation procedures
- [02 ‐ Configuration Reference](/kismetgerald/netbox-offline-installer/wiki/02-%E2%80%90-Configuration-Reference) - STIG configuration options

### Troubleshooting
- [10 ‐ Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/10-%E2%80%90-Troubleshooting) - STIG-related issues
- [12 ‐ Logging System](/kismetgerald/netbox-offline-installer/wiki/12-%E2%80%90-Logging-System) - Audit logging

### Reference
- [13 ‐ FAQs](/kismetgerald/netbox-offline-installer/wiki/13-%E2%80%90-FAQs) - Compliance questions
- [14 ‐ Release Notes](/kismetgerald/netbox-offline-installer/wiki/14-%E2%80%90-Release-Notes) - STIG compliance updates

---

[← Back to Home](/kismetgerald/netbox-offline-installer/wiki)
