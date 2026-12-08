# TCM-Dev-Penetration-Testing
# TCM Security – Dev Lab

## Overview

This repository documents my hands-on penetration testing experience completing the Dev lab from TCM Security.

The assessment involved identifying exposed services, enumerating network and web resources, discovering sensitive information, obtaining initial access, and escalating privileges to root.

The purpose of this project is to document my methodology, commands, findings, troubleshooting, and lessons learned throughout the assessment.

## Lab Environment

| Category | Details |
|---|---|
| Platform | TCM Security |
| Lab | Dev |
| Attacker Machine | Kali Linux |
| Target IP | 192.168.244.144 (lab IP) |
| Operating System | Linux |
| Tools | Nmap, Gobuster, showmount, NFS, fcrackzip, SSH |

## Methodology

The assessment followed these stages:

1. Reconnaissance
2. Service and Web Enumeration
3. NFS Enumeration
4. Vulnerability Research and Exploitation
5. Initial Access
6. Privilege Escalation
7. Post-Exploitation

## Key Findings

- Identified exposed SSH, HTTP, RPCBind, and NFS services.
- Discovered accessible web directories through directory enumeration.
- Identified an accessible NFS share.
- Recovered a password-protected ZIP archive.
- Discovered an SSH private key and a note within the archive.
- Successfully exploited a Local File Inclusion vulnerability to access `/etc/passwd`.
- Identified the `jeanpaul` user account.
- Discovered credentials in a `config.yaml` file.
- Obtained SSH access as `jeanpaul`.
- Identified a sudo misconfiguration involving `/usr/bin/zip`.
- Successfully escalated privileges to root.
- Retrieved the final lab flag.

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and service enumeration |
| Dirb | Web directory enumeration |
| showmount | NFS export enumeration |
| mount | Accessing the NFS share |
| fcrackzip | ZIP password recovery |
| Exploit-DB | Vulnerability research |
| SSH | Remote authentication |
| sudo | Privilege enumeration |
| ZIP | Privilege escalation testing |

## Repository Structure

- `01-Reconnaissance/` – Initial network scanning
- `02-Enumeration/` – Web and NFS enumeration
- `03-Initial-Access/` – Vulnerability exploitation and SSH access
- `04-Privilege-Escalation/` – Linux privilege escalation
- `05-Findings/` – Security findings and remediation
- `Screenshots/` – Supporting evidence

## Final Outcome

Successfully obtained root-level access to the target system and retrieved the final lab flag.

## Disclaimer

This documentation is intended for educational purposes only. All testing was performed within the authorized TCM Security training environment.

No testing was performed against systems outside the authorized lab environment.
