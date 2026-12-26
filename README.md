# Lab-8-Doomsday-Penetration-Testing-Report

## 1. Executive Summary
This report documents an authorized penetration test conducted against **The Office: Doomsday Device** virtual machine inside an isolated academic lab environment. The objective was to enumerate exposed services, gain an initial foothold, escalate privileges to `root`, and capture the target flags while documenting actionable remediation measures.

| Metric | Value |
| :--- | :--- |
| Attacker Machine | Kali Linux (`<attacker-ip>`) |
| Target Machine | The Office: Doomsday Device (`<target-ip>`) |
| Network Mode | Host-Only / NAT Lab Network |
| Initial Foothold Vector | `<e.g., Web/FTP Enumeration + Port Knocking / Web RCE>` |
| Privilege Escalation Vector | `<e.g., SUID / sudo / Cron / Local Exploit>` |
| Final Access Achieved | `<Yes (root) / In Progress>` |

## 2. Scope & Methodology
- **Authorization & Rules of Engagement:** Testing was restricted strictly to the locally hosted VulnHub VM within the assigned virtual subnet.
- **Methodology Followed:**
  1. **Host Discovery** — Identify target IP on the lab subnet.
  2. **Port & Service Enumeration** — Enumerate open TCP ports, service versions, and banners.
  3. **Web & Protocol Enumeration** — Inspect HTTP endpoints, directories, FTP/SMB shares, and clues.
  4. **Exploitation (Foothold)** — Leveraged discovered misconfigurations/credentials to gain user shell access.
  5. **Privilege Escalation** — Enumerate local system misconfigurations to achieve `uid=0(root)`.
  6. **Remediation** — Recommend concrete fixes for each weakness identified.


## 3. Reconnaissance & Enumeration

### 3.1 Host Discovery
```bash
sudo netdiscover -r <subnet>
# or
nmap -sn <subnet>
```
- **Target IP Identified:** `<target-ip>` (MAC: `<mac-address>`)

### 3.2 Port & Service Scan
```bash
nmap -sC -sV -p- -oN evidence/nmap_full.txt <target-ip>
```

| Port | Protocol | Service | Version | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `<port>` | tcp | `<service>` | `<version>` | `<banner / observations>` |
| `<port>` | tcp | `<service>` | `<version>` | `<banner / observations>` |

- Screenshot: `![Nmap Scan](screenshots/01_nmap.png)`

### 3.3 Web & Service Enumeration
```bash
gobuster dir -u http://<target-ip>/ -w /usr/share/wordlists/dirb/common.txt -o evidence/gobuster.txt
```
- **Key Observations:**
  - `<note web pages, CMS/application details, hidden directories, or FTP findings>`
  - `<note any credentials, knock sequences, or configuration files uncovered>`
- Screenshot: `![Service Enumeration](screenshots/02_enum.png)`


## 4. Exploitation (Initial Access)
- **Vulnerability / Entry Mechanism:** `<describe the vulnerability, credential reuse, or port-knocking + SSH access>`
- **Step-by-Step Execution:**
  1. `<step 1 — e.g., retrieved credentials or knock ports from enumerated service>`
  2. `<step 2 — e.g., triggered port sequence / uploaded payload / authenticated via SSH>`
  3. `<step 3 — stabilized interactive shell>`
- **Command / PoC Summary:**
```bash
# Paste key commands used to obtain initial shell (redact sensitive keys if needed)
<commands>
```
- **Result:** Obtained shell as `<username>` (`uid=<uid>`).
- Screenshot: `![Initial Access](screenshots/03_foothold.png)`


## 5. Privilege Escalation

### 5.1 Local Enumeration
```bash
id && uname -a
sudo -l
find / -perm -4000 -type f 2>/dev/null
cat /etc/crontab
```
- **Privilege Escalation Finding:** `<describe SUID binary, sudo rule, cron job, or kernel/local misconfiguration>`

### 5.2 Escalation Execution
```bash
# Commands executed to escalate from <username> to root
<commands>
```
- **Verification:**
```text
uid=0(root) gid=0(root) groups=0(root)
```
- Screenshot: `![Privilege Escalation](screenshots/04_root.png)`

---

## 6. Flags / Proof Artifacts
| Flag / Artifact | Location | Value / Hash |
| :--- | :--- | :--- |
| Flag 1 | `<path>` | `<flag_value>` |
| Flag 2 | `<path>` | `<flag_value>` |
| Root Flag | `<path>` | `<flag_value>` |


## 7. Remediation Recommendations
| Finding | Risk Level | Recommended Fix |
| :--- | :--- | :--- |
| Information Disclosure / Weak Enumeration Hygiene | Medium | Remove sensitive notes, backup files, and debug endpoints from web roots and anonymous shares. |
| Weak Authentication / Exposed Access Path | High | Enforce key-based SSH authentication, strong unique passwords, and network-level firewalling rather than obscurity alone. |
| Local Privilege Escalation Vector | High | Restrict `sudoers` entries, audit SUID/SGID binaries, and enforce strict file permissions on scheduled scripts. |
| Unpatched Services | Medium | Maintain a regular patching schedule for the OS kernel, web server, and CMS components. |
