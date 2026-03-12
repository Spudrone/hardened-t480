# Project: Hardened Workstation (ThinkPad T480)
> **Status:** Phase 1 Complete | **Lynis Hardening Index:** 74/100

## 1. Objective
To establish a secure, "Blue Team" standard Linux environment for cybersecurity research and automation. This repository tracks the configuration files and audit logs for a hardened Ubuntu 24.04 LTS installation.

## 2. Directory Structure
```text
.
├── configs/      # Hardened sshd_config and sysctl.conf
├── docs/         # Detailed Lynis reports and audit logs
├── src/          # Automation scripts (UFW/Fail2Ban)
└── README.md     # Project overview
```

## 3. Security Architecture
| Layer | Control | Purpose |
| :--- | :--- | :--- |
| Data at Rest | LUKS Full Disk Encryption | Protection against physical theft/unauthorized access. |
| Network | UFW (Uncomplicated Firewall) | """Default Deny"" posture for all incoming traffic." |
| Kernel | sysctl Hardening | Mitigation of IP spoofing and ICMP redirects. |
| Auth | SSH Hardening & PAM | Disabled Root login; SHA-512 hashing (50k rounds). |
| Auditing | Auditd & Acct | Granular logging of system calls and processes. |
## 4. Implementation Details
Phase 1.1: Filesystem & Kernel
Process Privacy: Implemented hidepid=2 on /proc via /etc/fstab.

Kernel Lockdown: Restricted dmesg access and enabled rp_filter.

Phase 1.2: Service Hardening (SSH)
Posture: Enforced non-privileged access via PermitRootLogin no.

Access Control: Created an AllowUsers whitelist in sshd_config.

## 5. Verification (Proof of Work)
Lynis Audit: Baseline Score: 65 -> Final Hardened Score: 74.

Firewall Status: sudo ufw status verbose confirms "Deny (Incoming)".

Auditor Status: sudo auditctl -l confirms active kernel rules.
