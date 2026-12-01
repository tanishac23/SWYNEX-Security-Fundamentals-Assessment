# Security Fundamentals Assessment — SWYNEX Internship (Task 1)

**Intern:** Tanisha Choudhari (`SWX-2026-004662`)  
**Environment:** Isolated VirtualBox NAT Network (`10.0.2.0/24`)  
**Target Host:** Metasploitable 2 (`10.0.2.3`) | **Scanner Host:** Kali Linux (`10.0.2.15`)

## Executive Summary
Conducted a baseline vulnerability and service enumeration assessment in an isolated lab environment. Identified and verified critical backdoors, unencrypted cleartext protocols, and outdated network services, followed by risk-prioritized remediation recommendations.

## Key Findings Summary
| Port / Service | Vulnerability / Risk | Severity | Remediation |
| :--- | :--- | :--- | :--- |
| **21/tcp (vsftpd 2.3.4)** | Remote Root Backdoor (`CVE-2011-2523`) | **Critical** | Upgrade `vsftpd` or migrate to SFTP |
| **23/tcp (Telnet)** | Unencrypted Cleartext Authentication | **High** | Disable Telnet; enforce OpenSSH (Port 22) |
| **1524/tcp & 513/tcp** | Unauthenticated Root Bindshell & `rlogin` | **Critical** | Terminate listeners & enforce firewall rules |
| **80/tcp & 139,445/tcp** | Outdated Apache 2.2.8 & Samba 3.x | **High** | Patch services & disable SMBv1 |

## Deliverables
- [Security Fundamentals Assessment Report (PDF)](./SECURITY%20FUNDAMENTALS%20ASSESSMENT%20REPORT.pdf)
