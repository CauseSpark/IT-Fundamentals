# Lab 02: DHCP and DNS on Linux

**Track:** Networking  **Time:** 60 min  **Needs:** rtr01, lnx01 (both on VLAN 10 for now)

## Objective

Run a DHCP and DNS server with `dnsmasq`, watch a client get a lease, and resolve local and external names. This is the same job AD and a router do later; doing it by hand first makes those obvious.

## Concepts

- DHCP is four steps, **DORA**: Discover, Offer, Request, Acknowledge. Broadcast first, because the client has no address yet.
- A lease hands out an address plus options: gateway (option 3), DNS servers (6), domain (15).
- DNS resolves names to records. A (IPv4), AAAA (IPv6), CNAME (alias), PTR (reverse), MX (mail), SRV (service location, heavily used by AD).

## Steps

1. On `rtr01`, give the VLAN 10 side a static address. Put the uplink on DHCP as usual. (Lab 03 does this with proper VLAN subinterfaces; for now put `lnx01` on the same untagged bridge segment.)
   ```
   # ip addr add 10.99.10.1/24 dev eth1
   # ip link set eth1 up
   ```
2. Install and configure:
   ```
   # apt install dnsmasq
   # cat > /etc/dnsmasq.d/lab.conf <<'EOF'
   interface=eth1
   bind-interfaces
   domain=lab.test
   local=/lab.test/
   expand-hosts
   dhcp-range=10.99.10.100,10.99.10.199,255.255.255.0,12h
   dhcp-option=option:router,10.99.10.1
   dhcp-option=option:dns-server,10.99.10.1
   dhcp-host=lnx01,10.99.10.50
   address=/rtr01.lab.test/10.99.10.1
   server=1.1.1.1
   log-dhcp
   EOF
   # dnsmasq --test
   # systemctl restart dnsmasq && systemctl enable dnsmasq
   ```
3. On `lnx01`, request a lease (`ifdown/ifup` or `dhclient -v eth0`). Read the lease:
   ```
   $ ip -br a
   $ resolvectl status || cat /etc/resolv.conf
   ```
4. Watch DORA live. On `rtr01`: `# tcpdump -ni eth1 port 67 or port 68`, then renew on the client.
5. DNS tests from `lnx01`:
   ```
   $ dig rtr01.lab.test +short
   $ dig example.com +short
   $ dig -x 10.99.10.1 +short
   $ dig example.com | grep "Query time"     # run twice; second is cached
   ```
6. Read the server's view: `# journalctl -u dnsmasq -n 30` and `cat /var/lib/misc/dnsmasq.leases`.

## Verify

- The client has an address in the range (or `.50` if the reservation matched the hostname), gateway `10.99.10.1`, and DNS `10.99.10.1`.
- Local names resolve from `lab.test`; internet names resolve through the forwarder.

## Break it

1. Stop `dnsmasq`. Does an already-configured client lose connectivity right away? Why or why not (lease time)?
2. Change the DNS option to a wrong address and renew. Can you still ping `1.1.1.1`? Can you browse by name? Use this to describe the difference between "network is down" and "DNS is down".
3. Start a second DHCP server on the same VLAN. Who answers? (This is a rogue DHCP server, a classic real-world outage.)

## Write-up

Paste the four DORA packets (summary lines) and explain each in a sentence.
