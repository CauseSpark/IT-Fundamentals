# Lab 04: Reading Packets (ARP, DNS, TCP, DHCP)

**Track:** Networking  **Time:** 60 min  **Needs:** rtr01, lnx01, lnx02 or web01 (Lab 03 topology or Lab 02 flat network)

## Objective

Capture real traffic and explain what each packet is doing. Packet reading is the fastest way to stop guessing when something doesn't connect.

## Prerequisites

`tcpdump` installed. For Wireshark, capture to a file with `tcpdump -w` and open it on your workstation.

## Steps

1. **ARP.** On `lnx01`: `# ip neigh flush all`. Capture and generate:
   ```
   # tcpdump -ni eth0 -e arp
   $ ping -c1 10.99.10.1
   ```
   Find the "who-has / is-at" pair. Which MAC answered, and what layer is ARP working at?
2. **ICMP and TTL.** `ping -c1 <host in another VLAN>` while capturing on `rtr01` on both subinterfaces. The same packet appears twice: what changed (MACs, TTL)?
3. **DNS.**
   ```
   # tcpdump -ni eth0 -vv udp port 53
   $ dig example.com
   ```
   Identify: the query type, the transaction ID, the response code (`NOERROR`/`NXDOMAIN`), the TTL. Query a name that does not exist and compare.
4. **TCP handshake.** Start a throwaway server on the other host: `$ python3 -m http.server 8080`. Capture and fetch:
   ```
   # tcpdump -ni eth0 'tcp port 8080' -w /tmp/http.pcap
   $ curl -s http://<host>:8080/ >/dev/null
   ```
   Read it back with `tcpdump -nr /tmp/http.pcap`. Find `[S]`, `[S.]`, `[.]` (SYN, SYN-ACK, ACK), the HTTP `GET`, and the closing `[F.]` packets.
5. **Cleartext vs encrypted.** `tcpdump -nA -r /tmp/http.pcap | head -40` shows the request in plain text. Now repeat against an HTTPS site (`curl https://example.com`) and show what you can and cannot see (the TLS hello includes the server name; the content is unreadable). Use this to explain why Lab 15 matters.
6. **DHCP.** Capture `port 67 or port 68`, renew on the client (`dhclient -r; dhclient -v eth0`), and label D, O, R, A.

## Verify

You can answer for any captured packet: source and destination at layer 2 and layer 3, protocol, and the purpose of the packet in the conversation.

## Useful filters

```
host 10.99.10.50           # one machine
port 53 or port 80         # services
'tcp[tcpflags] & tcp-syn != 0'   # SYNs only
not arp and not port 22    # hide noise (and your own SSH)
```

## Break it

Add a firewall drop rule for TCP 8080 on `rtr01` (Lab 03 nftables) and capture the failed connection. What does a **dropped** packet look like on the wire (repeated SYNs, no reply) versus a **rejected** one (RST or ICMP unreachable)? Why does that difference matter to someone troubleshooting?

## Write-up

Annotate one capture end to end: a sentence for every packet in a curl request, including the DNS lookup before it.
