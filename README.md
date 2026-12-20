# Enterprise Network Security & SOC Monitoring Lab

## Project Overview

A hands-on cybersecurity lab designed to simulate an enterprise network and Security Operations Center (SOC) environment using VMware, pfSense, Suricata, and Splunk Enterprise.

The project focuses on network segmentation, firewall enforcement, intrusion detection and prevention, centralized security monitoring, and security hardening.

## Technologies Used

| Technology | Purpose |
|---|---|
| VMware Workstation | Virtual infrastructure |
| pfSense | Firewall and network segmentation |
| Suricata | Intrusion Detection and Prevention (IDS/IPS) |
| Splunk Enterprise | SIEM and security monitoring |
| Ubuntu Server | Linux administration and network testing |
| Windows | Management workstation |
| GPG and SHA-256 | Backup encryption and integrity verification |

## Network Architecture

| Network | Subnet | Purpose |
|---|---|---|
| IT - VLAN 10 | 192.168.10.0/24 | IT administration |
| Employees - VLAN 20 | 192.168.20.0/24 | Employee network |
| Guests - VLAN 30 | 192.168.30.0/24 | Guest network |
| Management | 192.168.126.0/24 | Firewall administration |
| IPS Test | 172.31.250.0/24 | Controlled prevention testing |

## Security Implementation

### 1. Network Segmentation and Firewall
- Configured VLAN-based network segmentation.
- Implemented inter-network firewall policies.
- Restricted unauthorized management access.
- Validated permitted and blocked network traffic.

### 2. Intrusion Detection and Prevention
- Configured Suricata IDS and inline IPS.
- Developed custom detection and prevention rules.
- Verified intrusion alerts using controlled ICMP traffic.
- Successfully demonstrated packet blocking in IPS mode.

### 3. SIEM and SOC Monitoring
- Integrated pfSense and Suricata logs with Splunk.
- Correlated firewall and IDS/IPS events.
- Developed an Enterprise Security Monitoring dashboard with 11 panels, covering:
  - Firewall blocked events
  - Management access blocks
  - IDS alerts and IPS drops
  - Security event trends
  - Network traffic analysis
  - Source and destination IP analysis

### 4. Security Hardening
- Implemented Role-Based Access Control (RBAC).
- Created a restricted SOC Analyst role.
- Validated index-level access restrictions.
- Configured and verified HTTPS management access.
- Established an internal Certificate Authority (CA).

### 5. Backup and Integrity Verification
- Created an encrypted pfSense configuration backup.
- Protected Splunk configuration backups using AES-256 encryption.
- Verified Splunk archive readability.
- Confirmed backup transfer integrity using matching SHA-256 hashes.

## Validation Results

| Security Control | Result |
|---|---|
| Unauthorized management traffic blocking | Passed |
| Authorized management access | Passed |
| Suricata IDS detection | Passed |
| Suricata inline IPS prevention | Passed |
| Centralized log ingestion | Passed |
| SOC Analyst index restrictions | Passed |
| HTTPS certificate validation | Passed |
| Splunk backup integrity verification | Passed |

## SOC Monitoring Dashboard

![Enterprise Security Monitoring Dashboard](04-SIEM-and-Dashboard/04-Enterprise-Security-Monitoring-Dashboard..png)

[View Dashboard PDF](04-SIEM-and-Dashboard/04-Enterprise-Security-Monitoring-Dashboard..pdf)

## Project Documentation

| Section | Documentation |
|---|---|
| 01 | [Network Architecture](01-Network-Architecture/) |
| 02 | [Firewall and Segmentation](02-Firewall-and-Segmentation/) |
| 03 | [IDS/IPS](03-IDS-IPS/) |
| 04 | [SIEM and Dashboard](04-SIEM-and-Dashboard/) |
| 05 | [Security Hardening](05-Security-Hardening/) |
| 06 | [Backup and Recovery](06-Backup-and-Recovery/) |

## Skills Demonstrated

Network Security, Firewall Administration, VLANs, TCP/IP, IDS/IPS, SIEM, SPL, Security Event Analysis, SOC Monitoring, RBAC, PKI, TLS, Linux Administration, and Backup Integrity Verification.

## Lab Scope

This project was implemented in a controlled virtual lab for educational purposes. Testing used simulated traffic. Full disaster recovery restoration and production-scale validation were outside the project scope.

## Author

**Rand Alrumaihi**  
Information Technology | Cybersecurity | SOC & DFIR
