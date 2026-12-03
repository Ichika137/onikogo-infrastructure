# Onikogō — Infrastructure Architecture

## Architecture Overview

```text

                         Local Network
                               |
                  +-------------------------+
                  |     NETGEAR MS308       |
                  |   8-Port 2.5GbE Switch  |
                  |       Unmanaged         |
                  +------------+------------+
                               |
                 +-------------+-------------+
                 |                           |
            1 GbE Link                 Ethernet Link
                 |                           |
      +----------------------+     +----------------------+
      |       ONIKOGŌ        |     |  Fedora Workstation  |
      | HP ProDesk 600 G3 MT |     |                      |
      |    Proxmox VE 9.2    |     |    SMB 3.1.1 / CIFS  |
      |                      |     |    systemd automount |
      | VM 100: TrueMEAWS    |     |    Yazi file manager |
      |  TrueNAS CE 25.10.8  |     +----------------------+
      |  ZFS Pool: hakuzo    |
      |         |            |
      |  PCIe Passthrough    |
      |  LSI SAS3008 HBA     |
      |  SATA SSD            |
      |                      |
      | VM 101: RHEL 10.2    |
      |                      |
      | Proxmox Storage:     |
      |  local / local-lvm   |
      |  lab-ssd             |
      +----------------------+

```

*Logical representation of the validated virtualization and storage environment. Internal network addresses, credentials, and sensitive configuration details are intentionally omitted.*

## Physical Host

| Component | Specification |
|---|---|
| System | HP ProDesk 600 G3 MT |
| Processor | Intel Core i5-7500 |
| CPU topology | 4 cores / 4 threads |
| System memory | Approximately 24 GB |
| Hypervisor | Proxmox VE 9.2.26 |
| Kernel | Linux 7.0.14-28-pve (November 2026 inventory) |
| Boot device | 256 GB Toshiba NVMe SSD |
| Network interface | Intel I219-LM Gigabit Ethernet |
| Storage controller | LSI 9300-8i / SAS3008 HBA |

The host provides compute, memory, networking, and virtual machine management.

A dedicated storage controller is passed directly to the TrueNAS virtual machine for physical storage management.

## Virtualization Layer

Proxmox VE manages virtual machines, host storage resources, hardware passthrough, and infrastructure maintenance.

### Configured Virtual Machines

| VMID | Name | Role | Allocated RAM | Boot Disk |
|---|---|---|---|---|
| 100 | `truemeaws` | TrueNAS network storage | 8 GB | 32 GB |
| 101 | `rhcsa-lab01` | RHEL administration lab | 8 GB | 32 GB |

### VM 100 — TrueMEAWS

**Operating system:** TrueNAS Community Edition 25.10.8

TrueMEAWS provides virtualized network-attached storage using a dedicated PCIe storage controller passed through from Proxmox.

Its deployment includes:

- Physical SSD management through the passed-through HBA.
- ZFS storage pools and datasets.
- Dataset-level encryption.
- NFSv4 access control lists.
- Authenticated SMB network shares.
- Automated ZFS snapshots.
- Validated single-file recovery.

### VM 101 — RHEL Administration Lab

**Operating system:** Red Hat Enterprise Linux 10.2

The RHEL VM provides an environment for practical Linux administration and RHCSA certification preparation.

Planned laboratory activities include user management, permissions, package administration, storage, system services, and SELinux.

Both virtual machines are used for homelab experimentation and development rather than production workloads.

## Storage Architecture

Onikogō separates Proxmox-managed virtual storage from the physical disks managed directly by TrueMEAWS.

### Proxmox Host Storage

| Storage ID | Type | Purpose |
|---|---|---|
| `local` | Directory | Host-managed files, backups, and installation media |
| `local-lvm` | LVM-thin | Virtual machine disk storage |
| `lab-ssd` | LVM-thin | Additional virtual disk capacity for lab workloads |

The Proxmox installation resides on the Toshiba NVMe SSD.

An additional Kingston SATA SSD was prepared and configured as a separate LVM-thin storage resource for lab use.

### TrueMEAWS Physical Storage

An LSI 9300-8i HBA is passed directly to the TrueNAS virtual machine using PCIe passthrough.

A Samsung 860 EVO 500GB SSD is attached through this controller.

The drive was validated with SMART short and extended self-tests before deployment.

### ZFS Storage

**Pool:** `hakuzo`

**Current topology:** Single physical SSD

**Auto TRIM:** Enabled

| Dataset | Role | Encryption |
|---|---|---|
| `mukuro` | Private storage | Passphrase-encrypted |
| `kurogane` | Development storage | Unencrypted |
| `mon` | General storage | Unencrypted |

Each dataset supports authenticated SMB access with NFSv4 ACL-based permissions.

**Storage limitation:** The current ZFS pool does not have disk redundancy. Snapshots cannot protect against complete physical disk failure, and independent backup coverage remains an outstanding requirement.

## Network Architecture

Onikogō connects to the local network through its onboard Gigabit Ethernet interface.

TrueMEAWS serves authenticated SMB shares to a Fedora Linux workstation using SMB 3.1.1.

The Linux client uses CIFS with systemd automount for persistent, on-demand access.

```text
          TrueMEAWS / ZFS
                 |
          SMB 3.1.1 Shares
                 |
           Local Network
                 |
          Fedora Workstation
                 |
           systemd automount
                 |
           File Management
           CLI / Yazi
```

Client-side automount persistence and successful access to all three shares were verified after a Fedora reboot.

The public documentation intentionally excludes internal IP addresses, credentials, and private authentication details.

No internet-facing SMB exposure or additional network segmentation is claimed.

### Physical Network Switch

| Component | Specification |
|---|---|
| Manufacturer | NETGEAR |
| Model | MS308 |
| Type | Unmanaged Ethernet switch |
| Ports | 8 × 2.5GbE |
| Proxmox host interface | Intel I219-LM, 1GbE |
| Host connection speed | Up to 1Gbps |

The NETGEAR MS308 provides wired network connectivity for the homelab infrastructure.

Although the switch supports multi-gigabit Ethernet, the Proxmox host currently uses a Gigabit Ethernet network interface, limiting its direct network connection to 1Gbps.

The switch is unmanaged and does not provide configurable VLAN segmentation or managed switching features.

## Data Protection and Recovery

### Automated ZFS Snapshots

Dataset-specific daily snapshots are configured:

| Dataset role | Frequency | Retention |
|---|---|---|
| Private storage | Daily | 1 month |
| Development storage | Daily | 1 week |
| General storage | Daily | 1 week |

The first scheduled snapshot execution was verified in November 2026.

### Recovery Validation

A controlled single-file recovery test was completed successfully.

The procedure involved creating a test file, capturing a ZFS snapshot, deleting the original file, and restoring the file from the snapshot.

Recovered contents were validated through SMB, including successful subsequent write access.

The exercise demonstrated logical file recovery without rolling back the entire dataset.

It did not test physical storage failure recovery.

For detailed implementation and test results, see [TrueMEAWS — Virtualized ZFS Storage Infrastructure](storage/truemeaws-zfs-storage.md).

## Administration and Maintenance

Infrastructure administration includes:

- Linux command-line management.
- SSH-based remote access.
- Proxmox virtual machine lifecycle management.
- PCIe passthrough configuration and validation.
- LVM-thin storage administration.
- ZFS dataset management and snapshot scheduling.
- SMB authentication and NFSv4 access controls.
- Linux CIFS integration and systemd automount.
- APT package management and platform updates.
- Virtual machine and host configuration backups.
- SHA-256 verification of transferred backup files.
- System inventory and post-maintenance checks.

A documented Proxmox VE upgrade from version 9.1.9 to 9.2.26 was completed on November 6, 2026.

See [Proxmox Upgrade and Validation](maintenance/proxmox-upgrade.md).

## Future Development

Planned infrastructure improvements include:

- Dedicated active cooling for the storage controller.
- Independent storage backup implementation and recovery testing.
- Potential ZFS mirror expansion.
- Additional infrastructure monitoring and automation.
- Continued RHEL administration exercises.
- Future virtualization and container orchestration experiments.

Planned features are not represented as deployed or validated capabilities.

---

**Project:** Onikogō Linux Infrastructure Homelab

**Documentation:** Updated December 2026