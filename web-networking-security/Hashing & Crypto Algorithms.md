---
theme: default
version: 1.0
tags: [security, cryptography, hashing, reference]
plugins: [com.thoughtasylum.callout]
---

# Hashing & Crypto Algorithms

What each algorithm produces, what it is for, and — critically — whether it is still safe for that specific use. "Broken" almost always means broken for *one* purpose (usually collision resistance), not for every purpose it's ever been used for.

{callout type="warning" title="Safety is per use case, not per algorithm"}
MD5 and SHA-1 are cryptographically broken for anything that depends on collision resistance (digital signatures, certificates, deduplication that must resist adversarial input). They are still completely fine as non-cryptographic checksums (accidental corruption detection, cache keys, git's object IDs) where nobody is deliberately crafting a collision.
{/callout}

## General-purpose hash functions

| Algorithm          | Output size          | Designed for                                                                    | Still safe for...                                                                                                           | Broken for...                                                                                                                                                 |
| :----------------- | :------------------- | :------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **MD5**            | 128 bits             | General cryptographic hashing (1992)                                            | Non-cryptographic checksums, cache/dedup keys                                                                               | Any security use — practical collision attacks since 2004; chosen-prefix collisions are cheap today                                                           |
| **SHA-1**          | 160 bits             | General cryptographic hashing (1995)                                            | Non-cryptographic checksums, some legacy non-security contexts (e.g. git's default object hash — being migrated to SHA-256) | TLS certificates, code signing, digital signatures — practical collisions demonstrated: identical-prefix (SHAttered, 2017) and chosen-prefix (SHAmbles, 2020) |
| **SHA-256**        | 256 bits             | General cryptographic hashing (SHA-2 family)                                    | Certificates, signatures, TLS, general integrity, blockchain — no known practical attack                                    | Nothing known; current default for most new systems                                                                                                           |
| **SHA-512**        | 512 bits             | Same as SHA-256, larger internal state                                          | Same as SHA-256, marginally faster than SHA-256 on 64-bit hardware                                                          | Nothing known                                                                                                                                                 |
| **SHA-3** (Keccak) | 224/256/384/512 bits | Structurally different (sponge construction) backup to SHA-2, standardised 2015 | Same uses as SHA-2; preferred where algorithmic diversity from SHA-2 matters                                                | Nothing known                                                                                                                                                 |

## Password hashing (deliberately slow)

General-purpose hashes above are **fast** — good for integrity checks, bad for passwords, since an attacker with a leaked hash database can try billions of guesses per second on commodity GPUs. Password hashing functions are deliberately slow and memory-hard to make brute-forcing expensive.

| Algorithm  | Output size                                         | Key property                                                                               | Status                                                                                                       |
| :--------- | :-------------------------------------------------- | :----------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **bcrypt** | 184-bit hash (typically stored as a 60-char string) | Tunable work factor (cost), based on Blowfish                                              | Still safe and widely used; fixed 72-byte input limit and no memory-hardness are its main limitations        |
| **scrypt** | Configurable                                        | Memory-hard (tunable CPU + RAM cost) — resists GPU/ASIC parallelisation better than bcrypt | Safe; used where memory-hardness matters (also popular for key derivation, e.g. some cryptocurrency wallets) |
| **Argon2** | Configurable                                        | Memory-hard, tunable time/memory/parallelism; won the 2015 Password Hashing Competition    | Current best-practice default (Argon2id variant) for new systems                                             |

{callout type="tip" title="Never roll your own"}
Always use a vetted library/framework function for password hashing (it handles salting, parameter selection, and constant-time comparison correctly) rather than implementing bcrypt/Argon2 parameter choices from scratch.
{/callout}

## Quick decision guide

- **Checking a downloaded file hasn't been corrupted?** MD5 or SHA-1 is fine — nobody is attacking an accidental bit flip.
- **Verifying a file hasn't been tampered with by an adversary, or checking a certificate/signature?** SHA-256 or better — collision resistance matters.
- **Storing a password?** bcrypt, scrypt, or Argon2 — never a general-purpose hash (even SHA-256) on its own, since it's too fast to brute-force at scale.
- **Deriving a key from a password (e.g. for encryption)?** scrypt or Argon2 (or PBKDF2 if constrained to FIPS-approved primitives) — the same memory-hardness reasoning as password storage applies.
