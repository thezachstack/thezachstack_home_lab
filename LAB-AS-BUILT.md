# THEZACHSTACK — Lab as Built

Last updated: 2026-12-16  
Author: thezachstack  
Document type: Infrastructure As-Built Record  
Classification: Public / Sanitized

---

## 1. Purpose

This document maintains the documented infrastructure baseline for the THEZACHSTACK home lab, including physical hardware, network architecture, virtualization, infrastructure services, configuration management, security, and observability.

This document reflects implemented infrastructure rather than intended future architecture. Planned implementations and research objectives are maintained separately in the THEZACHSTACK Home Lab Master Progression Tracker.

Infrastructure changes must be based on observed system state and validated requirements.

---

## 2. Infrastructure Status

| Component | Status |
|---|---|
| Physical rack infrastructure | Implemented |
| Proxmox VE | Operational |
| Ubuntu management workstation | Operational |
| Cisco routing and switching | Implemented |
| Network segmentation | Implemented; current configuration requires revalidation |
| Cisco Aironet wireless | Powered; not operational |
| Core infrastructure services | Implemented |
| Ansible configuration management | Implemented |
| Automated Linux onboarding | Implemented |
| Centralized authentication | Implemented |
| Centralized logging | Implemented |
| Infrastructure monitoring | Implemented |
| Cisco Modeling Labs API integration | Validated |
| Apache CloudStack | Current status unverified |

Implemented status indicates that a capability has been deployed or developed. It does not independently establish current service health.

---

## 3. Physical Hardware Inventory

| Hardware | Role |
|---|---|
| HP ProLiant DL360 Gen9 | Primary virtualization host |
| Dell OptiPlex 7040 | Ubuntu management workstation and Ansible control node |
| Cisco ISR 2811 | Network routing |
| Cisco Catalyst 3550 | Network switching |
| Cisco Aironet 2802i | Wireless access point |
| Cisco AIR-PWRINJ6 | Wireless access point power injector |
| 12U open-frame rack | Physical infrastructure housing |
| Rack-mounted PDU | Infrastructure power distribution |

Detailed hardware specifications, serial numbers, physical port assignments, and power distribution mappings are maintained separately from public documentation.

---

## 4. Network Architecture

The lab incorporates physical and virtual networking to support infrastructure management, service delivery, network segmentation, and isolated experimentation.

### Network Segments

- Management network
- Internal infrastructure network
- Sandbox and testing network

### Networking Components

- Cisco IOS routing and switching
- Proxmox virtual network bridges
- BIND9 DNS infrastructure
- Host-based firewall controls
- Bastion host architecture
- Tailscale overlay networking

### Internal Namespace

The lab maintains an internal DNS namespace for infrastructure name resolution.

Detailed IP addressing, VLAN assignments, routing tables, firewall policies, and physical interface mappings are maintained in private operational documentation.

### Wireless Infrastructure

The Cisco Aironet 2802i is powered through an external PoE injector. Wireless service integration has not been completed.

---

## 5. Virtualization Infrastructure

### Proxmox Virtual Environment

Proxmox VE is the primary virtualization platform, hosted on the HP ProLiant DL360 Gen9.

Infrastructure capabilities include:

- Virtual machine hosting
- Virtual machine lifecycle management
- Virtual networking
- Network bridge configuration
- Infrastructure API access
- QEMU Guest Agent integration
- Automated virtual machine onboarding workflows

Proxmox serves as the authoritative source for actual virtual machine and hypervisor state.

### Operating Systems

The lab incorporates Linux-based operating systems, including:

- Ubuntu
- Debian
- Red Hat Enterprise Linux

### Apache CloudStack

Apache CloudStack was previously deployed as part of infrastructure orchestration and cloud management experimentation.

The current deployment status has not been revalidated. CloudStack is not treated as a prerequisite for the existing Proxmox infrastructure.

---

## 6. Infrastructure Service Inventory

The following inventory reflects previously documented infrastructure systems. Current runtime state must be validated against Proxmox, DNS, Ansible inventory, and monitoring data.

| System | Primary Function |
|---|---|
| pve | Proxmox virtualization |
| ansible-rhel | Ansible automation environment |
| dns01 | BIND9 DNS services |
| ldap01 | OpenLDAP directory services |
| keycloak01 | Identity and access management |
| bastion01 | Secure administrative access |
| proxy01 | HAProxy reverse proxy |
| rsyslog01 | Centralized logging |
| zabbix01 | Infrastructure monitoring |
| grafana01 | Infrastructure visualization |
| router1 | Physical network routing |
| switch1 | Physical network switching |

Sandbox and temporary testing systems are maintained through the applicable infrastructure inventory sources rather than a static public host list.

---

## 7. Core Infrastructure Services

| Technology | Function |
|---|---|
| BIND9 | Internal DNS and name resolution |
| OpenLDAP | Centralized directory services |
| Keycloak | Identity and access management |
| SSSD | Linux authentication integration |
| Chrony | NTP-based time synchronization |
| HAProxy | Reverse proxy services |
| OpenSSH | Secure remote administration |
| Firewalld | Host-based firewall management |
| Rsyslog | Centralized logging |
| Zabbix | Infrastructure monitoring |
| Grafana | Metrics visualization |
| QEMU Guest Agent | Virtual machine management integration |
| Tailscale | Overlay networking |

Individual service configuration, availability, dependencies, and monitoring coverage are subject to operational validation.

---

## 8. Configuration Management & Automation

Ansible serves as the primary infrastructure configuration management platform.

### Automation Repository

The working Ansible repository maintains:

- Inventories
- Roles
- Playbooks
- Automation scripts
- Host and group variables
- Linux onboarding workflows

### Documented Ansible Roles

| Role | Function |
|---|---|
| common | Common system configuration |
| ssh | SSH configuration and hardening |
| chrony | Time synchronization |
| firewalld | Host-based firewall configuration |
| rsyslog | Centralized logging configuration |
| qemu_guest | QEMU Guest Agent configuration |
| ldap | LDAP integration |
| sssd | Centralized Linux authentication |
| zabbix_agent | Monitoring agent configuration |
| dnf | DNF package management |

### Documented Automation Components

- `lab.yml` — infrastructure inventory
- `playbooks/onboarding/onboard-linux.yml` — Linux onboarding
- `scripts/generate-onboarding-inventory.sh` — onboarding inventory generation
- `vm-onboard.yml` — virtual machine onboarding workflow
- `playbooks/dnf-maintenance.yml` — DNF package maintenance

### Documented Inventory Groups

- `linux_servers`
- `onboarding_targets`
- `test_systems`
- `network_devices`
- `proxmox`

The working automation repository is maintained separately from this public infrastructure documentation repository.

---

## 9. Network Simulation & API Integration

### Cisco Modeling Labs

Cisco Modeling Labs Personal Plus supports network simulation, protocol experimentation, and network automation development.

Documented capabilities include:

- Virtual network topology development
- Network configuration testing
- REST API interaction
- API-driven automation experimentation

Cisco Modeling Labs API connectivity has been previously validated.

### Proxmox API

The Proxmox API supports infrastructure discovery, virtual machine management, and automation development.

API credentials, authentication tokens, and sensitive endpoint details are excluded from public documentation.

---

## 10. Monitoring, Logging & Observability

### Zabbix

- Infrastructure monitoring
- Host availability monitoring
- System performance monitoring
- Monitoring agent management
- Infrastructure health observation

### Grafana

- Infrastructure metrics visualization
- Dashboard development
- Observability experimentation

### Rsyslog

- Centralized system logging
- Remote log collection
- Infrastructure event analysis

Monitoring coverage, dashboard availability, and log ingestion must be validated against the actual infrastructure inventory.

---

## 11. Security Architecture

The lab incorporates the following documented security mechanisms:

- Network segmentation
- Bastion host architecture
- Secure remote administration
- Centralized authentication
- Identity and access management
- Host-based firewall management
- SSH configuration management
- Centralized logging
- Version-controlled configuration management

Security controls are evaluated against observed infrastructure state before configuration changes are implemented.

Sensitive operational information is excluded from public documentation.

---

## 12. Infrastructure Data Ownership

Infrastructure state is represented through multiple authoritative sources, each responsible for a specific category of information.

| Data Source | Authoritative Responsibility |
|---|---|
| Git | Intended configuration and version-controlled changes |
| Proxmox | Actual virtual machine and hypervisor state |
| DNS | Name resolution |
| Zabbix | Observed infrastructure health and monitoring coverage |

This as-built document provides a human-readable infrastructure baseline. It does not supersede the authoritative operational data sources.

Discrepancies between intended, actual, and observed infrastructure state must be investigated before reconciliation.

---

## 13. Operational Validation Policy

Configuration changes must not be implemented solely on assumptions or discrepancies in documentation.

The operational validation process consists of:

1. Inspect the existing infrastructure using read-only commands.
2. Identify the actual system or configuration state.
3. Compare observed state against intended configuration.
4. Identify and document discrepancies.
5. Determine whether a configuration change is necessary.
6. Implement approved changes.
7. Validate the resulting system state.
8. Update the applicable documentation and configuration records.

Existing operational services must be preserved unless a validated requirement establishes the need for modification.

---

## 14. Known Limitations & Unverified State

| Component | Limitation |
|---|---|
| Cisco Aironet 2802i | Powered but not operational |
| Apache CloudStack | Current deployment status unverified |
| Network topology | Current VLAN, routing, and interface mappings require reconciliation |
| Infrastructure inventory | Requires reconciliation across authoritative data sources |
| Monitoring coverage | Requires comparison against actual infrastructure inventory |
| Backup and recovery | Current coverage and restoration readiness require validation |
| IEEE 1588 PTP | Experimental implementation not yet established |

Chrony remains the established NTP-based time synchronization mechanism. PTP experimentation must not disrupt existing time synchronization services.

---

## 15. Development Tracking

Future implementations, research objectives, infrastructure improvements, and experimental technologies are maintained in the THEZACHSTACK Home Lab Master Progression Tracker.

This separation ensures that the as-built document reflects documented infrastructure rather than anticipated capabilities.

Planned technologies must not be represented as operational until implementation and validation have been completed.

---

## 16. Documentation & Security Requirements

Public documentation must not contain:

- Passwords or authentication credentials
- API tokens
- SSH private keys
- TLS private keys
- Database dumps
- Sensitive internal network addressing
- Hardware serial numbers
- Unsanitized configuration exports
- Sensitive operational logs

Refer to `SECURITY.md` for repository security and secret-handling requirements.

---

## 17. Change Log

| Date | Description |
|---|---|
| 2026-02-04 | Initial as-built infrastructure documentation |
| 2026-12-16 | Revised infrastructure baseline to reflect documented Proxmox, networking, automation, identity, monitoring, logging, and API integration development. Removed obsolete CloudStack dependencies and separated future development objectives from the as-built record. |

---

## 18. Verification Status

This revision reflects previously documented implementation and testing activities.

A comprehensive live infrastructure reconciliation has not yet been performed for this revision. Individual hardware, virtual machine, network, service, and automation states remain subject to operational validation.

Documentation must be updated whenever validated infrastructure changes occur.

---

**THEZACHSTACK**

Where skills... AND switches... are always STACKED for success!
