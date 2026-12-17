# Lab 07: Build Your First Domain Controller

**Track:** Windows / Active Directory  **Time:** 60 min  **Needs:** dc01 (Windows Server 2025 eval, 2 vCPU, 4 GB RAM, 60 GB disk, VLAN 30)

## Objective

Install Active Directory Domain Services, promote `dc01` to the first domain controller of `corp.lab.test`, and verify that DNS and AD are healthy.

## Concepts

- **Active Directory** is a directory database (users, computers, groups, policies) plus the services around it: LDAP (directory queries), Kerberos (authentication), DNS (how clients find a DC).
- A **domain** is the administrative boundary. A **forest** is one or more domains. You are building a one-domain forest.
- Clients find a domain controller by asking DNS for SRV records like `_ldap._tcp.dc._msdcs.corp.lab.test`. **If DNS is wrong, AD is broken.** This is the single most common AD problem.
- A DC should have a static IP and point to **itself** (and a second DC, later) for DNS.

## Steps

1. **Name and address.** In an elevated PowerShell:
   ```
   PS> Rename-Computer -NewName dc01 -Restart
   ```
   After reboot, set a static IP (use `Get-NetAdapter` for the interface name):
   ```
   PS> New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.99.30.10 -PrefixLength 24 -DefaultGateway 10.99.30.1
   PS> Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
   ```
2. **Install the role.**
   ```
   PS> Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   ```
3. **Promote to a new forest.** You will be prompted for the DSRM (Directory Services Restore Mode) password; record it in your password manager.
   ```
   PS> Install-ADDSForest -DomainName "corp.lab.test" -DomainNetbiosName "CORP" -InstallDns -DomainMode WinThreshold -ForestMode WinThreshold
   ```
   The server reboots. Log in as `CORP\Administrator`. (`WinThreshold` is the highest functional level, and the right choice for a new lab.)
4. **Add a DNS forwarder** so the DC can still resolve the internet (point it at `rtr01`):
   ```
   PS> Add-DnsServerForwarder -IPAddress 10.99.30.1
   ```
5. **Time.** Kerberos fails if clocks differ by more than 5 minutes. In a VM, make sure the hypervisor time sync is on and check `w32tm /query /status`. The PDC emulator is the domain's time source.

## Verify

```
PS> Get-ADDomain | Select Name, DNSRoot, DomainMode, PDCEmulator
PS> Get-ADForest | Select Name, ForestMode, SchemaMaster
PS> dcdiag /q                                   # no output means no failures
PS> nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.lab.test
PS> Get-Service adws, kdc, netlogon, dns | Select Name, Status
PS> net share                                   # SYSVOL and NETLOGON exist
```
In DNS Manager, open Forward Lookup Zones > `corp.lab.test` and find the `_msdcs`, `_sites`, `_tcp` and `_udp` folders. These SRV records are how every client finds this DC.

## Break it

1. Change the DC's DNS server to `1.1.1.1`, run `ipconfig /registerdns`, then `dcdiag /test:dns`. What fails? Restore it.
2. Stop the `netlogon` service and try `net use \\dc01\sysvol`. Start it again.

## Write-up

Record: domain name, NetBIOS name, functional level, DC address, where the DSRM password is stored (not the password itself), and the output of `dcdiag /q` (should be empty).

## Notes

AD is not "installed" on a client or a normal server; it is a role on domain controllers. In production you run at least two DCs. You will add a second one later if you want the extra practice.
