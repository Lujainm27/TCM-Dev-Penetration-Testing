# 02 – Service and Resource Enumeration

## 1. Web Directory Enumeration

### Objective

After identifying the HTTP service running on port 8080, I performed directory enumeration to discover accessible paths and potentially exposed resources.

### Tool

dirb

### Target
`http://192.168.244.144/`
`http://192.168.244.144:8080/`

### Discovered Directories and Files

**| Path | Observation | Port 80 | **
|---|---|
| `/dev/` | Directory discovered |
| `/dev/index.php` | HTTP 200 |
| `/dev/server-status` | HTTP 403 |
| `/dev/config/` | Directory listing enabled |
| `/dev/files/` | Directory listing enabled |
| `/dev/forms/` | Directory listing enabled |
| `/dev/pages/` | Directory listing enabled |


**| Path | Observation | Port 8080 | **
|---|---|
| `/app/` | Directory discovered |
| `src` | Directory discovered |
| `/index.php` | Directory discovered |
| `/vendor` | Directory discovered |
| `/public/extensions/` | Directory listing enabled |
| `/public/files/index.html` | Directory listing enabled |

The directory enumeration revealed an accessible `/dev/` application and several subdirectories.

Directory listing was enabled on multiple paths, which provided additional information about the web application's structure.

### Analysis

The exposed directory structure suggested that potentially sensitive application resources could be accessible through the web server.

I continued investigating the available resources while also exploring the NFS service discovered during reconnaissance.

---

## 2. NFS Enumeration

### Objective

Investigate the NFS service discovered during the initial Nmap scan.

### Tool

`showmount`

### Command

```bash
showmount -e <victim_ip>
```

This command was used to enumerate the available NFS exports on the target.

### Mounting the NFS Share

After identifying an available export, I created a local directory to mount the share.

```bash
mkdir /mnt/dev
```

I then mounted the discovered NFS export:

```bash
mount -t nfs <victim_ip>:/<export_path> /mnt/dev
```

### Findings

The mounted share contained a password-protected ZIP archive named:

`save.zip`

This provided another potential source of information for the assessment.

---

## 3. ZIP Password Recovery

### Objective

Access the contents of the recovered ZIP archive.

### Tool

`fcrackzip`

The `fcrackzip` utility was used to recover the password protecting `save.zip`.

After recovering the password, I successfully accessed the archive.

### Recovered Files

The archive contained:

- `note`
- `id_rsa`

### Analysis

The recovered files provided two important leads.

The note contained the initials `JP`, while the `id_rsa` file appeared to be an SSH private key.

These findings were retained for further investigation during the initial access phase.

---

## 4. Key Takeaways

- Discovered multiple web application directories using Gobuster.
- Identified directory listing exposure.
- Enumerated NFS exports using `showmount`.
- Mounted an accessible NFS share.
- Discovered and accessed `save.zip`.
- Recovered the ZIP password using `fcrackzip`.
- Identified a note and SSH private key within the archive.

## Evidence

Supporting screenshots are available in the `Screenshots/` directory.
