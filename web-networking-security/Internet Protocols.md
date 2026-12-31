---
theme: default
version: 1.0
tags: [networking, protocols, reference]
---

# Internet Protocols

Common and historical application/transport-layer protocols: what each is for, default port(s), and whether it's still current or largely superseded.

## Reference table

| Protocol  | Purpose                                         | Port(s)                                                    | Transport                                            | Layer (TCP/IP) | Status                                                                                              |
| :-------- | :---------------------------------------------- | :--------------------------------------------------------- | :--------------------------------------------------- | :------------- | :-------------------------------------------------------------------------------------------------- |
| HTTP      | Web page/resource transfer                      | 80                                                         | TCP                                                  | Application    | Current, but unencrypted — HTTPS preferred everywhere                                               |
| HTTPS     | Encrypted web transfer (HTTP over TLS)          | 443                                                        | TCP                                                  | Application    | Current, default for the web                                                                        |
| FTP       | Bulk file transfer                              | 21 (control), 20 (active data)                             | TCP                                                  | Application    | Legacy — unencrypted; superseded by SFTP/FTPS for anything sensitive                                |
| SFTP      | Secure file transfer (over SSH)                 | 22                                                         | TCP                                                  | Application    | Current — the modern default for scripted/manual file transfer                                      |
| FTPS      | FTP with TLS encryption bolted on               | 21 (control), plus dynamic/implicit 990                    | TCP                                                  | Application    | Niche — still seen in some enterprise/legacy pipelines, mostly displaced by SFTP                    |
| SSH       | Encrypted remote shell/tunnel/file transfer     | 22                                                         | TCP                                                  | Application    | Current, standard for remote admin                                                                  |
| Telnet    | Plaintext remote shell                          | 23                                                         | TCP                                                  | Application    | Legacy/insecure — superseded by SSH; survives on some IoT/console/lab equipment                     |
| SMTP      | Sending/relaying email                          | 25 (relay), 587 (submission, STARTTLS), 465 (implicit TLS) | TCP                                                  | Application    | Current                                                                                             |
| IMAP      | Retrieve/sync email, server-side folders        | 143 (plain), 993 (TLS)                                     | TCP                                                  | Application    | Current — preferred over POP3 for multi-device use                                                  |
| POP3      | Retrieve email, typically download-and-delete   | 110 (plain), 995 (TLS)                                     | TCP                                                  | Application    | Declining — still supported by most providers, IMAP dominant                                        |
| DNS       | Name resolution (hostname ↔ IP)                 | 53                                                         | UDP (queries), TCP (zone transfers, large responses) | Application    | Current, core internet infrastructure                                                               |
| DHCP      | Automatic IP address/config assignment          | 67 (server), 68 (client)                                   | UDP                                                  | Application    | Current, core LAN infrastructure                                                                    |
| NTP       | Clock synchronisation                           | 123                                                        | UDP                                                  | Application    | Current                                                                                             |
| SNMP      | Network device monitoring/management            | 161 (agent), 162 (traps)                                   | UDP                                                  | Application    | Current, mainly enterprise/ISP network management                                                   |
| TFTP      | Simple, auth-free file transfer                 | 69                                                         | UDP                                                  | Application    | Niche — PXE boot, firmware/config push on routers/switches, not for general use                     |
| WebSocket | Full-duplex persistent connection over HTTP     | 80 (ws), 443 (wss)                                         | TCP                                                  | Application    | Current — real-time web apps, chat, live data                                                       |
| MQTT      | Lightweight publish/subscribe messaging         | 1883 (plain), 8883 (TLS)                                   | TCP                                                  | Application    | Current — IoT and telemetry standard                                                                |
| WHOIS     | Domain/IP registration lookup                   | 43                                                         | TCP                                                  | Application    | Superseded by RDAP: since January 2025, ICANN requires it for only a few gTLDs (.com, .name, .post) |
| RDAP      | Domain/IP registration lookup (WHOIS successor) | 80, 443 (over HTTP/HTTPS)                                  | TCP                                                  | Application    | Current, returns structured JSON                                                                    |
| Gopher    | Menu-based document retrieval (pre-web)         | 70                                                         | TCP                                                  | Application    | Historical — see note below                                                                         |
| Archie    | Search index for anonymous FTP archives         | N/A (client/server, no fixed standard port)                | TCP                                                  | Application    | Historical — see note below                                                                         |

## Historical notes

**Gopher** (1991) was a menu-driven document/file retrieval protocol that predates the web's hyperlinked HTML model — you navigated nested text menus rather than clicking links inside documents. It lost to HTTP/HTML in the mid-1990s once browsers made the web's richer, embeddable format more attractive; a small enthusiast community still runs Gopher servers today, but it has no mainstream use.

**Archie** (1990) was the first tool to index the filenames on public anonymous-FTP servers so they could be searched — effectively a pre-web search engine for FTP archives. It became irrelevant once web search engines could crawl and index content directly, and had no meaningful role left by the late 1990s.

## Notes

- "Current" doesn't mean "secure by default" — HTTP, FTP, and Telnet are current-*ish* in the sense they're still spoken on the wire in places, but each has a secure/successor protocol (HTTPS, SFTP/FTPS, SSH) that should be preferred whenever there's a choice.
- Port numbers above are IANA-registered defaults; many of these are commonly re-mapped in practice (e.g. SSH on a non-22 port for security-through-obscurity, HTTPS on 8443 behind a proxy).
- UDP-based protocols (DNS, DHCP, NTP, SNMP, TFTP) favour low overhead over guaranteed delivery — fine for small, frequent, loss-tolerant exchanges; DNS falls back to TCP when a response won't fit in a single UDP packet.
