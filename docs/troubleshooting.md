# Troubleshooting tickets

[Back to the overview](../README.md)

## 1. First Windows install failed

What broke: The first Windows install failed. I did not capture the setup error. The VM then stopped at the VMware boot screen.

![Boot screen with no bootloader and no CD media](../images/boot-failure.png)

What I checked first, and why: The screen said "No compatible bootloader" and CD "No Media", so I checked the CD/DVD settings. The ISO path was set and "Connect at power on" was ticked.

What fixed it: I powered on again, booted the ISO, deleted the three leftover partitions and installed to the empty virtual disk.

How I knew it worked: Setup reached the desktop, and Windows later updated cleanly.

What I would tell a user: "First we check that your files are backed up, because a reinstall can erase them. Then we try a fresh installation and reboot the device."

Root cause: Not confirmed.

## 2. Splunk install looked stuck

What broke: The install sat on "Setting up splunk" for several minutes with no output.

What I checked first, and why: I did not stop it, because that can leave a half installed package. From the VM console I listed processes by CPU use to see if it was still working.

![dpkg and chown still running](../images/splunk-04-install-busy.png)

What fixed it: Nothing was broken. The installer was changing file ownership to the splunk user, one file at a time.

How I knew it worked: The installer printed "complete".

What I would tell a user: "It is still working. Please leave the window open. Stopping it now could break the install."

## 3. Wrong form for the receiving port

What broke: Splunk rejected port 9997 with an incorrect format error.

What I checked first, and why: The page path said "Forward data". That form sends data out. I needed the server to receive it.

![Forward data form with a format error](../images/splunk-06-wrong-form.png)

What fixed it: I cancelled and used Receive data, then Configure receiving.

How I knew it worked: Port 9997 showed as Enabled.

What I would tell a user: "Nothing was saved, so there is nothing to undo. We will use the other form."

## 4. Splunk health light turned red

What broke: The health icon turned red after the first start.

What I checked first, and why: I opened the health report before changing anything, to see which part was unhealthy. Only IOWait was red: the processor was waiting on the disk.

![Health report showing IOWait](../images/splunk-09-iowait.png)

Status: Open. My guess is a slow VM disk right after the first start. Not confirmed.

## 5. First SSH login closed

What broke: The connection closed right after I accepted the host key.

What I did: I ran `ssh` again and logged in.

Root cause: Not confirmed. The login time limit likely ran out while I compared the fingerprint.
