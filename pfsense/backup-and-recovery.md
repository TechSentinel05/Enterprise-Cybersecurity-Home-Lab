# pfSense Backup and Recovery

## Objective

Establish a secure backup and recovery baseline for the pfSense firewall before endpoint deployment, firewall policy implementation, and security testing.

## Implementation

### Encrypted Configuration Backup

An encrypted configuration backup was generated through the pfSense web management interface.

Backup settings:

- Backup Area: All
- Skip RRD Data: Enabled
- Backup SSH Keys: Enabled
- Encryption: Enabled

![Encrypted Configuration Backup](../screenshots/pfsense-backup-configuration.png)

### File Permission Hardening

File permissions were restricted to allow only the owner to read and modify the backup.

```bash
chmod 600 ~/Downloads/*.xml
ls -lh ~/Downloads/*.xml
```

### SHA-256 Integrity Verification

A SHA-256 checksum was generated to establish a reference value for file integrity verification.

```bash
sha256sum ~/Downloads/*.xml
```

![Backup Integrity Verification](../screenshots/pfsense-backup-integrity-verification.png)

### Secure Backup Transfer

A temporary VirtualBox shared folder named `BackupTransfer` was configured to transfer the encrypted backup from Kali Linux to the Windows host without modifying the isolated network topology.

```bash
sudo cp ~/Downloads/config-FW01*.xml /media/sf_BackupTransfer/
sudo ls -lh /media/sf_BackupTransfer/
```

![Backup File Transfer](../screenshots/pfsense-backup-file-transfer.png)

### Windows Integrity Verification

PowerShell was utilized to independently calculate the SHA-256 checksum of the transferred backup.

```powershell
Get-FileHash -Path "$HOME\Enterprise-Lab-Backups\pfSense\*.xml" -Algorithm SHA256
```

The Linux and Windows SHA-256 checksums matched, confirming that the backup remained unchanged during transfer.

![Windows Checksum Verification](../screenshots/pfsense-backup-windows-checksum.png)

### Temporary Shared Folder Removal

The temporary shared folder was unmounted and removed from the VirtualBox configuration to eliminate unnecessary host filesystem access.

```bash
sudo umount /media/sf_BackupTransfer
findmnt -t vboxsf
```

The verification command returned no output, confirming that no VirtualBox shared folders remained mounted.

![Shared Folder Removal](../screenshots/kali-shared-folder-removal.png)

### Sensitive Data Removal

The original backup was removed from Kali Linux after successful transfer and integrity verification.

```bash
rm -i ~/Downloads/config-FW01.enterprise.home.arpa-20261202135030.xml
find ~/Downloads -name 'config-FW01*.xml'
```

No matching files were returned.

This procedure reduced unnecessary exposure of sensitive firewall configuration data before Kali's planned migration to the external network.

Standard file deletion was performed. Forensic erasure was not verified.

![Backup Removal Validation](../screenshots/kali-backup-removal-validation.png)

### Initial Recovery Snapshot

The pfSense virtual machine was gracefully shut down before creating a VirtualBox recovery snapshot.

**Snapshot Name:** FW01 - Initial Configuration Baseline

**Date:** December 2, 2026

The snapshot preserves the following configurations:

- WAN, LAN, and DMZ interfaces
- Firewall administrative configuration
- Internal DNS resolver configuration
- Previously validated network configuration

![Initial Baseline Snapshot](../screenshots/pfsense-initial-baseline-snapshot.png)

## Validation Results

| Validation Test | Result |
|---|---|
| Encrypted backup creation | PASS |
| Restricted file permissions | PASS |
| SHA-256 checksum generation | PASS |
| Backup transfer | PASS |
| Cross-platform checksum comparison | PASS |
| Shared folder removal | PASS |
| Local backup removal | PASS |
| Baseline snapshot creation | PASS |
| Configuration restoration testing | PENDING |
| Snapshot restoration testing | PENDING |

## Security Considerations

- Configuration backups are stored outside the GitHub repository.
- Encryption protects sensitive configuration data.
- SHA-256 checksums provide integrity verification.
- Temporary host filesystem access was removed following transfer.
- Sensitive information is excluded from repository screenshots.
- Virtual machine snapshots supplement independent configuration backups.

## Recovery Strategy

The encrypted configuration backup provides a mechanism for recovering firewall configuration settings.

The VirtualBox snapshot provides an additional mechanism for reverting the firewall to its initial configured state.

Both recovery mechanisms require controlled restoration testing before their effectiveness can be confirmed.

## Pending Actions

- Replace the encrypted backup using a new encryption password.
- Perform configuration restoration testing.
- Perform snapshot restoration testing.
- Deploy Ubuntu Server on the internal network.
- Establish an alternative firewall administration method.
- Migrate Kali Linux to the simulated external network.

## Conclusion

An initial backup and recovery baseline was successfully established for the pfSense firewall.

Backup creation, cryptographic integrity verification, temporary access removal, sensitive data cleanup, and snapshot creation were completed.

The environment is prepared for subsequent endpoint deployment and firewall policy implementation. Restoration testing remains pending.
