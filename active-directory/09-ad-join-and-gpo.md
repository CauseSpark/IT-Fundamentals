# Lab 09: Join a Client and Apply Group Policy

**Track:** Windows / Active Directory  **Time:** 75 min  **Needs:** dc01 (Labs 07-08), win11-01 on VLAN 10, `rtr01` routing between VLAN 10 and 30

## Objective

Point a Windows 11 client at AD DNS, join it to the domain, then use Group Policy to configure a setting, find out which policies applied, and troubleshoot one that did not.

## Prerequisites: let the client reach the DC

If you did Lab 03's default-deny firewall, VLAN 10 cannot reach `dc01` yet. Add this to the `forward` chain on `rtr01`, reload, and keep it as documentation of what AD needs:
```
iifname "eth1.10" oifname "eth1.30" ip daddr 10.99.30.10 tcp dport { 53, 88, 135, 389, 445, 464, 636, 3268, 3269, 49152-65535 } accept
iifname "eth1.10" oifname "eth1.30" ip daddr 10.99.30.10 udp dport { 53, 88, 123, 389, 464 } accept
```
Ports: DNS 53, Kerberos 88, RPC endpoint mapper 135 plus dynamic RPC 49152-65535, LDAP 389/636, SMB 445, Kerberos password change 464, global catalog 3268/3269, time 123.
Also make `rtr01`'s DHCP hand out `10.99.30.10` as the DNS server for VLAN 10. **Clients must use the DC for DNS, not the router and not 1.1.1.1.**

## Steps

1. On `win11-01` confirm it sees the DC:
   ```
   PS> ipconfig /all            # DNS server should be 10.99.30.10
   PS> nslookup corp.lab.test
   PS> Test-NetConnection dc01.corp.lab.test -Port 389
   ```
2. **Join.**
   ```
   PS> Add-Computer -DomainName corp.lab.test -Credential CORP\Administrator -Restart
   ```
   (GUI: Settings > Accounts > Access work or school > Join this device to a local Active Directory domain.)
3. On `dc01` move the computer account into the right OU (new computers land in the default `Computers` container):
   ```
   PS> Move-ADObject -Identity (Get-ADComputer win11-01).DistinguishedName -TargetPath "OU=Computers,OU=Corp,DC=corp,DC=lab,DC=test"
   ```
4. **Create a GPO.** In `gpmc.msc`: right-click `Corp` OU > "Create a GPO in this domain, and Link it here" > name `CORP-Workstation-Baseline`. Edit it:
   - Computer Config > Policies > Windows Settings > Security Settings > Local Policies > Security Options: *Interactive logon: Machine inactivity limit* = 900 seconds.
   - User Config > Policies > Administrative Templates > Control Panel: *Prohibit access to Control Panel and PC settings* = Enabled.
   - User Config > Preferences > Windows Settings > Drive Maps: map `H:` to `\\fs01\home\%username%` (used in Lab 10; ignore errors until then).
5. **Scope with security filtering.** Remove "Authenticated Users" from the Apply Group Policy delegation of the Control Panel GPO and add `GG-Finance`, plus keep Read for Authenticated Users on newer systems (GPOs need Read for computers to evaluate them). Only Finance should now lose Control Panel.
6. **Apply and prove it.** On the client, sign in as `CORP\bbrown`:
   ```
   PS> gpupdate /force
   PS> gpresult /r                 # which GPOs applied or were filtered
   PS> gpresult /h C:\gp.html      # full report
   ```
   Sign in as `CORP\ddavis` (IT) and compare. Finance sees Control Panel blocked; IT does not.

## Verify

- `whoami /fqdn` shows the user in `OU=Users,OU=Corp,...`.
- `gpresult /r` lists `CORP-Workstation-Baseline` under *Applied GPOs* for Finance and under *Denied* with reason *Security Filtering* for IT.
- `Get-ADComputer win11-01` shows it in `OU=Computers`.

## Concepts

Group Policy processes in order **L**ocal, **S**ite, **D**omain, **O**U (LSDOU). Later wins, unless a higher GPO is *Enforced*. Policies refresh about every 90 minutes (plus 0-30 min random offset), at boot, and at logon.

## Break it

- Unlink the GPO from the OU, `gpupdate`, and watch the settings stay or revert (some are tattooed; Administrative Templates revert, direct registry writes might not).
- Set the client DNS to `1.1.1.1` and attempt to log on as a domain user. It works only if cached credentials exist. Try a first-time login from another account to see the failure.
- Change the client time by 10 minutes. Kerberos errors appear.

## Write-up

For the GPO: what it does, where it links, who it applies to, and the `gpresult` evidence.
