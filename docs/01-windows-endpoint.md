# Windows endpoint

[Back to the overview](../README.md)

## Setup
- VMware Workstation Pro 26H1u1
- Windows 11 Enterprise evaluation, version 26H2, build 26300.10253
- 4 cores, 8 GB RAM, 80 GB disk, UEFI, virtual TPM
- Local lab account

## Installer integrity
I compared the SHA256 of the VMware installer with the value on the vendor page. They match.

![Vendor SHA256 value](../images/vendor-hash.png)

![SHA256 of the downloaded installer](../images/my-hash.png)

## Isolation
Shared folders, drag and drop, and copy and paste are off.

![Guest isolation settings](../images/guest-isolation.png)

## Snapshots
Three snapshots give me known good states to return to. A snapshot is not a backup.

![Three snapshots](../images/snapshots.png)
