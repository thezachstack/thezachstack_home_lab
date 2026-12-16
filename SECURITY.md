# Security Policy

Last updated: 2026-12-16

Security is treated as a first-class concern throughout the THEZACHSTACK home lab, including infrastructure design, systems administration, network engineering, automation, and research.

---

## Secret Handling Rules

Do NOT commit:

- Passwords or authentication credentials
- API keys or authentication tokens
- SSH or TLS private keys
- Ansible Vault passwords
- Database dumps
- Sensitive internal network addressing
- Hardware serial numbers
- Unsanitized configuration exports
- Sensitive logs or packet captures
- Screenshots containing protected information
- Government, employer, customer, or controlled unclassified information (CUI)

All publicly shared configurations, scripts, and documentation must be sanitized before publication.

---

## Approved Secret Management Methods

- Ansible Vault
- GitHub Secrets for GitHub Actions
- External password managers
- Dedicated secrets management platforms
- Appropriately encrypted configuration files

Encryption keys and decryption credentials must be stored separately from encrypted content.

Credentials must never be hardcoded into publicly accessible scripts, playbooks, inventories, or configuration files.

---

## Infrastructure Security

Infrastructure security follows the principles of:

- Least privilege
- Defense in depth
- Network segmentation
- Centralized authentication
- Identity and access management
- Secure remote administration
- Host-based firewall management
- Centralized logging and monitoring
- Configuration accountability

Administrative services must not be unnecessarily exposed to public networks.

---

## Configuration Change Management

Infrastructure changes must follow a validation-first approach.

1. Inspect the existing system using read-only commands.
2. Establish the actual configuration and operational state.
3. Identify discrepancies or requirements.
4. Determine whether a change is necessary.
5. Evaluate potential security and operational impacts.
6. Implement approved changes.
7. Validate the resulting system state.
8. Document the changes and outcomes.

Configuration changes must not be implemented solely on assumptions.

---

## Automation and API Security

Automation workflows and API integrations must incorporate:

- Secure credential storage
- Least-privilege service accounts
- Scoped API permissions where supported
- Encrypted communications
- Certificate validation
- Input validation
- Authentication token protection
- Sanitized logging and command output

Automation must not bypass established infrastructure security controls.

---

## Repository Security

Contributors must review files before committing or submitting pull requests.

Recommended repository security controls include:

- Secret scanning
- Dependency vulnerability scanning
- Branch protection
- Pull request reviews
- Static code analysis
- Automation and configuration validation

The `.gitignore` file provides additional protection against accidental publication but does not replace proper secrets management.

---

## Accidental Secret Disclosure

If sensitive information is accidentally committed:

1. Revoke or rotate the exposed secret immediately.
2. Assess the scope and impact of the exposure.
3. Remove the sensitive information from the repository.
4. Rewrite Git history where necessary.
5. Review relevant access and authentication logs.
6. Validate remediation.
7. Document the incident without reproducing sensitive information.

Deleting a file does not guarantee that previously exposed information is no longer accessible.

---

## Vulnerability Reporting

Report security vulnerabilities privately to the repository maintainer.

Do not publish credentials, sensitive infrastructure information, or exploitable vulnerabilities through public GitHub issues.

Security testing must remain within explicitly authorized environments.

---

## Research and Experimentation

Cybersecurity research and infrastructure experimentation must:

- Remain within authorized environments.
- Preserve isolation between experimental and operational infrastructure.
- Avoid unnecessary disruption of established services.
- Protect sensitive information.
- Document security risks, findings, and remediation.

---

## Policy Maintenance

This policy will evolve alongside the infrastructure, automation workflows, and research objectives of the THEZACHSTACK home lab.

Security is not an afterthought. It is an infrastructure design requirement.
