---
theme: default
version: 1.0
tags: [security, networking, dns, reference]
plugins: [com.thoughtasylum.callout]
---

# DNS Record Types

The record types you'll actually run into reading a zone file or debugging with `dig`: what each one maps, how its data is formatted, and what commonly goes wrong with it.

## Reference table

| Type      | Maps                                             | Data format                                                             | Common use                                                                                                                 |
| :-------- | :----------------------------------------------- | :---------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **A**     | Hostname → IPv4 address                          | `93.184.216.34`                                                         | The basic "where does this name point" record                                                                              |
| **AAAA**  | Hostname → IPv6 address                          | `2606:2800:220:1:248:1893:25c8:1946`                                    | IPv6 equivalent of A                                                                                                       |
| **CNAME** | Hostname → another hostname (alias)              | `www.example.com.`                                                      | Pointing one name at another instead of duplicating an IP; cannot coexist with other records on the same name              |
| **MX**    | Domain → mail server hostname, with priority     | `10 mail.example.com.`                                                  | Where to deliver email for the domain; lower priority number = tried first                                                 |
| **TXT**   | Domain/name → arbitrary text                     | `"v=spf1 include:_spf.example.com ~all"`                                | SPF/DKIM/DMARC policy, domain ownership verification, any free-form key=value data                                         |
| **NS**    | Domain → authoritative nameserver hostname       | `ns1.example.com.`                                                      | Delegates a zone (or subzone) to the nameservers that answer for it                                                        |
| **SOA**   | Zone → authoritative source + zone metadata      | `ns1.example.com. admin.example.com. 2024010101 7200 3600 1209600 3600` | Serial number (for zone transfer sync), refresh/retry/expire/minimum-TTL timers — one per zone                             |
| **SRV**   | Service → host + port + priority/weight          | `10 60 5060 sipserver.example.com.`                                     | Locating a specific service (e.g. SIP, XMPP) without a fixed, well-known port                                              |
| **PTR**   | IP address → hostname (reverse lookup)           | `example.com.` (lives in `in-addr.arpa`/`ip6.arpa`)                     | Reverse DNS — used by mail servers and some access controls to sanity-check that an IP's forward and reverse names line up |
| **CAA**   | Domain → which CAs may issue certificates for it | `0 issue "letsencrypt.org"`                                             | Restricts certificate issuance; CAs are required to check this before issuing                                              |

## Worked examples

```txt
example.com.        A       93.184.216.34
example.com.        AAAA    2606:2800:220:1:248:1893:25c8:1946
www.example.com.    CNAME   example.com.
example.com.        MX      10 mail.example.com.
example.com.        TXT     "v=spf1 mx -all"
example.com.        NS      ns1.example.com.
example.com.        SOA     ns1.example.com. admin.example.com. (
                             2024010101 ; serial
                             7200       ; refresh
                             3600       ; retry
                             1209600    ; expire
                             3600 )     ; minimum TTL
_sip._tcp.example.com. SRV  10 60 5060 sipserver.example.com.
34.216.184.93.in-addr.arpa. PTR example.com.
example.com.        CAA     0 issue "letsencrypt.org"
```

## Reading a `dig` answer

```sh
dig example.com MX +short
10 mail.example.com.
20 mail2.example.com.
```

`dig` output columns are `NAME  TTL  CLASS  TYPE  DATA` — `+short` strips everything but the data column. `CLASS` is almost always `IN` (Internet) and can be ignored in practice.

## Things worth knowing

{callout type="warning" title="CNAME can't share a name"}
A name with a `CNAME` record cannot also have an `A`, `TXT`, `MX`, or any other record — that's why a bare apex domain (`example.com`, no subdomain) generally can't use a `CNAME` and needs an `A`/`AAAA` (or a provider-specific "ALIAS"/"ANAME" record) instead.
{/callout}

{callout type="tip" title="SOA serial format"}
The SOA serial number just needs to increase on every zone change — no format is enforced — but `YYYYMMDDnn` (e.g. `2024010101` for the first change on 1 Jan 2024) is the near-universal convention, since it sorts correctly and self-documents the last edit date.
{/callout}

{callout type="note" title="TTL isn't shown in the table above"}
Every record type also carries a TTL (seconds a resolver may cache the answer) — omitted here since it's a property of the record's lifetime, not something that varies by type.
{/callout}
