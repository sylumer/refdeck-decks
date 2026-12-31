---
theme: default
version: 1.0
tags: [security, tls, networking, reference]
plugins: [com.thoughtasylum.diagram, com.thoughtasylum.callout]
---

# TLS Handshake

The message flow that sets up a TLS connection — how client and server agree on a protocol version, cipher, and shared keys before any application data moves.

## TLS 1.2 handshake (2 round trips)

{diagram}
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (versions, cipher suites, random)
    S->>C: ServerHello (chosen version + cipher suite, random)
    S->>C: Certificate
    S->>C: ServerKeyExchange
    S->>C: ServerHelloDone
    Note over C: verify certificate, compute pre-master secret
    C->>S: ClientKeyExchange
    C->>S: ChangeCipherSpec
    C->>S: Finished (encrypted)
    S->>C: ChangeCipherSpec
    S->>C: Finished (encrypted)
    Note over C,S: Application Data (encrypted)
{/diagram}

1. **ClientHello** — client proposes TLS versions it supports, a list of cipher suites (in preference order), and a random value (`client_random`, used later in key derivation).
2. **ServerHello** — server picks one version and one cipher suite from the client's list, and sends its own random value (`server_random`).
3. **Certificate** — server sends its certificate chain so the client can verify its identity.
4. **ServerKeyExchange** — sent when the chosen cipher suite needs extra key-exchange data (e.g. the server's ephemeral ECDHE public key) beyond what's in the certificate.
5. **ServerHelloDone** — server signals it's finished with this phase.
6. **ClientKeyExchange** — client sends its half of the key exchange (e.g. its own ECDHE public key, or an RSA-encrypted pre-master secret for older RSA-key-exchange suites). Both sides can now independently derive the same **master secret** from `client_random` + `server_random` + the exchanged key material.
7. **ChangeCipherSpec / Finished** (both directions) — each side confirms the handshake wasn't tampered with (`Finished` is a MAC over the entire handshake transcript) and switches to the newly derived symmetric keys.
8. **Application Data** now flows encrypted under those keys.

That's **two full round trips** before any application data can be sent (ClientHello → ServerHello …Done, then ClientKeyExchange…Finished → ServerFinished).

## TLS 1.3 handshake (1 round trip)

{diagram}
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (supported groups + key_share, cipher suites)
    Note over S: derive handshake keys from key_share
    S->>C: ServerHello (key_share)
    Note over S: everything below is encrypted under handshake keys
    S->>C: EncryptedExtensions
    S->>C: Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    Note over C: verify certificate + Finished, derive application keys
    C->>S: Finished
    Note over C,S: Application Data (encrypted) - 1-RTT
{/diagram}

TLS 1.3 collapses this into **one round trip** by having the client guess the key-exchange group and send its `key_share` (its ephemeral public key) in the *first* message, instead of waiting to be told which group to use:

1. **ClientHello** carries both the cipher suite list *and* a `key_share` extension (a guessed key-exchange group's public value) up front.
2. The server, on receiving it, can immediately derive the handshake encryption keys — so **everything after ServerHello is already encrypted**, including the server's own certificate (unlike TLS 1.2, where the certificate is sent in the clear).
3. **EncryptedExtensions** replaces several TLS 1.2 extension-carrying messages.
4. **CertificateVerify** is a signature over the handshake transcript, proving the server holds the certificate's private key.
5. **Finished** (both directions) confirms transcript integrity, same role as TLS 1.2.
6. The client can typically send application data immediately after its own `Finished` — genuine **1-RTT**, half the round trips of TLS 1.2.

{callout type="tip" title="0-RTT resumption"}
For a *repeat* connection to a server seen recently, TLS 1.3 also supports 0-RTT: the client sends early application data alongside its very first ClientHello, using keys derived from a previous session's resumption secret. It trades a round trip for a replay-attack risk (a captured 0-RTT request can be resent), so servers only allow it for requests that are safe to replay (e.g. GET requests, not payments).
{/callout}

## Key differences at a glance

|                                 | TLS 1.2                                           | TLS 1.3                                             |
| :------------------------------ | :------------------------------------------------ | :-------------------------------------------------- |
| Round trips before app data     | 2                                                 | 1 (0 with resumption)                               |
| Certificate visibility          | Sent in the clear                                 | Encrypted (after ServerHello)                       |
| Key exchange                    | RSA or (EC)DHE, suite-dependent                   | (EC)DHE and/or PSK — RSA key exchange removed       |
| Forward secrecy                 | Optional (only with DHE/ECDHE suites)             | Yes, except PSK-only resumption and 0-RTT data      |
| Cipher suite naming             | 4 parts: kex + auth + cipher + hash               | 2 parts: cipher + hash (auth negotiated separately) |
| Compression                     | Supported (enabled CRIME attack)                  | Removed                                             |
| Renegotiation                   | Supported (had CVE-2009-3555 before RFC 5746 fix) | Removed entirely                                    |
| Static RC4/3DES/CBC-mode suites | Allowed if negotiated                             | Not defined — only AEAD ciphers                     |

{callout type="note" title="Where cipher suite negotiation happens"}
Both handshakes negotiate a cipher suite in the ClientHello/ServerHello exchange shown above — this card is about the *message flow* only.
{/callout}
