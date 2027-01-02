# Sysmon

[Back to the overview](../README.md)

## Before
The built-in Sysmon feature was disabled.

![Sysmon feature disabled](../images/sysmon-disabled.png)

## Install
1. Enable the feature: `Enable-WindowsOptionalFeature -Online -FeatureName Sysmon`
2. Install it with a config: `sysmon -i C:\Sysmon\sysmonconfig.xml`

The config is [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config). I have not tuned it.

![Sysmon installed and running](../images/sysmon-running.png)

## Test
I ran `notepad` from PowerShell and found Event ID 1.

![Process creation event](../images/event-id-1.png)

## What I learned
- Enabling the feature does not start logging. Installing with `sysmon -i` does.
- The parent process is the program that started the child.
