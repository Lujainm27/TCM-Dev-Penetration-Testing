# 03 – Vulnerability Exploitation and Initial Access

## 1. Objective

The objective of this phase was to investigate the discovered web application, identify a potential vulnerability, and obtain authenticated access to the target system.

## 2. Vulnerability Research

During the investigation, I identified an Exploit-DB entry relating to BoltWire 6.03.

**Exploit:** BoltWire 6.03 – Authenticated Local File Inclusion

**Reference:** https://www.exploit-db.com/exploits/48411

The vulnerability was investigated as a potential way to access local files on the target system.

## 3. Local File Inclusion Exploitation

The identified exploit was successfully used against the target application.

### Confirmed Result

I was able to access the following file:

```text
/etc/passwd
```

The file disclosed local user account information.

### User Identification

While reviewing the recovered information, I identified a user account named:

`jeanpaul`

This became important when correlating the username with information discovered in the NFS archive.

---

## 4. Credential Discovery

The note recovered from `save.zip` contained the initials:

`JP`

These initials provided a useful lead when investigating the user account identified in `/etc/passwd`.

During further enumeration, I also discovered a `config.yaml` file containing a password.

The recovered SSH private key, username, and configuration-file password were then used during the authentication process.

Sensitive credentials are intentionally excluded from this documentation.

---

## 5. SSH Initial Access

Using the recovered private key and identified username, I attempted SSH authentication.

### Command

```bash
ssh -i id_rsa jeanpaul@<TARGET_IP>
```

The connection was successful, and I obtained access to the target as:

`jeanpaul`

### Analysis

The initial access was achieved by combining information from multiple sources:

- NFS share enumeration
- ZIP archive recovery
- Information from the recovered note
- Local user enumeration through LFI
- Credential discovery in `config.yaml`

This demonstrated how findings from different enumeration stages could be correlated to obtain access to the target system.

## 6. Security Implications

The assessment identified several security weaknesses that contributed to initial access:

- Exposed NFS resources.
- Sensitive files available through the NFS share.
- A password-protected archive containing an SSH private key.
- Local file disclosure through an LFI vulnerability.
- Sensitive credentials stored in a configuration file.

Together, these weaknesses created a path to authenticated access.

## 7. Key Takeaways

- Researched and successfully used a documented LFI exploit.
- Retrieved `/etc/passwd` from the target.
- Identified the `jeanpaul` account.
- Correlated the account with information from the recovered note.
- Discovered credentials in `config.yaml`.
- Successfully established SSH access as `jeanpaul`.

## Evidence

Supporting screenshots should include the LFI result, recovered file listing, and successful SSH connection.
