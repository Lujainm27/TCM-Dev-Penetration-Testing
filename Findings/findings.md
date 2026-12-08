# 05 – Security Findings and Remediation

## Overview

The assessment identified multiple security weaknesses that contributed to obtaining initial access and escalating privileges on the target system.

The following findings summarize the identified issues and their potential impact.

## Finding 1 – Exposed NFS Share

**Category:** Network Misconfiguration

**Description:**

An accessible NFS export was discovered during service enumeration.

The mounted share contained a password-protected ZIP archive with files relevant to further access.

**Impact:**

Exposed network shares can disclose sensitive information and provide attackers with access to files that may assist further compromise.

**Recommended Remediation:**

- Restrict NFS exports to authorized hosts.
- Review export permissions.
- Avoid exposing sensitive files through network shares.
- Monitor access to shared resources.

## Finding 2 – Local File Inclusion

**Category:** Web Application Vulnerability

**Description:**

The web application was vulnerable to Local File Inclusion.

The vulnerability allowed access to the target's `/etc/passwd` file.

**Impact:**

Local file disclosure can expose system information, usernames, configuration details, and potentially sensitive application data.

**Recommended Remediation:**

- Validate and sanitize file path inputs.
- Avoid using user-controlled input directly in file inclusion operations.
- Implement strict allowlists for permitted files.
- Apply appropriate application permissions.
- Keep application software updated.

## Finding 3 – Sensitive Information Exposure

**Category:** Credential and Information Disclosure

**Description:**

The assessment identified an SSH private key and a note within the recovered archive. A password was also discovered in a configuration file named `config.yaml`.

**Impact:**

Exposed private keys and credentials can enable unauthorized authentication and compromise of user accounts.

**Recommended Remediation:**

- Avoid storing credentials in accessible configuration files.
- Secure private keys with appropriate permissions and passphrases.
- Rotate exposed credentials and keys.
- Restrict access to sensitive files.
- Use secure secrets management practices.

## Finding 4 – Excessive Sudo Permissions

**Category:** Linux Privilege Escalation

**Description:**

The `jeanpaul` account was permitted to execute `/usr/bin/zip` with elevated privileges.

This permission was abused through the ZIP testing functionality to obtain a root shell.

**Impact:**

An attacker with access to the account could escalate privileges and obtain complete control of the system.

**Recommended Remediation:**

- Apply the principle of least privilege.
- Remove unnecessary sudo permissions.
- Avoid granting elevated execution rights to binaries capable of spawning shells or executing external commands.
- Regularly audit sudoers configurations.

## Overall Assessment

The combination of exposed network resources, sensitive information disclosure, a web application vulnerability, and excessive sudo permissions allowed the target system to be compromised.

The assessment demonstrated how multiple security weaknesses can be chained together to achieve complete system compromise.

