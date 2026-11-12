# Onikogō— Linux Infrastructure Homelab

A self-managed Linux infrastructure project focused on virtualization, systems administration, storage management, backup verification, and infrastructure maintenance.

Onikogō serves as a practical environment for deploying Linux systems, managing virtual machines, performing controlled maintenance, and developing administration skills through hands-on experimentation.

## Technology Stack

| Technology | Role |
|---|---|
| Proxmox VE 9.2 | Virtualization platform |
| Debian Linux | Underlying hypervisor operating system |
| Red Hat Enterprise Linux 10.2 | Linux administration training environment |
| TrueNAS | Virtualized storage experimentation |
| Bash | Linux command-line administration |
| APT / dpkg | Host package management |
| SSH | Remote system administration |

## Infrastructure Overview

The environment is built around an HP ProDesk 600 G3 MT running Proxmox VE.

The hypervisor hosts two configured virtual machines:

| VM | Purpose |
|---|---|
| RHEL administration lab | Linux configuration, system administration, and RHCSA preparation |
| TrueNAS lab | Storage experimentation and virtualization |

Both systems are used as lab environments rather than production services.

The host also maintains local filesystem and LVM-thin storage for Proxmox management and virtual machine resources.

For additional technical details, see [Infrastructure Architecture](docs/architecture.md).

## Infrastructure Administration

The project includes practical work involving:

- Proxmox host installation, configuration, and version upgrades.
- Linux virtual machine deployment and management.
- SSH-based administration and access configuration.
- Configuration and virtual machine backup procedures.
- SHA-256 integrity verification of transferred backups.
- Package management, upgrade preparation, and post-maintenance validation.
- Physical storage identification and expansion planning.

## Documented Maintenance

### Proxmox VE 9.1 → 9.2 Upgrade

On November 6, 2026, the Proxmox manager package was upgraded from **9.1.9 to 9.2.26**.

The maintenance process included backup preparation, package dependency checks, upgrade execution, and validation of the updated host environment.

[Read the maintenance report](docs/maintenance/proxmox-upgrade.md).

## Project Status

**Active homelab development**

The core Proxmox virtualization environment is operational, with additional storage configuration and infrastructure improvements planned.

Future work may include expanded storage capabilities, infrastructure automation, monitoring, and Kubernetes experimentation.

Planned features are not represented as currently deployed services.

## Documentation

- [Infrastructure Architecture](docs/architecture.md)
- [Proxmox Upgrade and Validation](docs/maintenance/proxmox-upgrade.md)

## Author

Developed and maintained by [Ichika137](https://github.com/Ichika137).