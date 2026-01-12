# Welcome to the netbox-offline-installer wiki!

As alluded to in the [README](https://github.com/kismetgerald/netbox-offline-installer), this is a comprehensive offline installation solution for NetBox Community Edition on RHEL 8/9 air-gapped networks. It is designed, initially, for secure, STIG-compliant environments requiring full lifecycle management.  However, I am hopeful that - with community support - we can expand its scope to a wider audience in non-air-gapped environments that are just looking for a single installation solution for the entire technology stack that is NetBox.


This Wiki is still under construction, so new pages are being added.  Please check back again, in case something you're looking for isn't up yet.  Thanks again for showing interest, I hope you find some use.  

## What is NetBox?

NetBox is an open-source tool for managing and documenting computer networks. Think of it as a central database where you can track:
- IP addresses and subnets
- Network devices (routers, switches, servers)
- Cables and connections
- Data center racks and equipment

This installer helps you set up NetBox on systems that **have no internet access** (called "air-gapped" systems), which is common in secure government and corporate environments.

## About This Project

NetBox Offline Installer provides complete lifecycle management for NetBox in secure, air-gapped environments. All dependencies are bundled offline, enabling installation on systems with no internet connectivity.

**What does "offline" mean?**
You build a package on a system with internet access, then transfer it to your secure network where systems don't have internet. Everything NetBox needs is included in the package.

**Current Version:** v0.0.1

**Supported Operating Systems:** RHEL 8.10, RHEL 9.x

**NetBox Version:** 4.4.x

**License:** MIT (free and open source)

## Quick Navigation

### Getting Started
- **[Installation Guide](01-%E2%80%90-Installation-Guide)** - Complete installation instructions from build to deployment
- **[Configuration Reference](02-%E2%80%90-Configuration-Reference)** - All configuration options explained
- **[Quick Start Example](#quick-start)** - Get NetBox running in 30 minutes

### Managing NetBox
- **[Update & Rollback](03-%E2%80%90-Update-and-Rollback)** - Upgrade NetBox versions and rollback when needed
- **[Backup & Restore](04-%E2%80%90-Backup-and-Restore)** - Backup strategies and disaster recovery
- **[Uninstall Process](Uninstall-Process)** - Complete NetBox removal procedures

### Security & Compliance
- **[Security Hardening](05-%E2%80%90-Security-Hardening)** - SELinux, FAPolicyD, SSL/TLS, and credential management
- **[STIG Compliance](08-%E2%80%90-STIG-Compliance)** - DISA STIG assessment and RMF requirements
- **[Database Modes](06-%E2%80%90-Database-Modes)** - Local vs remote PostgreSQL configuration

### Advanced Topics
- **[VM Snapshots](07-%E2%80%90-VM-Snapshots)** - VMware and XCP-ng integration
- **[Troubleshooting](09-%E2%80%90-Troubleshooting)** - Common issues and solutions
- **[API Reference](10-%E2%80%90-API-Reference)** - Command-line interface and scripting
- **[Logging System](12-%E2%80%90-Logging-System)** - Log format, levels, and debugging

### Reference
- **[FAQ](13-%E2%80%90-FAQ)** - Frequently asked questions
- **[Release Notes](14-%E2%80%90-Release-Notes)** - Version history and changes

---


## Quick Start

Get NetBox running on an air-gapped RHEL system in three phases:

### Phase 1: Build Package (Online System)

**Where:** On a RHEL system with internet access

**What:** Downloads all NetBox files and packages them for offline use

```bash
# On internet-connected RHEL 8/9 system
sudo ./netbox-installer.sh build

# Output: ./dist/netbox-offline-rhel9-v4.4.9.tar.gz
```

**Time Required:** 2-5 minutes

### Phase 2: Transfer Package

**How:** Transfer the package to your air-gapped system via:
- USB drive or external hard drive
- Internal file server or network share
- Any approved file transfer method for your organization

**File Size:**
- RHEL 9: ~191MB
- RHEL 8: ~203MB


### Phase 3: Install NetBox (Offline System)

**Where:** On your air-gapped RHEL system

**What:** Installs and configures NetBox completely offline

```bash
# On air-gapped RHEL 8/9 system
tar -xzf netbox-offline-rhel9-v4.4.9.tar.gz
cd netbox-offline-rhel9-v4.4.9
sudo ./netbox-installer.sh install -p .
```

**Time Required:** ~20 minutes

**Result:** NetBox accessible at `http://your-server-ip/` with a secure, fully configured installation.

See [Installation Guide](01-%E2%80%90-Installation-Guide) for detailed step-by-step instructions.

---


## Key Features

### Offline-First Architecture
- **Complete Dependency Bundling**: All RPMs, Python packages, and NetBox source code included
- **No Internet Required**: Installation works on completely air-gapped systems
- **OS-Specific Packages**: RHEL 8 and RHEL 9 packages optimized for each platform

**Why this matters:** In secure environments, you can't just download packages from the internet during installation. Everything is pre-downloaded and verified.

### Full Lifecycle Management
- **Build**: Create offline packages on internet-connected systems
- **Install**: Deploy NetBox with automatic configuration
- **Update**: Upgrade to new NetBox versions with automatic backups
- **Rollback**: Restore previous versions from backup
- **Uninstall**: Complete removal with optional data preservation

**What is lifecycle management?** It means managing NetBox from initial installation through updates and eventual removal, with safe ways to undo changes.

### Security & Compliance
- **SELinux Integration**: Automatic security policy configuration in enforcing mode
- **FAPolicyD Support**: Application whitelisting for enhanced security
- **STIG Hardening**: Compatible with DISA STIG-hardened RHEL environments
- **Credential Security**: Never stores plaintext passwords, automatic log sanitization
- **Audit Logging**: Syslog-compliant logs for RMF/JSIG compliance

**What are these security features?**
- **SELinux**: Built-in RHEL security that restricts what programs can do
- **FAPolicyD**: Only allows trusted programs to run
- **STIG**: Government security standards for hardening systems
- **Audit Logging**: Detailed records of all actions for compliance reviews

### Backup & Restore
- **Automatic Backups**: Created before installation, updates, and rollbacks
- **Manual Backups**: On-demand backup creation anytime
- **Retention Policy**: Configurable (default: keep last 3 backups)
- **Complete Restoration**: Database, files, and configuration all preserved

**Why backups matter:** If an update goes wrong or you need to recover from a problem, backups let you restore NetBox to a previous working state.

### Database Flexibility
- **Local PostgreSQL**: Automatic installation and configuration on the same server
- **Remote Database**: Use an existing PostgreSQL server on another system
- **Version Detection**: Automatically uses PostgreSQL 15 for RHEL 8/9
- **Authentication**: Both password and certificate-based authentication supported

**What is PostgreSQL?** It's the database where NetBox stores all your network data (IP addresses, devices, etc.). You can install it locally (easier) or use an existing database server (more complex but more flexible).

---

## Supported Platforms

### Production Ready ✅

**Red Hat Enterprise Linux 9.x** (Recommended)
- Python 3.11, PostgreSQL 15
- Package size: ~191MB
- Tested on RHEL 9.6
- Best choice for new installations

**Red Hat Enterprise Linux 8.10** (Legacy support)
- Python 3.11, PostgreSQL 15
- Package size: ~203MB
- Tested on RHEL 8.10 with DISA STIG v1r13
- **Note:** RHEL 8 reaches end-of-life when DISA STIGs are sunset

**Which should I use?**
- New installations: Use RHEL 9
- Existing RHEL 8 systems: You can use RHEL 8, but plan to migrate to RHEL 9
- **Important:** You must build the package on the same RHEL version you'll install it on

### Future Support 📅

**RHEL 10**: Waiting for Red Hat to release DISA STIG security profiles
**Rocky Linux 8/9/10**: Planned for Phase 1.6
**AlmaLinux 8/9/10**: Planned for Phase 1.6
**Oracle Linux 8/9/10**: Under consideration

---

## System Requirements

### Build System (Online)

**What is a build system?** The computer with internet access where you download and package NetBox.

**Requirements:**
- RHEL 8.10 or RHEL 9.x (must match your target system)
- Internet connectivity
- Root privileges (via `sudo` or direct root access)
- 5GB+ free disk space

**Why must versions match?** Binary compatibility - programs compiled on RHEL 9 won't work correctly on RHEL 8 and vice versa.

### Target System (Offline)

**What is a target system?** The air-gapped server where NetBox will actually run.

**Requirements:**
- RHEL 8.10 or RHEL 9.x
- 4GB+ RAM (8GB+ recommended for production)
- 5GB+ free disk space (10GB+ recommended)
- Root privileges

**Can it have internet?** No - the whole point is that it works completely offline. It can have network connectivity within your organization, just not to the internet.

---

## External Resources

### NetBox Documentation
- [NetBox Official Documentation](https://docs.netbox.dev/) - Learn how to use NetBox itself
- [NetBox GitHub Repository](https://github.com/netbox-community/netbox) - NetBox source code
- [NetBox Community Discussions](https://github.com/netbox-community/netbox/discussions) - Ask NetBox questions
- [NetBox Slack Community](https://netdev.chat/) - Chat with NetBox users

### DISA STIG Resources
- [DISA STIG Document Library](https://public.cyber.mil/stigs/) - Security hardening guides
- [RHEL 8 STIG](https://www.stigviewer.com/stig/red_hat_enterprise_linux_8/) - RHEL 8 security requirements
- [RHEL 9 STIG](https://www.stigviewer.com/stig/red_hat_enterprise_linux_9/) - RHEL 9 security requirements

### Red Hat Documentation
- [RHEL 8 Documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8) - Official RHEL 8 docs
- [RHEL 9 Documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9) - Official RHEL 9 docs

---

## Getting Help

### Self-Help Steps
1. **Check the Wiki**: Most questions are answered in these wiki pages
2. **Read the Logs**: `/var/log/netbox-offline-installer.log` contains detailed information about what happened
3. **Review Troubleshooting**: [Troubleshooting Guide](Troubleshooting) covers common issues and solutions

### Community Support
- **GitHub Issues**: [Report bugs or request features](../../issues)
- **GitHub Discussions**: [Ask questions and share experiences](../../discussions)

### Contributing
We welcome contributions from anyone interested in NetBox deployment automation! Whether you're a junior admin finding bugs or an experienced developer adding features, see [CONTRIBUTING.md](../../CONTRIBUTING.md) for guidelines.

---

## Project Status

**v0.0.1 Released:** January 11, 2026

- ✅ **52 fixes implemented** across installation, update, backup, and rollback
- ✅ **100+ hours of testing** on RHEL 8.10 and RHEL 9.6
- ✅ **Production ready** for STIG-hardened air-gapped environments
- ✅ **Complete lifecycle** management validated

See [Release Notes](Release-Notes) for detailed changelog.

---

## License

This project is licensed under the MIT License - see [LICENSE.txt](../../LICENSE.txt) for details.

**What does MIT license mean?** You can use, modify, and distribute this software freely, even commercially. No restrictions.

NetBox Community Edition is licensed under Apache License 2.0 - see the [NetBox repository](https://github.com/netbox-community/netbox/blob/develop/LICENSE.txt) for details.

---

**Ready to get started?** Head to the [Installation Guide](Installation-Guide) to begin deploying NetBox!
