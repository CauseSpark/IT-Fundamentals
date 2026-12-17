# Lab 01: Subnetting and Addressing

**Track:** Networking  **Time:** 60 min  **Needs:** lnx01 (or any Linux shell)

## Objective

Calculate network, broadcast, host range and mask for any IPv4 block by hand, then confirm with tools and with a real interface.

## Concepts

- An IPv4 address is 32 bits. The prefix length (`/24`) says how many leading bits are the network part.
- Hosts per subnet = 2^(32 - prefix) - 2 (network and broadcast addresses are unusable on normal subnets).
- Block size in the interesting octet = 256 - mask value in that octet. For `/26` the mask is 255.255.255.192, block size 64: networks start at .0, .64, .128, .192.
- Private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

## Steps

1. Work these by hand first, on paper. Write network, first host, last host, broadcast, mask.
   1. `192.168.1.77/24`
   2. `10.99.10.130/25`
   3. `172.16.45.9/20`
   4. `192.168.5.200/27`
   5. `10.0.0.5/30`
2. Check with a tool:
   ```
   $ ipcalc 10.99.10.130/25
   ```
   If `ipcalc` prints oddly on your version, `python3 -c "import ipaddress as i; n=i.ip_network('10.99.10.130/25', strict=False); print(n, n.netmask, n.broadcast_address, n.num_addresses-2)"` always works.
3. **Design task.** Split `10.99.0.0/22` into four equal subnets for LAN-A, LAN-B, Servers and Management. Write the four blocks. Then redo it with unequal needs: Servers 100 hosts, LAN-A 50, LAN-B 25, Management 10 (use the smallest block that fits each, largest first, no overlap).
4. **Apply it.** Give `lnx01` a temporary address and look at what the kernel does:
   ```
   # ip addr add 10.99.10.50/26 dev eth0
   $ ip -br a
   $ ip route
   ```
   Notice the connected route is the **network** (`10.99.10.0/26`), derived from your mask.
5. **Same subnet or not?** Decide whether each pair can talk without a router: `10.99.10.60/26` and `10.99.10.70/26`; `10.99.10.60/26` and `10.99.10.5/26`. Test by adding both addresses on two hosts and pinging. Remove with `ip addr del`.

## Verify

You can state, without a tool, the usable range of any /24 to /30 in under 30 seconds, and your design in step 3 has no overlaps (`ipcalc` or Python's `ipaddress.overlaps` confirms).

## Answer key (steps 1)

| # | Network | Range | Broadcast | Mask |
|---|---|---|---|---|
| 1 | 192.168.1.0/24 | .1 - .254 | 192.168.1.255 | 255.255.255.0 |
| 2 | 10.99.10.128/25 | .129 - .254 | 10.99.10.255 | 255.255.255.128 |
| 3 | 172.16.32.0/20 | 172.16.32.1 - 172.16.47.254 | 172.16.47.255 | 255.255.240.0 |
| 4 | 192.168.5.192/27 | .193 - .222 | 192.168.5.223 | 255.255.255.224 |
| 5 | 10.0.0.4/30 | .5 - .6 | 10.0.0.7 | 255.255.255.252 |

## Break it

Give two hosts addresses that look the same-subnet by eye but are not (`10.99.10.60/27` and `10.99.10.70/27`). Predict the result before pinging, then explain what the routing table shows.

## Write-up

Include your step 3 design as a table, plus one mistake you made in step 1 and why.
