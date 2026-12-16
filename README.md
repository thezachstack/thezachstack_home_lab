# THEZACHSTACK Home Lab

Welcome to **thezachstack**, where skills... AND switches... are always STACKED for success!

This is a collaborative home lab and systems research environment for studying, building, breaking, and rebuilding modern enterprise and service-provider infrastructure.

While the lab is rooted in my personal work and research, this is NOT a solo effort! The project is designed to grow over time with contributions from other engineers, students, and collaborators who share an interest in infrastructure, automation, cybersecurity, and applied computer science.

This lab serves four purposes:

1. Hands-on systems and network engineering practice.
2. A sandbox for automation, virtualization, and orchestration.
3. A research-backed environment aligned with doctoral-level computer science study.
4. A platform for cybersecurity, artificial intelligence, machine learning, and emerging technology experimentation.

Everything here is designed to be reproducible, documented, and intentionally layered—from physical hardware up through control planes and automation.

---

## Lab Philosophy

- **Build it for real:** Prefer real hardware where feasible, virtualize where it makes sense.
- **Document everything:** If it isn’t written down, it didn’t happen.
- **Break things on purpose:** Failure modes are first-class learning objectives.
- **Theory meets practice:** Architectural decisions are informed by computer science theory, not just vendor documentation.
- **Collaboration over isolation:** Good systems are built and improved through shared effort and peer review.
- **Validate before changing:** Inspect and understand the existing environment before implementing configuration changes.
- **Automate with intent:** Prioritize repeatability, consistency, idempotency, and configuration accountability.
- **Security by design:** Incorporate security throughout the infrastructure lifecycle.

---

## Physical Infrastructure

### Rack

- 12U open-frame rack
- Rack-mounted power distribution unit (PDU)
- Structured power and network cabling

### Compute

- HP ProLiant DL360 Gen9 — primary virtualization host
- Dell OptiPlex 7040 — Ubuntu management workstation and automation control node

### Networking

- Cisco ISR 2811 router
- Cisco Catalyst 3550 switch
- Cisco Aironet 2802i wireless access point — powered; operational integration pending
- Structured Ethernet cabling and labeling

---

## Virtualization & Core Platforms

### Proxmox Virtual Environment (VE)

- Primary virtualization platform
- Virtual machine provisioning and lifecycle management
- Virtual networking and bridge configuration
- Infrastructure management through REST APIs
- Automation and orchestration experimentation

### Linux

- Ubuntu
- Debian-based systems
- Red Hat Enterprise Linux
- System administration and service management
- Package management
- Networking and storage
- Operating system hardening

### Cisco Modeling Labs (CML)

- Virtual network topology development
- Network configuration and protocol experimentation
- API-driven network automation
- Integration with infrastructure automation workflows

### Apache CloudStack

- Infrastructure orchestration research
- Multi-tenant architecture concepts
- Cloud management and control-plane experimentation
- Current deployment status pending revalidation

---

## Networking & Traffic Engineering

- IEEE 802.1Q VLAN segmentation
- Layer 2 switching
- Layer 3 routing and inter-VLAN routing
- Management, infrastructure, and sandbox network segmentation
- Virtual networking
- Network access controls
- Packet capture and protocol analysis
- LAN-to-WAN simulation
- Network service integration

### Research & Development

- IEEE 1588 Precision Time Protocol (PTP)
- Network Time Protocol (NTP)
- Sensor-to-concentrator communication architectures
- Network telemetry
- SD-WAN
- Network performance and latency analysis
- NETCONF and RESTCONF
- Network programmability

---

## Core Infrastructure Services

| Technology | Purpose |
|---|---|
| BIND9 | DNS and name resolution |
| OpenLDAP | Centralized directory services |
| Keycloak | Identity and access management |
| SSSD | Linux identity and authentication integration |
| Chrony | Network time synchronization |
| HAProxy | Reverse proxy and load balancing |
| OpenSSH | Secure remote administration |
| Firewalld | Host-based firewall management |
| QEMU Guest Agent | Virtual machine management integration |
| Tailscale | Secure overlay networking |

These technologies represent implemented or actively developed infrastructure capabilities. Individual service health and configuration status are maintained through operational validation.

---

## Automation & Programmability

Ansible serves as the primary configuration management and systems automation platform.

### Automation Capabilities

- Role-based configuration management
- Centralized inventory management
- Automated Linux system onboarding
- SSH configuration and hardening
- DNS and time synchronization configuration
- LDAP and SSSD integration
- Firewall configuration
- Centralized logging configuration
- Monitoring agent deployment
- Package management and maintenance
- Virtual machine provisioning and onboarding workflows

### Languages & Tools

- Ansible
- Python
- Bash
- YAML
- JSON
- Git and GitHub
- REST APIs
- curl
- Postman
- tcpdump

### Integration & Development

- Proxmox API
- Cisco Modeling Labs API
- REST API integration
- HTTPS webhooks
- Automated inventory generation
- Infrastructure state discovery
- Configuration drift detection
- Infrastructure as Code (IaC)
- Terraform — planned

---

## Monitoring, Logging & Observability

### Zabbix

- Infrastructure monitoring
- Host availability and service health
- Performance metrics
- Monitoring agent management
- Alerting and event management

### Grafana

- Infrastructure visualization
- Metrics dashboards
- Observability experimentation

### Rsyslog

- Centralized system logging
- Remote log collection
- Infrastructure event analysis

### Research & Development

- Security Information and Event Management (SIEM)
- Elasticsearch and Kibana
- Log aggregation and correlation
- API-driven telemetry
- Event-driven automation
- Vulnerability management

---

## Cybersecurity

Security is incorporated throughout the design, deployment, and management of the lab.

Areas of implementation and research include:

- Network segmentation
- Bastion host architecture
- Centralized authentication
- Identity and access management (IAM)
- Single sign-on (SSO)
- Secure remote administration
- Host-based firewall management
- Least privilege
- Operating system hardening
- Centralized logging and auditing
- Vulnerability management
- Configuration management
- Cybersecurity risk management
- Asset management
- Security monitoring and incident response

---

## Infrastructure Governance & Configuration Management

The lab follows an infrastructure management approach that distinguishes intended configuration from actual and observed system state.

| Data Source | Authoritative Responsibility |
|---|---|
| Git | Intended configuration and version-controlled changes |
| Proxmox | Actual virtual machine and hypervisor state |
| DNS | Name resolution |
| Zabbix | Observed infrastructure health and monitoring coverage |

### Development Objectives

- Authoritative data ownership
- Infrastructure inventory reconciliation
- Bidirectional configuration drift detection
- Reconciliation policy development
- Configuration Management Database (CMDB)
- Infrastructure lifecycle management
- Automated compliance validation

Authoritative data ownership, bidirectional drift detection, and reconciliation policy development are prerequisites for CMDB implementation.

---

## Artificial Intelligence & Machine Learning

Planned research and experimentation include:

- Artificial neural networks
- Supervised and unsupervised learning
- Deep learning
- Infrastructure anomaly detection
- Predictive analytics
- Time-series forecasting
- Computer vision
- Natural language processing
- Transformer architectures
- Intelligent infrastructure monitoring
- AI-assisted network and systems automation
- GPU-accelerated computing

These research areas are intended to bridge doctoral-level computer science coursework with practical infrastructure engineering applications.

---

## Current Research & Development Focus

- IEEE 1588 Precision Time Protocol (PTP)
- Precision timing and synchronization architectures
- Sensor-to-concentrator communication
- REST API integration
- HTTPS webhooks and JSON payloads
- Packet-level network analysis
- API-driven infrastructure automation
- Infrastructure inventory reconciliation
- Configuration drift detection

Experimental technologies are evaluated against existing infrastructure before implementation to preserve established services and operational stability.

---

## Documentation Structure

This repository is intended to support contributions from multiple authors and will contain:

- Architecture diagrams
- Physical and logical network topologies
- Infrastructure inventories
- Build notes and design decisions
- Sanitized configuration examples
- Automation workflows
- API integration examples
- Validation and testing procedures
- Failure analysis and recovery notes
- Cybersecurity implementation documentation
- Research-aligned reflections
- Technical lessons learned

Sensitive configurations, credentials, private keys, and other protected operational information are excluded from public documentation.

Nothing here is “magic.” If something works, there will be a documented explanation of *why*.

---

## Intended Outcomes

- Deepen practical understanding of enterprise and service-provider systems.
- Bridge computer science theory with operational reality.
- Develop repeatable infrastructure deployment and management workflows.
- Integrate cybersecurity throughout the infrastructure lifecycle.
- Explore artificial intelligence and machine learning applications within infrastructure engineering.
- Build a shared reference platform for automation and research projects.
- Create artifacts that others can learn from, critique, and extend.

---

## About This Project

This lab is led by a United States Marine Corps veteran, doctoral student in computer science, and professional network and systems engineer with a background in government contracting.

The project is intentionally structured to support **multiple contributors** over time, encouraging collaboration across network engineering, systems administration, cybersecurity, automation, and computer science.

---

## Status

🚧 **Actively evolving.**

Infrastructure is continuously evaluated, expanded, documented, and refined.

Expect rough edges, refactors, and occasional chaos.

That’s the point.
