---
theme: default
version: 1.0
tags: [networking, subnetting, ipv4, ipv6, reference]
---

# Subnet Masks & CIDR

Practical subnetting lookup: Classless Inter-Domain Routing (CIDR) notation, dotted-decimal masks, host counts, and how to derive network/broadcast/usable range from an IP + mask.

## CIDR notation basics

`/24` means the first 24 bits of the address are the network portion — everything after the slash is a bit count, not a byte count. `192.168.1.0/24` is the network `192.168.1.0` with mask `255.255.255.0`. The mask's 1-bits mark network bits; its 0-bits mark host bits. More network bits (a higher CIDR number) = fewer hosts per subnet, and vice versa.

## Subnet mask table (/8 through /32)

| CIDR | Dotted-decimal mask | Host bits | Total addresses | Usable hosts | Typical use                                           |
| :--- | :------------------ | :-------- | :-------------- | :----------- | :---------------------------------------------------- |
| /8   | 255.0.0.0           | 24        | 16,777,216      | 16,777,214   | Legacy "Class A" / very large allocations             |
| /9   | 255.128.0.0         | 23        | 8,388,608       | 8,388,606    | Large ISP/enterprise allocation                       |
| /10  | 255.192.0.0         | 22        | 4,194,304       | 4,194,302    | Large ISP/enterprise allocation                       |
| /11  | 255.224.0.0         | 21        | 2,097,152       | 2,097,150    | Large ISP/enterprise allocation                       |
| /12  | 255.240.0.0         | 20        | 1,048,576       | 1,048,574    | Large private block (e.g. whole 172.16.0.0/12)        |
| /13  | 255.248.0.0         | 19        | 524,288         | 524,286      | Large enterprise/ISP allocation                       |
| /14  | 255.252.0.0         | 18        | 262,144         | 262,142      | Large enterprise/ISP allocation                       |
| /15  | 255.254.0.0         | 17        | 131,072         | 131,070      | Large enterprise allocation                           |
| /16  | 255.255.0.0         | 16        | 65,536          | 65,534       | Legacy "Class B" / whole private 192.168.0.0/16 block |
| /17  | 255.255.128.0       | 15        | 32,768          | 32,766       | Large campus/site network                             |
| /18  | 255.255.192.0       | 14        | 16,384          | 16,382       | Large campus/site network                             |
| /19  | 255.255.224.0       | 13        | 8,192           | 8,190        | Site/regional office network                          |
| /20  | 255.255.240.0       | 12        | 4,096           | 4,094        | Site/regional office network                          |
| /21  | 255.255.248.0       | 11        | 2,048           | 2,046        | Medium office network                                 |
| /22  | 255.255.252.0       | 10        | 1,024           | 1,022        | Medium office network                                 |
| /23  | 255.255.254.0       | 9         | 512             | 510          | Small-to-medium office network                        |
| /24  | 255.255.255.0       | 8         | 256             | 254          | Legacy "Class C" / typical LAN subnet                 |
| /25  | 255.255.255.128     | 7         | 128             | 126          | Half a typical LAN subnet                             |
| /26  | 255.255.255.192     | 6         | 64              | 62           | Small office/floor subnet                             |
| /27  | 255.255.255.224     | 5         | 32              | 30           | Small subnet (e.g. VLAN per team)                     |
| /28  | 255.255.255.240     | 4         | 16              | 14           | Small subnet (e.g. lab/DMZ segment)                   |
| /29  | 255.255.255.248     | 3         | 8               | 6            | Tiny subnet (handful of devices)                      |
| /30  | 255.255.255.252     | 2         | 4               | 2            | Point-to-point link (router-to-router)                |
| /31  | 255.255.255.254     | 1         | 2               | 2            | Point-to-point link, no broadcast (RFC 3021)          |
| /32  | 255.255.255.255     | 0         | 1               | 1            | Single host route (not a subnet)                      |

"Usable hosts" subtracts the network address and broadcast address from the total, since neither can be assigned to a device — except /31 (both addresses usable per RFC 3021, since a two-node link has no need for a broadcast address) and /32 (a single address identifying one host, with no network/broadcast concept at all).

## Calculating network, broadcast, and usable range

Given an IP and mask, work in binary (or just in the "interesting octet" where the mask stops being 255 or 0):

1. **Network address** = IP AND mask (zero out every host bit).
2. **Broadcast address** = network address with every host bit set to 1.
3. **Usable range** = every address strictly between network and broadcast.

**Worked example** — `192.168.10.130/26`:

- Mask is `255.255.255.192` → host bits = 6 → block size in the last octet = 256 − 192 = 64.
- The last octet, 130, falls in the block `128–191` (the 3rd /26 block: 0–63, 64–127, 128–191, 192–255).
- Network address: `192.168.10.128`
- Broadcast address: `192.168.10.191`
- Usable range: `192.168.10.129`–`192.168.10.190` (62 addresses)

The "block size = 256 − last-octet-of-mask" trick generalises to any octet the mask splits, and avoids doing full binary maths for the common cases.

## Private IP address ranges (RFC 1918)

| Range                         | CIDR           | Size                 |
| :---------------------------- | :------------- | :------------------- |
| 10.0.0.0 – 10.255.255.255     | 10.0.0.0/8     | 16,777,216 addresses |
| 172.16.0.0 – 172.31.255.255   | 172.16.0.0/12  | 1,048,576 addresses  |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | 65,536 addresses     |

These ranges are reserved for use inside private networks and are never routed on the public internet — any router on the public internet should drop traffic to/from them. That's why home and office LANs can all reuse `192.168.1.0/24` without conflict: it only has to be unique within its own private network, with NAT translating to a single public address (or small pool) at the boundary. Two other reserved-but-distinct ranges worth knowing: `127.0.0.0/8` (loopback, i.e. `localhost`) and `169.254.0.0/16` (link-local, auto-assigned when DHCP fails — APIPA on Windows).

## IPv4 vs IPv6 addressing

IPv6 keeps CIDR-style prefix notation (`2001:db8::/32`, `/64` being the standard subnet size for a single LAN segment) but drops the IPv4 baggage that makes the table above necessary:

- **No broadcast address, no reservation for one.** IPv6 replaced broadcast with multicast, so a /64 subnet's entire address space is usable host space — there's no "usable = total − 2" correction to make.
- **Subnets are enormous by default.** A /64 has 2^64 addresses (~18 quintillion) — sized for address-autoconfiguration (SLAAC) convenience, not because that many hosts are expected, so IPv6 subnetting is about splitting up prefixes (e.g. a /48 site allocation into /64s per VLAN) rather than squeezing out every last usable address the way IPv4 subnetting does.
- **The "private range" equivalent** is Unique Local Addresses, `fc00::/7` (commonly used as `fd00::/8`) — not routed on the public internet, analogous to RFC 1918 space but not subject to the same scarcity pressure that drove IPv4's tight subnetting habits.
