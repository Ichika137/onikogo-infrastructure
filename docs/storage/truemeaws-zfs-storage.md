# TrueMEAWS - Virtualized ZFS Storage Infrastructure

**Project:** Onikogō Homelab
**Platform:** Proxmox VE + TrueNAS Community Edition
**Technologies:** Linux, PCIe passthrough, ZFS, SMB, NFSv4 ACLs, systemd, CIFS
**Status:** Core deployment and recovery validation completed
**Initial validation:** November 2026

## Overview

Designed and deployed a virtualized network-attached storage (NAS) solution within a Proxmox-based homelab environment.

The objective was to provide centralized storage for development projects and infrastructure experiments while gaining practical experience with Linux storage administration, PCIe passthrough, access controls, filesystem snapshots, and disaster recovery.

The solution uses TrueNAS as a virtual machine with direct access to a dedicated storage controller, allowing ZFS to manage the physical storage device.

## Architecture

```text
Proxmox VE Hypervisor
│
├── TrueNAS Virtual Machine
│   ├── Dedicated virtual boot disk
│   ├── PCIe HBA passthrough
│   │   └── LSI SAS3008 Controller
│   │       └── SATA SSD
│   └── ZFS Storage Pool
│       ├── Encrypted private dataset
│       ├── Development dataset
│       └── General storage dataset
│
└── Additional Linux Lab VMs

Linux Workstation
│
├── SMB 3.1.1 / CIFS
├── systemd automount
└── Terminal-based file management
```

### Design decisions

- **PCIe passthrough:** Selected to provide the TrueNAS VM with direct control of the storage controller instead of relying on virtualized data disks.
- **ZFS:** Chosen for data integrity features, snapshots, dataset-level properties, and recovery capabilities.
- **Dataset-level encryption:** Used to protect private storage independently of general-purpose datasets.
- **SMB:** Selected for straightforward network file access from Linux workstations.
- **systemd automount:** Used to establish persistent network storage configuration with on-demand mounting.

## Storage Deployment

Installed and configured an LSI SAS3008-based HBA for use with the TrueNAS virtual machine.

Verified controller detection, configured PCIe passthrough, and confirmed that the storage device was visible within the guest operating system.

Before creating the storage pool, performed physical disk health checks, including SMART short and extended self-tests.

Created a single-device ZFS pool with automatic TRIM enabled.

Configured three datasets with distinct purposes, including one passphrase-encrypted dataset.

### Access control

Configured dataset permissions using NFSv4 access control lists.

Created dedicated SMB authentication and restricted unnecessary broad user-group permissions.

Validated network access from a separate Linux workstation using authenticated SMB connections.

## Snapshot Automation

Implemented daily ZFS snapshot schedules with dataset-specific retention policies.

| Dataset role | Frequency | Retention |
|---|---|---|
| Private encrypted storage | Daily | 1 month |
| Development storage | Daily | 1 week |
| General storage | Daily | 1 week |

Confirmed that the initial scheduled snapshots were created successfully.

## Recovery Validation

Conducted a controlled single-file recovery exercise to verify that snapshots could restore accidentally deleted data.

### Test procedure

1. Created a disposable test file through an authenticated SMB connection.
2. Captured a manual ZFS snapshot.
3. Deleted the original file from the active dataset.
4. Located the historical file within the snapshot.
5. Restored the file without rolling back the entire dataset.
6. Verified restored contents from the Linux client.
7. Confirmed that the restored file remained writable.
8. Removed test artifacts after validation.

**Outcome:** Successfully recovered an individual deleted file from a ZFS snapshot and verified subsequent read/write access over SMB.

This exercise validated logical file recovery, not recovery from physical storage failure.

## Linux Client Integration

Configured the Linux workstation to access TrueNAS over SMB 3.1.1 using CIFS.

Implemented persistent mounts through `/etc/fstab` and systemd automount units.

Key configuration features included:

- Credentials stored separately from mount definitions
- On-demand network mounting
- Idle connection timeout
- Network-aware mount configuration
- Nonfatal handling of unavailable network storage

Validated access through command-line tools and the Yazi terminal file manager.

### Reboot verification

Restarted the Linux workstation and confirmed that the systemd automount units remained active.

Verified successful access to all three SMB shares after reboot.

**Outcome:** Persistent network storage integration validated across a client restart.

## Challenges and Troubleshooting

### SMB authentication

An initial CIFS authentication failure was traced to an incorrectly entered credential-file field.

Correcting the configuration restored successful authentication.

### Permissions

Adjusted NFSv4 ACL entries to ensure that the intended SMB account retained access while unnecessary broad permissions were restricted.

### File recovery

Validated restoration of an individual file rather than performing a full dataset rollback, minimizing disruption to unaffected data.

## Current Limitations

The storage deployment currently uses a single physical data SSD.

Consequently:

- The ZFS pool has no disk-level redundancy.
- Snapshots do not provide protection against complete disk failure.
- Independent backups remain necessary.
- Dedicated HBA cooling is planned but not yet validated.

The system is currently intended for lab use and data that can be recreated or independently backed up.

## Planned Improvements

- Add dedicated active cooling for the storage controller.
- Establish an independent backup destination and test backup restoration.
- Evaluate a second SSD for a mirrored ZFS configuration.
- Expand operational monitoring and maintenance documentation.
- Introduce stable local DNS for infrastructure services.

## Skills Demonstrated

**Virtualization and hardware integration:** Proxmox VE, PCIe passthrough, HBA management

**Storage administration:** ZFS pools, datasets, encryption, SMART diagnostics, snapshots

**Linux administration:** CIFS, systemd automount, mount persistence, terminal-based workflows

**Access management:** SMB authentication, NFSv4 ACLs, permission troubleshooting

**Validation and recovery:** Functional testing, deleted-file recovery, reboot verification

## Project Outcome

Delivered a working virtualized NAS capable of serving authenticated SMB storage to a Linux workstation.

Verified snapshot automation, individual file restoration, filesystem permissions, and client-side automount persistence.

The deployment serves as a practical infrastructure foundation for continued Linux systems administration, storage engineering, and disaster recovery exercises.