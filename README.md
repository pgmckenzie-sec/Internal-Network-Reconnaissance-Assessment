# Internal-Network-Reconnaissance-Assessment
Internal Network Reconnaissance Assessment
Project Overview:
This project documents an internal reconnaissance assessment performed within my VMware cybersecurity lab using Kali Linux against a Metasploitable 2 target system.

The objective was to identify active services, enumerate network resources, and document findings in a professional format similar to what a junior penetration tester or security consultant would produce.

Lab Environment:
System	IP Address	Role
Kali Linux	192.168.56.40	Assessment Workstation
Metasploitable 2	192.168.56.60	Target System
Network:

192.168.56.0/24

Tools Used:
Kali Linux
Nmap
Linux Terminal
VMware Workstation

Assessment Scope:
The assessment was limited to the following host:
192.168.56.60

Activities Performed:
Host Discovery
Confirmed the target system was reachable on the network.

Port Scanning
Performed TCP port scans to identify exposed services.

Service Enumeration
Enumerated service versions and gathered information about:

FTP
SSH
HTTP
SMB
Database services
SMB Investigation
Collected SMB-related information and reviewed available network resources.

FTP Investigation
Investigated FTP configuration and anonymous access settings.

Operating System Detection
Performed operating system fingerprinting to identify the target platform.

Key Findings
Multiple network services were exposed.
Several legacy services were identified.
SMB and FTP services were accessible.
The system presented a broad attack surface for further analysis.
Additional vulnerability validation would be required before confirming security risks.
Skills Demonstrated
Network Reconnaissance
Host Discovery
Port Scanning
Service Enumeration
SMB Enumeration
FTP Enumeration
Linux Command Line
Documentation
Security Reporting


Host discovery scan
<img width="1398" height="392" alt="Host Discovery" src="https://github.com/user-attachments/assets/52e83181-59e9-4fcc-9aa9-9a76a4fc84bc" />


Port scan results
<img width="1954" height="1308" alt="Port Scan" src="https://github.com/user-attachments/assets/10a35688-1ecc-4d7d-aff0-ee8f53f03c6a" />


Lessons Learned:
This project improved my understanding of how reconnaissance supports penetration testing. I gained practical experience using Nmap, identifying exposed services, analyzing target information, and documenting findings in a structured security report.

Disclaimer:
This assessment was conducted exclusively in a personally owned and isolated lab environment for educational purposes.
