# Lab 03: VLANs, Routing and a Default-Deny Firewall

**Track:** Networking  **Time:** 90 min  **Needs:** rtr01, lnx01 (VLAN 10), a second Linux VM `lnx02` (VLAN 20), `web01` placeholder (VLAN 30)

## Objective

Segment the lab into VLANs, route between them with `rtr01`, then replace "everything talks to everything" with default-deny plus named allow rules.

## Concepts

- A VLAN is a separate layer-2 broadcast domain. Frames carry an 802.1Q tag (VLAN ID) on trunk links.
- Hosts in different VLANs need a router. A "router on a stick" is one trunk NIC with one subinterface per VLAN.
- A stateful firewall allows replies to permitted connections automatically (`ct state established,related`).

## Steps

1. **Tag the VMs in Proxmox.** `lnx01` NIC: bridge `vmbr1`, VLAN tag 10. `lnx02`: tag 20. `web01`: tag 30. `rtr01`'s lab NIC: `vmbr1`, **no tag** (trunk).
2. **Subinterfaces on rtr01.** Install `vlan` support and edit `/etc/network/interfaces.d/lab`:
   ```
   # apt install vlan nftables
   # modprobe 8021q && echo 8021q > /etc/modules-load.d/8021q.conf

   auto eth1
   iface eth1 inet manual

   auto eth1.10
   iface eth1.10 inet static
       address 10.99.10.1/24
   auto eth1.20
   iface eth1.20 inet static
       address 10.99.20.1/24
   auto eth1.30
   iface eth1.30 inet static
       address 10.99.30.1/24
   ```
   `# ifup eth1 eth1.10 eth1.20 eth1.30`
3. **Enable routing and NAT out the uplink:**
   ```
   # echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/99-forward.conf && sysctl --system
   ```
4. **Extend dnsmasq** (Lab 02) with a second `dhcp-range` for each VLAN, using `interface=eth1.10`, `eth1.20`, `eth1.30` and a matching router option per range (`dhcp-range=set:v20,10.99.20.100,10.99.20.199,12h` with `dhcp-option=tag:v20,option:router,10.99.20.1`).
5. **Test the open network first.** `lnx01` should ping `lnx02` through the router. Record `traceroute 10.99.20.x` from `lnx01`. One hop at `10.99.10.1`.
6. **Now lock it down.** `/etc/nftables.conf` on `rtr01`:
   ```
   flush ruleset
   table inet filter {
     chain input {
       type filter hook input priority 0; policy drop;
       ct state established,related accept
       iif lo accept
       ip protocol icmp accept
       iifname "eth1.*" udp dport { 53, 67 } accept
       iifname "eth1.*" tcp dport 53 accept
       iifname "eth1.30" tcp dport 22 accept   # admin ssh from Servers only
     }
     chain forward {
       type filter hook forward priority 0; policy drop;
       ct state established,related accept
       # LAN-A and LAN-B may use web01 on 80/443 only
       iifname { "eth1.10", "eth1.20" } oifname "eth1.30" ip daddr 10.99.30.30 tcp dport { 80, 443 } accept
       # everyone may reach the internet via the uplink
       iifname "eth1.*" oifname "eth0" accept
     }
   }
   table ip nat {
     chain postrouting {
       type nat hook postrouting priority 100;
       oifname "eth0" masquerade
     }
   }
   ```
   Apply with `# nft -c -f /etc/nftables.conf && systemctl enable --now nftables` (`-c` checks syntax first). Keep a console session open in Proxmox so you can recover if you lock yourself out of SSH.

## Verify

| Test | Expected |
|---|---|
| `lnx01` to `lnx02` ping | blocked |
| `lnx01` to `10.99.30.30:80` | allowed |
| `lnx01` to `10.99.30.30:22` | blocked |
| `lnx01` to internet | allowed |
| `lnx01` DNS to `10.99.10.1` | allowed |
Use `nc -zv host port` and `ping -c1`. Also `nft list ruleset` and add `counter` to a rule to see hits.

## Break it

- Remove `ct state established,related accept` from `forward`. Explain why allowed connections now fail.
- Tag `lnx01` as VLAN 99 in Proxmox. What does DHCP do, and why?

## Write-up

Turn your rules into a table (source zone, destination, port, reason) like a firewall policy doc. Note any rule you were tempted to write as "allow all" and what you wrote instead.
