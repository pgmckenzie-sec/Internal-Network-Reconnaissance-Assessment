# Internal Network Reconnaissance Assessment

## Overview

This project documents an internal network reconnaissance assessment conducted within my VMware cybersecurity lab using Kali Linux against a Metasploitable 2 target system.

The objective was to identify active hosts, discover exposed services, perform service enumeration, investigate SMB and FTP configurations, and document findings using industry-standard reconnaissance techniques.

This project demonstrates practical experience with network enumeration, service discovery, Linux command-line usage, vulnerability assessment preparation, and professional security documentation.

---

## Lab Environment

| System | IP Address | Role |
|----------|----------|----------|
| Kali Linux | 192.168.56.40 | Assessment Workstation |
| Metasploitable 2 | 192.168.56.60 | Target System |

Network Range:

```text
192.168.56.0/24
```

---

## Tools Used

- Kali Linux
- Nmap
- Linux Terminal
- VMware Workstation

---

## Scope

Target Host:

```text
192.168.56.60
```

All testing was performed in a controlled and isolated personal lab environment.

---

# Phase 1 - Host Discovery

## Objective

Verify that the target system is online and responding to network requests.

## Command

```bash
nmap -sn 192.168.56.60
```

## Findings

- Host successfully identified.
- Target was reachable.
- Average latency approximately 0.001 seconds.
- VMware virtual MAC address detected.

## Result

The target system was confirmed active and reachable for further assessment.

---

# Phase 2 - Port Scanning

## Objective

Identify exposed TCP services available on the target.

## Command

```bash
nmap -sS 192.168.56.60
```

## Findings

| Port | Service |
|--------|--------|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPCBind |
| 139 | NetBIOS |
| 445 | SMB |
| 512 | Exec |
| 513 | Login |
| 514 | Shell |
| 1099 | Java RMI |
| 1524 | Bindshell |
| 2049 | NFS |
| 2121 | FTP |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6000 | X11 |
| 6667 | IRC |
| 8009 | AJP13 |
| 8180 | HTTP |

## Result

The target exposed numerous services, resulting in a large attack surface suitable for additional investigation and testing.

---

# Phase 3 - Service Enumeration

## Objective

Identify service versions and gather additional information about exposed services.

## Command

```bash
nmap -sV 192.168.56.60
```

## Findings

### FTP

```text
vsFTPd 2.3.4
ProFTPD 1.3.1
```

### SSH

```text
OpenSSH 4.7p1 Debian
```

### Web Services

```text
Apache HTTPD 2.2.8
Apache Tomcat/Coyote JSP Engine
```

### SMB

```text
Samba 3.0.20-Debian
```

### Database Services

```text
MySQL 5.0.51a
PostgreSQL 8.3
```

### Additional Services

- Telnet
- SMTP
- DNS
- VNC
- IRC
- Java RMI
- NFS

## Result

Service enumeration revealed numerous legacy services and version information that would help guide additional assessment activities.

---

# Phase 4 - SMB Enumeration

## Objective

Enumerate SMB shares and gather operating system information.

## Commands

```bash
nmap --script smb-enum-shares 192.168.56.60
```

```bash
nmap --script smb-os-discovery 192.168.56.60
```

## Shares Discovered

| Share | Type |
|---------|---------|
| ADMIN$ | IPC |
| IPC$ | IPC |
| opt | Disk Share |
| print$ | Printer Drivers |
| tmp | Disk Share |

## System Information

| Item | Value |
|---------|---------|
| Hostname | metasploitable |
| Operating System | Unix |
| Samba Version | Samba 3.0.20-Debian |
| Domain | localdomain |
| FQDN | metasploitable.localdomain |

## Result

SMB enumeration successfully identified shared resources and revealed useful information about the target operating system and network configuration.

---

# Phase 5 - FTP Enumeration

## Objective

Investigate FTP configuration and determine whether anonymous access is enabled.

## Commands

```bash
nmap --script ftp-anon 192.168.56.60
```

```bash
nmap --script ftp-syst 192.168.56.60
```

## Findings

### Anonymous Login

```text
Anonymous FTP login allowed (FTP code 230)
```

### FTP Service Details

```text
vsFTPd 2.3.4
```

### Additional Information

```text
Control connection is plain text
Data connections will be plain text
```

## Result

FTP enumeration revealed anonymous access capabilities and disclosed configuration information useful during reconnaissance activities.

---

# Phase 6 - Operating System Detection

## Objective

Attempt to identify the target operating system through active fingerprinting.

## Command

```bash
sudo nmap -O 192.168.56.60
```

## Findings

```text
No exact OS matches for host
```

Although Nmap could not determine an exact operating system, previously collected evidence suggested a Linux-based system:

- Samba 3.0.20-Debian
- OpenSSH 4.7p1 Debian
- Apache 2.2.8 Ubuntu
- Unix OS identified through SMB enumeration

## Result

Multiple services and banners indicated the target was a Unix/Linux system despite the lack of an exact OS fingerprint match.

---

# Key Security Observations

The assessment identified:

- A large attack surface consisting of numerous exposed services.
- Multiple remote administration protocols.
- SMB shares accessible through enumeration.
- Anonymous FTP login capability.
- Detailed service version information.
- Legacy services commonly associated with vulnerable lab environments.
- Significant information disclosure through service banners.

Additional validation would be necessary to determine the actual risk associated with specific services.

---

# Skills Demonstrated

## Red Team Skills

- Network Reconnaissance
- Host Discovery
- Port Scanning
- Service Enumeration
- SMB Enumeration
- FTP Enumeration
- OS Fingerprinting
- Security Documentation

## Technical Skills

- Kali Linux
- Linux Command Line
- VMware Networking
- Nmap
- Report Writing
- Evidence Collection

---

# Lessons Learned

This project provided practical experience performing reconnaissance against a target host in a controlled environment. The assessment demonstrated how attackers and security professionals gather information about systems before conducting vulnerability validation or exploitation activities.

The project reinforced the importance of documentation, evidence collection, and understanding how exposed services contribute to an organization's attack surface.

---

# Screenshots

## Host Discovery

<img width="1398" height="392" alt="Host Discovery" src="https://github.com/user-attachments/assets/da113a9a-5b1a-4e4b-83a6-3822a7161653" />


## Port Scan
<img width="1954" height="1308" alt="Port Scan" src="https://github.com/user-attachments/assets/d815b20e-5bed-4689-b1d9-2d6c35a518fd" />


## SMB Enumeration

<img width="1758" height="1186" alt="Screenshot 2026-12-10 183701" src="https://github.com/user-attachments/assets/db39c6e0-eec1-411e-9e84-f06e077addde" />


## SMB OS Discovery

<img width="1540" height="526" alt="Screenshot 2026-12-10 183928" src="https://github.com/user-attachments/assets/138e98ff-2773-43b5-a610-2e2972b7289e" />


## FTP Anonymous Access

<img width="800" height="1096" alt="ftp-anon" src="https://github.com/user-attachments/assets/f95ac5ff-5280-45a8-95a6-fcbbd4310dd8" />


## FTP Service Details

<img width="760" height="1088" alt="ftp-syst" src="https://github.com/user-attachments/assets/43f7c57b-52fd-4fe2-a189-2939a3816a07" />


## OS Detection

<img width="1262" height="1100" alt="Screenshot 2026-12-10 185635" src="https://github.com/user-attachments/assets/2af16c06-e96f-4e95-9ac7-99fc1e8fb2cb" />


---

# Disclaimer

This assessment was conducted exclusively within a personally owned VMware lab environment for educational purposes. No unauthorized systems were scanned, tested, or accessed.
