---
theme: default
version: 1.0
tags: [networking, ports, reference]
---

# Common Network Ports

This is not the full IANA registry (~14,000 entries) of TCP/UDP ports, but just some of the ones you might commonly come upon.

## Web

| Port | Protocol | Service                                   |
| :--: | :------- | :---------------------------------------- |
| 80   | TCP      | HTTP                                      |
| 443  | TCP      | HTTPS                                     |
| 8080 | TCP      | HTTP alternate (common dev/proxy default) |
| 8443 | TCP      | HTTPS alternate                           |
| 3000 | TCP      | Common Node/Rails/dev-server default      |

## File transfer

| Port      | Protocol | Service                         |
| :-------: | :------- | :------------------------------ |
| 20        | TCP      | FTP (data)                      |
| 21        | TCP      | FTP (control)                   |
| 22        | TCP      | SSH (also carries SFTP and SCP) |
| 69        | UDP      | TFTP                            |
| 989 / 990 | TCP      | FTPS (data / control)           |

Note: **SFTP is not FTP over SSL** — it's a wholly different protocol that tunnels file transfer over an SSH connection, hence port 22, not a port of its own.

## Email

| Port | Protocol | Service                                      |
| :--: | :------- | :------------------------------------------- |
| 25   | TCP      | SMTP (server-to-server relay)                |
| 465  | TCP      | SMTPS (implicit TLS)                         |
| 587  | TCP      | SMTP submission (client-to-server, STARTTLS) |
| 110  | TCP      | POP3                                         |
| 995  | TCP      | POP3S                                        |
| 143  | TCP      | IMAP                                         |
| 993  | TCP      | IMAPS                                        |

## Remote access

| Port | Protocol | Service                      |
| :--: | :------- | :--------------------------- |
| 22   | TCP      | SSH                          |
| 23   | TCP      | Telnet (unencrypted, legacy) |
| 3389 | TCP      | RDP (Windows Remote Desktop) |
| 5900 | TCP      | VNC                          |

## Name resolution & directory

| Port    | Protocol | Service                |
| :-----: | :------- | :--------------------- |
| 53      | TCP/UDP  | DNS                    |
| 67 / 68 | UDP      | DHCP (server / client) |
| 389     | TCP      | LDAP                   |
| 636     | TCP      | LDAPS                  |
| 123     | UDP      | NTP                    |

## Databases

| Port  | Protocol | Service                  |
| :---: | :------- | :----------------------- |
| 3306  | TCP      | MySQL / MariaDB          |
| 5432  | TCP      | PostgreSQL               |
| 6379  | TCP      | Redis                    |
| 27017 | TCP      | MongoDB                  |
| 1433  | TCP      | Microsoft SQL Server     |
| 5984  | TCP      | CouchDB                  |
| 9200  | TCP      | Elasticsearch (HTTP API) |

## Messaging / misc infra

| Port      | Protocol | Service             |
| :-------: | :------- | :------------------ |
| 5672      | TCP      | AMQP (RabbitMQ)     |
| 9092      | TCP      | Kafka               |
| 2181      | TCP      | ZooKeeper           |
| 11211     | TCP      | Memcached           |
| 161 / 162 | UDP      | SNMP (agent / trap) |
| 445       | TCP      | SMB / CIFS          |
| 111       | TCP/UDP  | RPCbind (NFS)       |

## Well-known ranges

| Range       | Category                                                                   |
| :---------- | :------------------------------------------------------------------------- |
| 0–1023      | Well-known/system ports — require root/admin to bind on Unix               |
| 1024–49151  | Registered ports — assigned to specific services by IANA but user-bindable |
| 49152–65535 | Dynamic/private/ephemeral — used for outgoing client connections           |
