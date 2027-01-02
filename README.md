# Windows detection lab: Sysmon and Splunk

Home lab. Not production. Work in progress.

I am building a small SOC lab to write and tune a detection for encoded PowerShell. A Windows 11 VM records process activity with Sysmon. A separate Ubuntu VM runs Splunk Enterprise.

## Status
- [x] Windows 11 endpoint with shared folders, drag and drop and clipboard off (network still NAT)
- [x] Sysmon running and verified
- [x] Splunk server installed and listening for logs
- [ ] Universal Forwarder on the endpoint
- [ ] Detection for encoded PowerShell
- [ ] Tuning and MITRE ATT&CK mapping

No logs reach Splunk yet, so there is no detection yet.

## Lab design
```mermaid
flowchart LR
  subgraph Host["Host laptop: VMware Workstation Pro"]
    W["Windows 11 VM<br/>Sysmon running"]
    S["Ubuntu Server VM<br/>Splunk Enterprise<br/>index: sysmon"]
  end
  W -. "logs on TCP 9997 (next step)" .-> S
```

| Port | Used for |
|---|---|
| 22 | SSH to the server |
| 8000 | Splunk web page |
| 9997 | Splunk receiving logs |

## Write-ups
1. [Windows endpoint](docs/01-windows-endpoint.md): build, integrity check, isolation, snapshots
2. [Sysmon](docs/02-sysmon.md): install, config, first process event
3. [Splunk server](docs/03-splunk-server.md): Ubuntu, SSH, package check, install, receiving
4. [Troubleshooting tickets](docs/troubleshooting.md): what broke and how I fixed it

Slides: [lab-case-study.pdf](lab-case-study.pdf)

## First result
I started Notepad from PowerShell. Sysmon Event ID 1 recorded the program, the full command line, the integrity level and the parent process. This was a harmless test.

![Sysmon Event ID 1 with PowerShell as the parent of Notepad](images/event-id-1.png)

## Skills practiced so far
- Building and isolating VMs, taking snapshots
- Checking downloads against vendor hashes (SHA256, SHA512)
- Windows logging with Sysmon
- Linux server setup, SSH host key check, running a service without root
- Splunk install, receiving port and index setup

## Limits
- No logs in Splunk yet
- No detection written or tuned
- One endpoint and one harmless test
- The network is NAT today. It moves to host-only before any test.
