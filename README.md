# Windows detection lab: Sysmon and Splunk

Home lab. Not production. Work in progress.

I am building a small lab to write and tune a detection for encoded PowerShell. The Windows 11 endpoint is built and Sysmon records process creation on it. Splunk is not built yet, so there is no detection yet.

Slides: [lab-case-study.pdf](lab-case-study.pdf)

## Result so far
I started Notepad from PowerShell. Sysmon Event ID 1 recorded the program, the full command line, the integrity level and the parent process. This was a harmless test.

![Sysmon Event ID 1 with PowerShell as the parent of Notepad](images/event-id-1.png)

## Lab design
```mermaid
flowchart LR
  subgraph Host["Host laptop: VMware Workstation Pro"]
    W["Windows 11 VM<br/>Sysmon running"]
    S["Ubuntu Server VM<br/>Splunk (not built yet)"]
  end
  W -. "process logs (planned)" .-> S
```

## Setup
- VMware Workstation Pro 26H1u1
- Windows 11 Enterprise evaluation, version 26H2, build 26300.10253
- 4 cores, 8 GB RAM, 80 GB disk, UEFI, virtual TPM
- Local lab account
- Shared folders, drag and drop, and copy and paste are off
- Network is NAT today. It moves to host-only before any test.

## What I did
1. Compared the VMware installer's SHA256 with the vendor value.
2. Built the VM, patched it and took a clean snapshot.
3. Turned off guest isolation features and took a second snapshot.
4. Enabled the built-in Sysmon feature: `Enable-WindowsOptionalFeature -Online -FeatureName Sysmon`
5. Installed it with the SwiftOnSecurity config: `sysmon -i C:\Sysmon\sysmonconfig.xml`
6. Ran `notepad` from PowerShell, found the event, and took a third snapshot.

The config is [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config). I have not tuned it.

## Evidence
Installer hash, vendor value and my download:

![Vendor SHA256 value](images/vendor-hash.png)

![SHA256 of the downloaded installer](images/my-hash.png)

Guest isolation:

![Drag and drop, copy and paste, and shared folders off](images/guest-isolation.png)

Sysmon before and after:

![Built-in Sysmon feature disabled](images/sysmon-disabled.png)

![Sysmon installed and running](images/sysmon-running.png)

Snapshots:

![Three snapshots](images/snapshots.png)

## Troubleshooting ticket: first install failed
**What broke:** The first Windows install failed. I did not capture the setup error. The VM then stopped at the VMware boot screen.

![Boot screen with no bootloader and no CD media](images/boot-failure.png)

**What I checked first, and why:** The screen said "No compatible bootloader" and CD "No Media", so I checked the CD/DVD settings. The ISO path was set and "Connect at power on" was ticked.

**What fixed it:** I powered on again, booted the ISO, deleted the three leftover partitions and installed to the empty virtual disk.

**How I knew it worked:** Setup reached the desktop, and Windows later updated cleanly.

**What I would tell a user:** "First we check that your files are backed up, because a reinstall can erase them. Then we try a fresh installation and reboot the device."

**Root cause:** Not confirmed.

## Limits
- No logs in Splunk yet
- No detection written or tuned
- One endpoint and one harmless test

## What I learned
- Enabling the Sysmon feature does not start logging. Installing with `sysmon -i` does.
- The parent process is the program that started the child.
- Capture the exact error before trying a fix.

## Next
Build the Splunk server, send the Sysmon logs to it, then detect a harmless encoded PowerShell command.
