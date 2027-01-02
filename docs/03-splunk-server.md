# Splunk server

[Back to the overview](../README.md)

The Splunk server is a separate VM. Logs sent there would survive a compromise of the Windows endpoint.

## Server
- Ubuntu Server 24.04.5 LTS, 2 cores, 6 GB RAM, 60 GB disk, NAT
- OpenSSH on, no extra snaps

I checked the SHA256 of the Ubuntu ISO against Ubuntu's published value before installing.

![SHA256 of the Ubuntu ISO](../images/splunk-00-iso-hash.png)

The default disk layout used only half of the volume group. I grew the root volume to the full size.

![Root volume using the full disk](../images/splunk-01-disk.png)

## SSH host key check
Before typing yes, I compared the fingerprint on my laptop with the one on the server console. This confirms I am connecting to my own server.

![Matching SSH fingerprints](../images/splunk-02-ssh-fingerprint.png)

## Package integrity
I downloaded Splunk Enterprise 10.9.0.3 from download.splunk.com and checked its SHA512 against the checksum file from Splunk.

![SHA512 check OK](../images/splunk-03-sha512.png)

## Install and start
1. `sudo dpkg -i splunk-10.9.0.3-ea9017c935fa-linux-amd64.deb`
2. `sudo -u splunk /opt/splunk/bin/splunk start --accept-license`

Splunk runs as the limited `splunk` user, not as root (least privilege).

![Splunk web interface started](../images/splunk-05-started.png)

## Receiving and index
I turned on receiving on TCP 9997.

![Receiving enabled on 9997](../images/splunk-07-receiving.png)

I made an index named `sysmon` and capped it at 10 GB. The default of 500 GB is bigger than the whole disk.

![New index settings](../images/splunk-08-index.png)

## Start at boot and snapshot
I stopped Splunk and ran `sudo /opt/splunk/bin/splunk enable boot-start -user splunk`. Then I shut the server down and took a snapshot.

![Boot start enabled](../images/splunk-10-boot-start.png)

![Snapshot after install](../images/splunk-11-snapshot.png)
