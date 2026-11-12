# Proxmox VE 9.1 → 9.2 Upgrade

## Maintenance Summary

On November 6, 2026, the Onikogō virtualization host was upgraded from **Proxmox VE 9.1.9 to 9.2.26**.

The maintenance process included virtual machine backups, host configuration preservation, backup integrity verification, package dependency checks, upgrade execution, and post-upgrade validation.

| Item | Details |
|---|---|
| Platform | Proxmox Virtual Environment |
| Previous version | 9.1.9 |
| Updated version | 9.2.26 |
| Maintenance date | November 6, 2026 |
| Package manager | APT / dpkg |
| Post-upgrade kernel | 7.0.14-28-pve |

## 1. Pre-Upgrade Preparation

### Virtual Machine Backups

Backups were created for both registered virtual machines before performing the upgrade.

The compressed backup archives were transferred to a separate storage destination.

SHA-256 checksums were compared between source and destination files to verify that the transferred archives matched.

### Host Configuration Backup

A compressed archive was created containing important host configuration files, including:

- Proxmox configuration (`/etc/pve`)
- Network interface configuration
- APT repository configuration
- Hostname and local host resolution files

The archive was transferred to separate storage and verified using SHA-256.

This configuration archive was intended for recovery assistance and was not a complete bare-metal system image.

### Package Validation

APT repository information was refreshed and a simulated distribution upgrade was performed:

```bash
apt update
apt-get -s dist-upgrade
```

The simulation reported:

```text
243 upgraded, 5 newly installed, 0 to remove
```

No package removals were projected during this simulation.

## 2. Upgrade Execution

The platform upgrade was performed using:

```bash
apt-get dist-upgrade
```

APT history recorded the transaction:

```text
Start-Date: 2026-11-06 23:15:37
Commandline: apt-get dist-upgrade
End-Date: 2026-11-06 23:17:58
```

The dpkg transaction log confirmed the manager package transition:

```text
2026-11-06 23:16:00 upgrade pve-manager:all 9.1.9 9.2.26
```

The recorded APT transaction lasted approximately two minutes and twenty-one seconds. This duration does not include preparation, reboot, or validation activities.

## 3. Post-Upgrade Validation

Following the upgrade and host reboot, the Proxmox environment was inspected.

The following commands were used to verify the manager version and inventory registered virtual machines and containers:

```bash
pveversion
qm list
pct list
```

The subsequent system review reported:

```text
pve-manager/9.2.26/41a0e2e09b9e6f9d
(running kernel: 7.0.14-28-pve)
```

Both configured virtual machines remained registered in Proxmox.

No LXC containers were listed during the inventory review.

These checks confirm the installed manager version and management-command accessibility. They do not independently verify successful guest operating system boots or application-level functionality.

## 4. Outcome

The Proxmox manager package was successfully upgraded from **9.1.9 to 9.2.26**, as confirmed by dpkg history and subsequent version checks.

The host remained accessible for administration, and its registered VM inventory was available following the maintenance operation.

The documented procedure demonstrates a controlled approach to virtualization-platform maintenance:

1. Preserve existing virtual machines and critical configuration.
2. Verify the integrity of transferred backups.
3. Inspect package changes before upgrading.
4. Perform the platform upgrade.
5. Validate the updated environment.

## 5. Lessons Learned

This maintenance exercise reinforced the value of preparing and verifying backups before making host-level changes.

It also demonstrated how APT and dpkg logs can provide an auditable record of package operations and version transitions.

Separating host-level validation from guest-level testing provides a more accurate understanding of what has been verified following a platform upgrade.

---

**Environment:** Onikogō Infrastructure Homelab
**Maintenance performed:** November 6, 2026
**Documentation updated:** November 2026