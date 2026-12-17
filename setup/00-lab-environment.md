# Lab 00: Lab Environment

**Time:** 90 min (one time)

## Objective

Build an isolated lab network on Proxmox, with a small router VM that is the only way in or out, plus the base images used by every other lab.

## Design

```
                    your real network (default-deny)
                               |
                  [lab-uplink zone: internet only]
                               |
                          rtr01 (Debian)         <- the only door
                               |  vmbr1 (VLAN-aware, no physical uplink)
        -------------------------------------------------
        |VLAN 10 LAN-A    |VLAN 20 LAN-B    |VLAN 30 Servers
     10.99.10.0/24     10.99.20.0/24     10.99.30.0/24
```

The lab bridge `vmbr1` has **no physical port**. Traffic can only leave through `rtr01`, and `rtr01`'s WAN side lands in a zone on your gateway that allows internet and nothing internal. If you would rather not create that zone, run the labs fully offline and download packages/ISOs ahead of time.

## Hosts used across the labs

| Host | OS | VLAN | Address | Role |
|---|---|---|---|---|
| rtr01 | Debian 13 | trunk | .1 on each VLAN | router, DHCP/DNS (Lab 02-03) |
| dc01 | Windows Server 2025 (eval) | 30 | 10.99.30.10 | domain controller |
| fs01 | Windows Server 2025 (eval) | 30 | 10.99.30.20 | file server (Lab 10) |
| win11-01 | Windows 11 Enterprise (eval) | 10 | DHCP | domain client |
| lnx01 | Debian 13 | 10 | DHCP | Linux practice host |
| web01 | Debian 13 | 30 | 10.99.30.30 | web server (Lab 15) |
| mon01 | Debian 13 | 30 | 10.99.30.40 | monitoring and logs (Lab 16) |

You do not need all of these at once. Each lab lists what it needs.

## Steps

1. **Create the bridge.** In Proxmox: Node > System > Network > Create > Linux Bridge. Name `vmbr1`, leave *Bridge ports* empty, tick *VLAN aware*. Apply configuration.
   Resulting `/etc/network/interfaces` stanza:
   ```
   auto vmbr1
   iface vmbr1 inet manual
       bridge-ports none
       bridge-stp off
       bridge-fd 0
       bridge-vlan-aware yes
       bridge-vids 2-4094
   ```
2. **Get ISOs** (Proxmox > local > ISO Images > Download from URL, or upload):
   - Debian 13 netinst from debian.org
   - Windows Server 2025 and Windows 11 Enterprise evaluation ISOs from the Microsoft Evaluation Center (180-day evaluation, free)
   - VirtIO drivers ISO (`virtio-win.iso`) for Windows guests
3. **Build `rtr01`.** Debian minimal + SSH server, 1 vCPU, 1 GB RAM, two NICs: `net0` on `vmbr0` (or your lab-uplink VLAN) and `net1` on `vmbr1` with no VLAN tag (trunk). Nothing else yet; Labs 02 and 03 configure it.
4. **Build a Debian template** (Lab 14 does this properly). For now, install Debian once, install `sudo curl dnsutils tcpdump ipcalc vim`, then shut down and clone it for each Linux host.
5. **Windows guests:** use VirtIO disk and NIC, load drivers from the VirtIO ISO during setup. Set a local administrator password of `ChangeMe-Lab1!` (lab only).
6. **Snapshot** every VM named `clean-base` once it boots and has the tools installed.

## Verify

- `ip -br a` on `rtr01` shows an address on the uplink NIC and the second NIC up.
- A test VM on `vmbr1` with VLAN tag 10 and a static address in `10.99.10.0/24` can **not** ping your real LAN (nothing routes yet). That is the expected result.

## Safety rules

- Never give a lab VM a NIC on `vmbr0` except `rtr01`'s uplink.
- Turn on the Proxmox per-VM firewall for lab VMs if you want a second layer.
- Eval Windows will nag and eventually shut down after the evaluation period. Rebuild instead of activating.

## Write-up

Diagram your finished lab network (draw.io or Mermaid) and record the VM list, resources used and the exact firewall rule that restricts the uplink zone.
