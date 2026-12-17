# IT Fundamentals Labs

Hands-on labs for the basics: networking, Linux administration, Windows Server and Active Directory, and virtualization with common services. Each lab is a guided markdown walkthrough you can finish in one sitting, and each ends with a short write-up so the work becomes portfolio material.

Everything runs in an isolated lab network. No lab touches your real network.

## Layout

```
setup/             lab environment (start here)
networking/        labs 01-04
linux/             labs 05-06
active-directory/  labs 07-13
services/          labs 14-16
templates/         lab template for writing your own
```

## How to use these

1. Build the lab environment once: [00 Lab environment](setup/00-lab-environment.md).
2. Do the labs in order within a track. Tracks are independent, except that the Active Directory track needs Lab 02 (DHCP/DNS) done or the shortcut in Lab 07.
3. Snapshot before each lab (`pre-labNN`). Breaking things is the point; rolling back is free.
4. Finish every lab with the **Write-up** section. Use [the template](templates/lab-template.md) for your own labs.

## Labs

### Networking
| Lab | Topic | Time |
|---|---|---|
| [01](networking/01-subnetting-and-addressing.md) | Subnetting and addressing | 60 min |
| [02](networking/02-dhcp-and-dns.md) | DHCP and DNS on Linux | 60 min |
| [03](networking/03-vlans-and-routing.md) | VLANs, routing and a default-deny firewall | 90 min |
| [04](networking/04-packet-capture.md) | Reading packets: ARP, DNS, TCP, DHCP | 60 min |

### Linux administration
| Lab | Topic | Time |
|---|---|---|
| [05](linux/05-linux-users-permissions-ssh.md) | Users, permissions and SSH keys | 60 min |
| [06](linux/06-linux-services-logs-cron.md) | systemd, logs, timers and a host firewall | 60 min |

### Windows Server and Active Directory
| Lab | Topic | Time |
|---|---|---|
| [07](active-directory/07-ad-first-domain-controller.md) | Build your first domain controller | 60 min |
| [08](active-directory/08-ad-ous-users-groups.md) | OUs, users, groups and delegation | 60 min |
| [09](active-directory/09-ad-join-and-gpo.md) | Join a client and apply Group Policy | 75 min |
| [10](active-directory/10-ad-file-shares-permissions.md) | File shares and NTFS permissions (AGDLP) | 60 min |
| [11](active-directory/11-ad-dns-dhcp-troubleshooting.md) | Windows DHCP/DNS and breaking AD on purpose | 90 min |
| [12](active-directory/12-ad-backup-recycle-bin.md) | Recycle Bin, system state backup, restore | 60 min |
| [13](active-directory/13-linux-joins-domain.md) | Join a Linux host to the domain | 45 min |

### Virtualization and services
| Lab | Topic | Time |
|---|---|---|
| [14](services/14-vm-templates-snapshots-backups.md) | Templates, snapshots and tested backups | 60 min |
| [15](services/15-web-server-dns-tls.md) | Web server, internal DNS name and TLS | 75 min |
| [16](services/16-monitoring-and-logging.md) | Uptime monitoring and central logging | 60 min |

## Conventions

- Lab domain: `corp.lab.test` (NetBIOS `CORP`). `.test` is reserved and never resolves on the internet.
- Lab addressing: `10.99.<vlan>.0/24`, VLANs 10 (LAN-A), 20 (LAN-B), 30 (Servers). Same pattern as a documented homelab, different range so they never collide.
- Placeholder passwords in the labs (`ChangeMe-Lab1!`) are for the isolated lab only. Never reuse them anywhere real.
- Commands prefixed `PS>` are PowerShell (elevated), `$` is a Linux shell as a normal user, `#` is a root shell.
- Each lab has: Objective, Prerequisites, Steps, Verify, Break it, Write-up. "Break it" is optional but is where most of the learning is.

## Suggested path

Total of roughly 15 hours. A good order if you want one story: 00, 01, 02, 03, 07, 08, 09, 10, 05, 13, 11, 12, 14, 15, 16, 04, 06.
