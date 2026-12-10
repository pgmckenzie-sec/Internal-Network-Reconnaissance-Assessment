# Internal Network Reconnaissance Assessment

## Project Overview

This project documents an internal network reconnaissance assessment performed against a Metasploitable 2 target in a controlled VMware cybersecurity lab.

The objective was to discover active hosts, identify exposed services, perform service enumeration, and document findings using industry-standard reconnaissance techniques.

## Lab Environment

| System | IP Address | Role |
|----------|----------|----------|
| Kali Linux | 192.168.56.40 | Assessment Workstation |
| Metasploitable 2 | 192.168.56.60 | Target System |

Network:

192.168.56.0/24

## Tools Used

- Kali Linux
- Nmap
- Linux Terminal
- VMware Workstation

## Assessment Scope

Target:

192.168.56.60

---

## Phase 1: Host Discovery

### Objective

Verify that the target system is online and responding on the network.

### Command

```bash
nmap -sn 192.168.56.60
```

### Results

- Host identified successfully.
- Target was reachable.
- Response latency approximately 0.001 seconds.
- VMware virtual MAC address detected.

### Finding

The target system was active and available for further assessment.

---

## Phase 2: TCP Port Scan

### Objective

Identify open network services.

### Command

```bash
nmap -sS 192.168.56.60
```

### Results

Open ports identified:

| Port | Service |
|--------|--------|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPC |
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

### Finding

A large number of services were exposed on the target system, increasing the overall attack surface.

---

## Phase 3: Service Enumeration

### Objective

Determine service versions and gather additional information.

### Command

```bash
nmap -sV 192.168.56.60
```

### Results

#### FTP

- vsftpd 2.3.4
- ProFTPD 1.3.1

#### SSH

- OpenSSH 4.7p1

#### HTTP

- Apache 2.2.8
- Apache Tomcat

#### SMB

- Samba SMBd
- Workgroup: WORKGROUP

#### Database Services

- MySQL 5.0.51a
- PostgreSQL 8.3

#### Additional Services

- Telnet
- SMTP
- DNS
- VNC
- IRC
- NFS
- Java RMI

### Finding

Service enumeration revealed multiple legacy services and several outdated software versions commonly used for penetration testing exercises within Metasploitable environments.

---

## Security Observations

The following observations were made during reconnaissance:

- Multiple remote administration services were exposed.
- SMB shares appear available.
- Telnet service was accessible.
- Multiple database services were exposed.
- Web services were running on multiple ports.
- The system exhibited a large attack surface.

These observations indicate that additional assessment and validation would be required to determine the actual security impact of each exposed service.

---

## Skills Demonstrated

- Network Reconnaissance
- Host Discovery
- Port Scanning
- Service Enumeration
- Risk Identification
- Linux Command Line
- Documentation
- Security Reporting
- Nmap Usage

---

## Screenshots

### Host Discovery
<img width="1398" height="392" alt="Host Discovery" src="https://github.com/user-attachments/assets/6956bd15-0009-469b-b580-c2c751656271" />



### Port Scan

<img width="1954" height="1308" alt="Port Scan" src="https://github.com/user-attachments/assets/f1db2a08-2e97-4720-b073-5899dc11051f" />


### Service Enumeration

<img width="2748" height="1330" alt="Service" src="https://github.com/user-attachments/assets/031469bb-78b1-43e8-9467-31db2225bc34" />


---

## Phase 4: SMB Enumeration

### Objective

Enumerate SMB shares and gather information about the target operating system.

### Commands Used

```bash
nmap --script smb-enum-shares 192.168.56.60
```

```bash
nmap --script smb-os-discovery 192.168.56.60
```

### SMB Shares Discovered

| Share | Type | Notes |
|---------|---------|---------|
| ADMIN$ | IPC | Administrative service share |
| IPC$ | IPC | Inter-process communication share |
| opt | Disk Share | File share discovered |
| print$ | Disk Share | Printer driver share |
| tmp | Disk Share | Shared temporary directory |

### Access Information

The IPC$ share reported READ/WRITE anonymous access during enumeration.

### Operating System Information

| Item | Result |
|---------|---------|
| Operating System | Unix |
| Samba Version | Samba 3.0.20-Debian |
| Hostname | metasploitable |
| Domain | localdomain |
| FQDN | metasploitable.localdomain |

### Security Observation

SMB enumeration provided detailed information about the target system, including hostname, domain information, shared resources, and the Samba software version. Information disclosure through SMB can assist attackers during later phases of an assessment by revealing potentially valuable target details.

### Evidence

Insert screenshots:

- smb-enum-shares.png
- <img width="1758" height="1186" alt="Screenshot 2026-12-10 183701" src="https://github.com/user-attachments/assets/9fa83140-b48a-4adb-bd3b-f253e4198644" />

- smb-os-discovery.png
- <img width="1540" height="526" alt="image" src="https://github.com/user-attachments/assets/826c1c2a-b115-4bb4-b772-7ed03dc9ac2b" />


---

## Lessons Learned

This assessment demonstrated how reconnaissance provides critical information during the early stages of a penetration test. By identifying active hosts, exposed services, and application versions, an attacker or security consultant can better understand a target's attack surface and prioritize future testing activities.

---

## Disclaimer

All testing was performed in a personally owned and isolated VMware lab environment for educational purposes. No unauthorized systems were scanned or assessed.
