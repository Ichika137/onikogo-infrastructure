# Onikogō - Linux Infrastructure Homelab

A self-managed Linux infrastructure project focused on virtualization, systems administration, storage management, backup verification, and infrastructure maintenance.

Onikogō serves as a practical environment for deploying Linux systems, managing virtual machines, performing controlled maintenance, and developing administration skills through hands-on experimentation.

## Technology Stack

| Technology | Role |
|---|---|
| Proxmox VE 9.2 | Virtualization platform |
| Debian Linux | Underlying hypervisor operating system |
| Red Hat Enterprise Linux 10.2 | Linux administration training environment |
| TrueNAS | Virtualized storage experimentation |
| OpenZFS | Storage pools, datasets, encryption, and snapshots |
| LSI SAS3008 HBA | Physical storage controller with PCIe passthrough |
| SMB / CIFS | Authenticated network file sharing |
| systemd | Persistent network storage automounting |
| Bash | Linux command-line administration |
| APT / dpkg | Host package management |
| SSH | Remote system administration |

## Infrastructure Overview

The environment is built around an HP ProDesk 600 G3 MT running Proxmox VE.

The hypervisor hosts two configured virtual machines:

| VM | Purpose |
|---|---|
| RHEL administration lab | Linux configuration, system administration, and RHCSA preparation |
| TrueMEAWS (TrueNAS) | Virtualized ZFS storage and autheticated SMB file sharing |

Both systems operate as homelab environments rather than production services.

The host also maintains local filesystem and LVM-thin storage for Proxmox management and virtual machine resources.

For additional technical details, see [Infrastructure Architecture](docs/architecture.md).

## Infrastructure Administration

The project includes practical work involving:

- Proxmox host installation, configuration, and version upgrades.
- Linux virtual machine deployment and management.
- PCIe passthrough of a dedicated storage controller.
- ZFS storage administration, dataset encryption, and access controls.
- SMB network file sharing and Linux CIFS integration.
- Automated snapshot scheduling and individual-file recovery.
- Persistent network mounts using systemd automount.
- SSH-based administration and access configuration.
- Configuration and virtual machine backup procedures.
- SHA-256 integrity verification of transferred backups.
- Package management, upgrade preparation, and post-maintenance validation.
- Physical storage identification and expansion planning.

## Storage Infrastructure

### TrueMEAWS - Virtualized ZFS Storage

Deployed TrueNAS Community Edition as a Proxmox virtual machine with direct PCIe passthrough of an LSI SAS3008 storage controller.

The deployment provides centralized network storage through a ZFS pool with three datasets, including one passphrase-encrypted dataset.

Key implementation and validation milestones:

- Configured physical storage controller passthrough and verified disk visibility within TrueNAS.
- Validated physical SSD health using SMART short and extended self-tests.
- Configured ZFS datasets with NFSv4 access control lists and authenticated SMB shares.
- Implemented automated daily snapshots with dataset-specific retention policies.
- Successfully restored an intentionally deleted file from a ZFS snapshot.
- Configured Fedora Linux CIFS mounts using systemd automount.
- Verified network storage accessibility after a client reboot.

Current limitation: The storage pool uses a single physical SSD without disk redundancy. Independent backup coverage and future storage expansion remain planned improvements.

[Read the TrueMEAWS storage deployment case study](docs/storage/truemeaws-zfs-storage.md).

## Documented Maintenance

### Proxmox VE 9.1 → 9.2 Upgrade

On November 6, 2026, the Proxmox manager package was upgraded from **9.1.9 to 9.2.26**.

The maintenance process included backup preparation, package dependency checks, upgrade execution, and validation of the updated host environment.

[Read the maintenance report](docs/maintenance/proxmox-upgrade.md).

## Project Status

**Active homelab development**

The core Proxmox virtualization environment and TrueMEAWS network storage deplyment are operational.

Validated capabilities include controller passthrough, ZFS dataset management, authenticated network file sharing, automated snapshots, individual-file recovery, and Linux automount persistence.

Current and planned improvements include:

- Dedicated active cooling for the storage controller.
- Independent storage backups and recovery validation.
- Storage redundancy through a potential ZFS mirror.
- Continued RHEL administration and RHCSA laboratory exercises.
- Infrastructure automation and monitoring.
- Potential Kubernetes experimentation.

Planned features are not represented as currently deployed services.

## Documentation

- [Infrastructure Architecture](docs/architecture.md)
- [Proxmox Upgrade and Validation](docs/maintenance/proxmox-upgrade.md)
- [TrueMEAWS - Virtualized ZFS Storage infrastructure](docs/storage/truemeaws-zfs-storage.md)

## Author

Developed and maintained by [Ichika137](https://github.com/Ichika137).