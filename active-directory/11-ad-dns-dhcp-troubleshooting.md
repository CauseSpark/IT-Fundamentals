# Lab 11: Windows DHCP/DNS and Breaking AD on Purpose

**Track:** Windows / Active Directory  **Time:** 90 min  **Needs:** dc01, win11-01 (Lab 09). Snapshot both first (`pre-lab11`).

## Objective

Move DHCP from `rtr01` to Windows Server for VLAN 10, then break AD in five common ways and diagnose each with built-in tools. Troubleshooting is the real skill; this lab is practice.

## Part A: Windows DHCP

1. Install and authorize (unauthorized DHCP servers in AD do not hand out leases, which protects you from rogue servers):
   ```
   PS> Install-WindowsFeature DHCP -IncludeManagementTools
   PS> Add-DhcpServerInDC -DnsName dc01.corp.lab.test -IPAddress 10.99.30.10
   PS> Set-ItemProperty -Path HKLM:\SOFTWARE\Microsoft\ServerManager\Roles\12 -Name ConfigurationState -Value 2
   ```
2. Create a scope for VLAN 10:
   ```
   PS> Add-DhcpServerv4Scope -Name "LAN-A" -StartRange 10.99.10.100 -EndRange 10.99.10.199 -SubnetMask 255.255.255.0 -LeaseDuration 8:00:00
   PS> Set-DhcpServerv4OptionValue -ScopeId 10.99.10.0 -Router 10.99.10.1 -DnsServer 10.99.30.10 -DnsDomain corp.lab.test
   ```
3. VLAN 10 broadcasts do not cross the router. Fix with a **DHCP relay**: in `dnsmasq` on `rtr01` disable DHCP for `eth1.10` (remove its `dhcp-range`), install `isc-dhcp-relay` (`# apt install isc-dhcp-relay`), and set `SERVERS="10.99.30.10"` and `INTERFACES="eth1.10 eth1.30"`. Allow UDP 67 `rtr01`<->`dc01` in the firewall. Renew the client lease and confirm the lease appears in `Get-DhcpServerv4Lease -ScopeId 10.99.10.0`.

## Part B: Break it, diagnose it, fix it

Do one at a time. Write down your prediction first.

| # | Break | Symptom to look for | Tools |
|---|---|---|---|
| 1 | On the client set DNS to `1.1.1.1` | domain logon fails, `nltest` can't find DC | `ipconfig /all`, `nslookup corp.lab.test` |
| 2 | On `dc01` stop **DNS Server** (`Stop-Service dns`) | clients can't find the DC, GPOs don't apply | `nslookup`, `dcdiag /test:dns`, Event Viewer > DNS Server |
| 3 | Skew client time +10 min | Kerberos errors, "trust relationship" style failures | `w32tm /query /status`, Event ID 4 / KRB_AP_ERR_SKEW |
| 4 | Block TCP 389 and 445 from VLAN 10 to `dc01` in `nftables` | join/logon slow or fails, GPO fails | `Test-NetConnection dc01 -Port 389`, `gpresult` |
| 5 | Disable the computer account in ADUC | "The trust relationship between this workstation and the primary domain failed" for new logons | `Test-ComputerSecureChannel -Verbose`, then `Reset-ComputerMachinePassword` |

For each: (1) observe, (2) name the layer (network, DNS, time, auth, policy), (3) find proof in a log or tool output, (4) fix, (5) confirm.

## Core toolkit

```
PS> dcdiag /v
PS> nltest /dsgetdc:corp.lab.test           # which DC am I talking to?
PS> nltest /sc_verify:corp.lab.test         # is my secure channel good?
PS> Test-ComputerSecureChannel -Repair -Credential CORP\Administrator
PS> repadmin /replsummary                   # (multi-DC)
PS> klist                                   # my Kerberos tickets
PS> klist purge
PS> ipconfig /flushdns ; ipconfig /registerdns
PS> Get-WinEvent -LogName "Directory Service" -MaxEvents 20
PS> Get-WinEvent -LogName System -MaxEvents 30 | ? ProviderName -match "Netlogon|Kerberos|Time"
```

## Verify

Client gets its address from the Windows DHCP scope through the relay, logs on, and `gpresult /r` is clean. Every break above is reverted and documented.

## Write-up

For each break: the symptom a user would report in plain words, the first thing you checked, the evidence, the fix. Include which one took longest and why. This becomes your troubleshooting runbook.
