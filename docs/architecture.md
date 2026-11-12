# Onikogō — Infrastructure Architecture

## Architecture Overview

```text
                  Local Network
                        |
                  1 GbE Ethernet
                        |
           +-------------------------+
           |         ONIKOGO         |
           |  HP ProDesk 600 G3 MT   |
           |-------------------------|
           |     Proxmox VE 9.2      |
           |                         |
           |  +-------------------+  |
           |  | VM 100            |  |
           |  | TrueNAS Lab       |  |
           |  +-------------------+  |
           |                         |
           |  +-------------------+  |
           |  | VM 101            |  |
           |  | RHEL 10.2 Lab     |  |
           |  +-------------------+  |
           |                         |
           |  Local / Local-LVM      |
           +-------------------------+
                        |
               Physical Storage
               Toshiba NVMe SSD
```

*Logical representation of the current virtualization environment. The diagram omits internal network addressing and unverified configuration details.*

## Physical Host

| Component | Specification |
|---|---|
| System | HP ProDesk 600 G3 MT |
| Processor | Intel Core i5-7500 |
| CPU topology | 4 cores / 4 threads |
| System memory | Approximately 24 GB |
| Hypervisor | Proxmox VE 9.2.26 |
| Kernel | Linux 7.0.14-28-pve |
| Boot device | 256 GB Toshiba NVMe SSD |
| Network interface | Intel I219-LM Gigabit Ethernet |

The host provides the compute, memory, and local storage resources used by the virtual machines.

## Virtualization Layer

Proxmox VE provides centralized management of the host's virtual machines, virtual storage resources, and system administration functions.

### Configured Virtual Machines

| VMID | Name | Role | Allocated RAM | Boot Disk |
|---|---|---|---|---|
| 100 | `truemeaws` | TrueNAS storage lab | 8 GB | 32 GB |
| 101 | `rhcsa-lab01` | RHEL administration lab | 4 GB | 32 GB |

**VM 100 — TrueNAS**

Provides an environment for experimenting with storage management and virtualized NAS configurations.

**VM 101 — RHEL**

Provides an environment for practicing Linux system administration, system configuration, package management, and RHCSA-related exercises.

Both virtual machines were registered but stopped during the November 12, 2026 inventory review.

## Storage Architecture

The primary NVMe SSD contains the Proxmox installation and its configured storage resources.

| Storage ID | Type | Role |
|---|---|---|
| `local` | Directory | Host-managed file storage |
| `local-lvm` | LVM-thin | Virtual disk storage |

The host also contains additional SATA SSDs that have not yet been integrated into Proxmox-managed storage.

Future storage changes will be documented after installation and validation.

## Network Architecture

Onikogō connects to the local network through its onboard Gigabit Ethernet interface.

The current public documentation intentionally excludes internal addressing, network credentials, and host-specific configuration details.

Additional network segmentation and service exposure are not represented as deployed capabilities.

## Administration and Maintenance

Host administration includes:

- Linux command-line management.
- SSH-based remote access.
- Proxmox virtual machine management.
- APT package management and platform updates.
- Virtual machine and host configuration backups.
- SHA-256 verification of transferred backup files.
- System inventory and post-maintenance checks.

A documented Proxmox VE upgrade from version 9.1.9 to 9.2.26 was completed on November 6, 2026.

See [Proxmox Upgrade and Validation](maintenance/proxmox-upgrade.md).

## Future Development

Potential infrastructure improvements include:

- Additional storage controller integration.
- Expansion of available storage resources.
- Infrastructure monitoring and automation.
- Additional virtualization workloads.
- Kubernetes and container orchestration experimentation.

These are planned areas of development rather than currently deployed services.

---

**Project:** Onikogō Linux Infrastructure Homelab
**Documentation:** November 2026