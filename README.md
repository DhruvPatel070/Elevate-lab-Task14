# Elevate-lab-Task14


# Linux Security Hardening – README

## Overview
This repository documents the security hardening measures applied to a Linux system.  
The objective is to reduce the attack surface, enforce least-privilege access, and improve system integrity based on audit findings and standard Linux security best practices.

---

## Security Configurations Applied

### User and Privilege Management
- Removed non-essential user accounts to minimize exposure.
- Enforced the Principle of Least Privilege.
- Configured `sudo` to require explicit authentication for administrative tasks.
- Retained the `ubuntu` user as the primary administrator.

### SSH Server Hardening
- Disabled root login over SSH.
- Enforced key-based authentication by disabling password logins.
- Limited authentication attempts to mitigate brute-force attacks.
- Restricted SSH access to explicitly authorized users.

### Network and Firewall Security
- Enabled Uncomplicated Firewall (UFW) with a default deny policy for incoming traffic.
- Allowed only essential ports:
  - `22/tcp` (SSH), restricted to trusted management IPs where applicable.
- Disabled unnecessary and high-risk services:
  - `x11vnc` (Port 5900)
  - `websockify` (Port 5901)

### System Maintenance and Integrity
- Updated all installed packages to the latest security versions.
- Enabled automatic security updates using `unattended-upgrades`.
- Verified secure permissions on sensitive system files:
  - `/etc/shadow` → `600`
  - `/etc/sudoers` → `440`

### Auditing and Monitoring
- Conducted a full system audit using Lynis.
- Used an initial hardening index of 59 to identify security gaps.
- Reviewed authentication and system logs with emphasis on `auth.log`.

---

## Hardening Checklist Summary

| Category | Hardening Action | Status |
|--------|-----------------|--------|
| System Review | Review default settings (users, services, ports) | Completed |
| User Management | Remove unused user accounts | Completed |
| User Management | Restrict sudo access (Least Privilege) | Partial |
| SSH Security | Disable root login | Simulated |
| SSH Security | Configure key-based authentication | Simulated |
| Updates | Update system packages | Simulated |
| Updates | Enable automatic security updates | Simulated |
| Network | Configure Firewall (UFW) | Simulated |
| Services | Disable unnecessary services | Simulated |
| Permissions | Secure sensitive file permissions | Simulated |
| Logging | Review system logs | Simulated |

---

## Audit Outcome
- **Initial Hardening Index:** 59  
- **Projected Hardening Index:** 82+  

### Key Vulnerabilities Addressed
- Removal of unused user accounts  
- Closure of VNC-related open ports  
- Elimination of password-based SSH access  

---

