# 14 - Release Notes

Version history and changelog for the NetBox Offline Installer.

## Table of Contents

1. [Version 0.0.1 (Initial Release)](#version-001-initial-release)
2. [Planned Future Releases](#planned-future-releases)
3. [Version History Timeline](#version-history-timeline)

---

## Version 0.0.1 (Initial Release)

**Release Date:** January 11, 2026
**Status:** Production Ready
**Supported Platforms:** RHEL 8.10, RHEL 9.x
**NetBox Version:** 4.4.9

### Overview

Initial production release of NetBox Offline Installer, providing complete lifecycle management for NetBox Community Edition on air-gapped RHEL systems with DISA STIG compliance.

### Major Features

#### Phase 1: Installation (Complete)

**Full NetBox Installation:**
- Automated offline installation with zero internet connectivity required on target systems
- Automatic dependency resolution (Python 3.11, PostgreSQL 15, Redis, Nginx)
- Database initialization and migrations (202+ Django migrations)
- Superuser account creation with secure password handling
- Service configuration and startup (netbox, netbox-rq, nginx)

**Security Hardening:**
- SELinux context configuration (enforcing mode supported)
- FAPolicyD trust rule integration
- Secure file permissions (640/750/755)
- Password sanitization in logs
- Non-login service accounts

**Multi-Platform Support:**
- RHEL 8.10 (Python 3.11, PostgreSQL 15)
- RHEL 9.x (Python 3.11, PostgreSQL 15)
- Binary compatibility enforcement (prevents cross-version package usage)

**Air-Gapped Operation:**
- Complete offline package (191-203 MB compressed)
- All dependencies bundled (103-120 RPMs, 105 Python wheels)
- No external network calls during installation
- DVD repository auto-detection and configuration

#### Phase 2: Lifecycle Management (Complete)

**Update Functionality:**
- Version updates with automatic pre-update backup
- Python package upgrades with `--force-reinstall` (prevents ImportError)
- Database migrations with real-time progress display
- Service restart with health checks
- Configuration preservation during updates

**Backup and Restore:**
- Manual backup creation
- Automatic backups (pre-update, pre-rollback, pre-uninstall)
- Database dumps (compressed, ~50-150 KB typical)
- Installation tarball snapshots (~100-110 MB)
- Backup retention policy (keeps last 3 backups)
- Metadata tracking (version, date, size)

**Rollback Capability:**
- Restore from any backup
- Complete database restoration
- Configuration file restoration
- Service restart and verification
- Source backup protection (prevents accidental deletion)

**Uninstall Process:**
- Complete NetBox removal
- Database and user cleanup
- Service file removal
- SELinux and FAPolicyD cleanup
- Optional backup preservation

#### User Experience Enhancements

**Interactive Installation:**
- Clear progress indicators
- Real-time migration output
- Component context labels ("NetBox Installation", "Security Hardening", etc.)
- Color-coded console output (INFO: cyan, SUCCESS: green, WARN: yellow, ERROR: red)

**Password Security:**
- Interactive password prompts with asterisk feedback
- Backspace support during password entry
- Password validation (minimum 8 characters)
- Automatic password sanitization in logs
- Auto-extraction of database password from configuration

**Logging System:**
- Syslog-compliant format (ISO 8601 timestamps, hostname, PID)
- Multiple log levels (DEBUG, INFO, WARN, ERROR, SUCCESS)
- Log file: `/var/log/netbox-offline-installer.log`
- Logrotate integration
- Debug logging support (LOG_LEVEL=DEBUG)

**VM Snapshot Integration:**
- XCP-ng automated snapshots (via Xen Orchestra REST API)
- VMware manual snapshot instructions
- Support for QEMU/KVM, VirtualBox, Hyper-V
- Snapshot best practices documentation

### Technical Improvements

**52 Fixes Implemented:**

**Phase 1 Fixes (1-25):**
1. Duplicate DATABASES configuration removal
2. ALLOWED_HOSTS auto-detection
3. Superuser creation error handling
4. Password confirmation UX with asterisks
5. Migration output alignment
6. System user/group conflict resolution
7. Bash quoting bug fix
8. Migration exit code capture
9. Password prompt visibility
10. Improved superuser password prompt text
11. Real-time migration progress display
12. Actual URLs in success message
13. URL display bug (wildcard expansion)
14. Service status display (show actual status)
15. Stream permission changes with progress
16. SELinux output redirection
17. FAPolicyD error handling
18. Console log colors enhancement
19. Remaining external commands output redirection
20. UX polish (menu header, spacing)
21. RHEL 8 nginx default_server conflict (RHEL 8-specific fix)
22. DNF verbose output bypassing logging
23. Python version mismatch in wheel collection
24. Automatic stale DVD repository cleanup
25. Debug logging for version selection

**Phase 2 Fixes (26-52):**

26. Python version enforcement during installation
27. Move superuser password prompt to start
28. Add component context to permission messages
29. Django superuser output escaping
30. Incorrect version detection file path
31. Installer header escaping logging
32. Bash syntax error in version detection regex
33. INSTALLER_VERSION showing 'unknown'
34. Configuration.py not restored during update
35. Auto-extract database password
36. pg_dump authentication error (removed, replaced by Fix #43)
37. Redirect pip install output
38. Error messages in success output (queued)
39. Media directory warning (queued)
40. Version detection in backup metadata
41. Backward-compatible metadata parsing
42. Source backup protection during rollback
43. PostgreSQL backup/restore authentication (IPv4/md5 force)
44. Backup directory ownership
45. Retention policy source backup protection
46. /var/backup permissions blocking backups
47. Database restore working directory and password (final)
48. Correct rollback syntax in help messages
49. (Reserved)
50. Django output escaping logging
51. Force reinstall Python packages during update
52. VM snapshot messaging contradiction

### Platform Support

| Platform | Status | Python | PostgreSQL | Package Size | Tested |
|----------|--------|--------|------------|--------------|--------|
| **RHEL 8.10** | ✅ Production Ready | 3.11 | 15 | 203 MB | ✅ Yes |
| **RHEL 9.x** | ✅ Production Ready | 3.11 | 15 | 191 MB | ✅ Yes |
| **RHEL 10** | 📅 Deferred | 3.12 | 16 | TBD | ⏳ Pending STIG |

**Note:** RHEL 10 support deferred pending DISA STIG Security Profile availability from Red Hat.

### Installation Requirements

**Build System (requires internet):**
- RHEL 8/9 with internet access
- Root privileges
- 5 GB free disk space
- ~2-5 minutes build time

**Target System (air-gapped):**
- RHEL 8.10 or RHEL 9.x
- Root privileges
- 5-10 GB free disk space
- 2 GB RAM minimum (4 GB recommended)
- ~15-25 minutes installation time

### Known Issues

**Phase 1.5 (Multi-OS Support):**
- RHEL 10 support requires DISA STIG Security Profiles (not yet available from Red Hat)
- AlmaLinux and Rocky Linux support planned for Phase 1.6

**Deferred Enhancements:**
- VM platform detection on XCP-ng (Fix #53 - cosmetic, non-blocking)

### Breaking Changes

**None** - This is the initial release.

### Migration Notes

**From Manual NetBox Installation:**
- See Migration Guide (planned for future release)
- Export NetBox data before migration
- Document existing configuration

### Security Notes

**STIG Compliance:**
- Installer preserves STIG-hardened OS configuration
- SELinux enforcing mode maintained
- FAPolicyD integration working on RHEL 8/9
- STIG assessment tools included (`.hardening-tools/`)

**Password Handling:**
- Database password stored in `/opt/netbox/netbox/netbox/configuration.py` (protected by file permissions 600)
- SECRET_KEY cryptographically generated (50 characters)
- Superuser password hashed with PBKDF2-SHA256 (stored in database)
- All passwords sanitized in logs (replaced with `***REDACTED***`)

### Documentation

**Complete Wiki Documentation (16 pages):**
1. Home - Project overview and quick start
2. Installation Guide - Complete installation instructions
3. Configuration Reference - All configuration options
4. Update and Rollback - Version management
5. Backup and Restore - Data protection
6. Security Hardening - SELinux, FAPolicyD, SSL/TLS
7. Database Modes - Local vs remote PostgreSQL
8. STIG Compliance - DISA STIG assessment
9. VM Snapshots - Hypervisor integration
10. Troubleshooting - Common issues and solutions
11. API Reference - Command-line interface
12. Uninstall Process - Complete removal procedures
13. Logging System - Log format, levels, debugging
14. FAQs - Frequently asked questions
15. Release Notes - This document
16. Development Guide - Planned for future release

**Additional Documentation:**
- README.md (quick start guide)
- TESTING-NOTES.md (testing procedures)
- CLAUDE.md (development history and session context)
- config/install.conf.example (configuration template)

### Contributors

**Created by:** Kismet Agbasi (KismetG17@gmail.com)

**AI Collaborator:** Claude Code (Anthropic, integrated with VS Code)

**License:** MIT

**Repository:** https://github.com/kismetgerald/netbox-offline-installer

### Acknowledgments

- NetBox Community Edition (NetBox Labs)
- RHEL and PostgreSQL communities
- DISA STIG framework contributors

---

## Planned Future Releases

### Phase 1.6: RHEL-Compatible Distributions

**Status:** Planned
**Target:** Q1-Q2 2026

**Scope:**
- AlmaLinux 8/9/10 support
- Rocky Linux 8/9/10 support
- Distribution detection and conditional logic
- Package dependency mapping for non-RHEL systems

**Challenges:**
- Package bundling differences (e.g., pip separation in AlmaLinux)
- Repository availability variations
- STIG/FAPolicyD availability (not shipped with AlmaLinux/Rocky)

---

### Phase 2.5: Centralized Authentication

**Status:** Planned
**Target:** Q2 2026
**Priority:** High

**Scope:**

**LDAP/Active Directory Integration (80% priority):**
- Automated django-auth-ldap installation
- Interactive LDAP configuration wizard
- Configuration file mode support
- LDAP connectivity validation
- Group-based permissions mapping
- Auto-user account creation

**OIDC/Keycloak Integration (20% priority):**
- OAuth 2.0 / OpenID Connect support
- Keycloak integration
- Configuration wizard
- Token-based authentication

**Configuration Options:**
- Interactive prompts during installation
- Silent mode via configuration file
- Post-installation configuration scripts

---

### Phase 2.6: CLI Enhancement

**Status:** Planned
**Target:** Q2 2026
**Priority:** Low (Nice-to-have)

**Scope:**
- CLI argument support for build command
- Replace environment variables with flags:
  - `--netbox-version` instead of `NETBOX_VERSION=`
  - `--log-level` instead of `LOG_LEVEL=`
- Maintain backward compatibility with environment variables
- Update help text and documentation
- Tab-completion support

**Example:**
```bash
# Current (environment variables)
NETBOX_VERSION="4.5.0" LOG_LEVEL="DEBUG" ./netbox-installer.sh build

# Planned (CLI arguments)
./netbox-installer.sh build --netbox-version 4.5.0 --log-level debug
```

---

### RHEL 10 Support

**Status:** Deferred
**Blocker:** DISA STIG Security Profiles not yet available
**Target:** When Red Hat releases STIG-enabled ISOs

**Planned Changes:**
- Python 3.12 support
- PostgreSQL 16 support
- RHEL 10-specific package selection
- Updated SELinux and FAPolicyD rules

**Technical Details:**
- CPU architecture: x86_64-v3 required (newer hardware)
- Binary compatibility: Must build on RHEL 10 for RHEL 10 targets
- Package size: Estimated ~185-200 MB

**Current Blockers:**
- DISA STIG profiles for RHEL 10 not published
- FAPolicyD not included in baseline RHEL 10.1 ISO
- Production deployments require STIG compliance
- Work lab testing confirmed missing security frameworks

**Status Check:**
- Monitor Red Hat announcements for STIG profile releases
- Check DISA website for RHEL 10 STIG publication
- Revisit when security frameworks available

---

### Phase 3: High Availability (Future)

**Status:** Research Phase
**Target:** TBD

**Potential Scope:**
- PostgreSQL replication (primary/standby)
- Redis clustering
- Nginx load balancing
- NetBox multi-instance deployment
- Automatic failover configuration

**Note:** Requires significant architectural changes and extensive testing.

---

## Version History Timeline

### Development Timeline

| Date | Milestone | Status |
|------|-----------|--------|
| **Dec 27, 2025** | Project started | ✅ Complete |
| **Dec 28, 2025** | Session 1: Phase 1 core fixes (1-9) | ✅ Complete |
| **Dec 28, 2025** | Session 2-4: UX improvements (10-20) | ✅ Complete |
| **Dec 29, 2025** | Session 5: Phase 1 RHEL 9 validation | ✅ Complete |
| **Dec 29, 2025** | Session 6: Phase 1.5 multi-OS support (21-25) | ✅ Complete |
| **Dec 29, 2025** | Session 7: RHEL 8 testing, Fix #21-23 | ✅ Complete |
| **Jan 2, 2026** | Session 8: Phase 2 baseline (26-28) | ✅ Complete |
| **Jan 2, 2026** | Session 9: Phase 2 update testing (29-34) | ✅ Complete |
| **Jan 3, 2026** | Session 9 continued: Rollback testing (35-44) | ✅ Complete |
| **Jan 9, 2026** | Session 10: Phase 2 backup/restore (45-47) | ✅ Complete |
| **Jan 10, 2026** | Session 10 continued: UX polish (48-50) | ✅ Complete |
| **Jan 11, 2026** | Session 10 final: RHEL 8 Phase 2 (51-52) | ✅ Complete |
| **Jan 11, 2026** | **v0.0.1 Release** | ✅ **Production Ready** |

### Release Metrics

**Total Development Time:** 16 days (Dec 27, 2025 - Jan 11, 2026)

**Code Statistics:**
- **52 fixes** implemented and validated
- **11 core library modules** (lib/*.sh)
- **16 wiki documentation pages** (~12,000 lines)
- **Total code:** ~8,000 lines (estimated)
- **Total documentation:** ~12,000 lines

**Testing Coverage:**
- ✅ RHEL 8.10: Full Phase 1 + Phase 2 tested
- ✅ RHEL 9.6: Full Phase 1 + Phase 2 tested
- ⏳ RHEL 10: Deferred (STIG profiles pending)

**Supported Operations:**
- Install, Update, Backup, Rollback, Uninstall
- Build, List-backups, Interactive menu
- Version information

---

## Upgrading from Previous Versions

**Not Applicable** - This is the initial release (v0.0.1).

**Future Upgrade Instructions:**
When newer versions are released, this section will document:
- Upgrade procedures
- Breaking changes
- Configuration migrations
- Data migrations

---

## Deprecation Notices

**None** - This is the initial release.

**Future Deprecations:**
- Environment variable configuration (Phase 2.6 will add CLI arguments but maintain backward compatibility)

---

## Getting Help

**Documentation:**
- [Home](/kismetgerald/netbox-offline-installer/wiki/Home) - Project overview
- [Installation Guide](/kismetgerald/netbox-offline-installer/wiki/01-%E2%80%90-Installation-Guide) - Getting started
- [FAQs](/kismetgerald/netbox-offline-installer/wiki/13-%E2%80%90-FAQs) - Frequently asked questions
- [Troubleshooting](/kismetgerald/netbox-offline-installer/wiki/09-%E2%80%90-Troubleshooting) - Common issues

**Support:**
- GitHub Issues: https://github.com/kismetgerald/netbox-offline-installer/issues
- Email: KismetG17@gmail.com

**Community:**
- NetBox Community Slack: https://netdev.chat/
- NetBox Documentation: https://netboxlabs.com/docs/netbox/

---

## License

MIT License - See [LICENSE](https://github.com/kismetgerald/netbox-offline-installer/blob/master/LICENSE) file for details.

---

**Last Updated:** January 11, 2026
**Next Planned Release:** Phase 1.6 (AlmaLinux/Rocky Linux support) - Q1-Q2 2026
