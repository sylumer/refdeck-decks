---
theme: default
version: 1.0
tags: [security, tls, cryptography, reference]
plugins: [com.thoughtasylum.callout]
---

# Cipher Suite Naming

How a cipher suite string like `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` decodes into the four separate algorithms it actually names — and which suites you'll still see negotiated today versus which ones are deprecated.

{callout type="tip" title="TLS 1.2 vs TLS 1.3 naming"}
TLS 1.2 suite names spell out four components (key exchange, authentication, cipher, hash) because TLS 1.2 lets you mix and match them. TLS 1.3 removed that flexibility — any public-key exchange is (EC)DHE, and authentication is negotiated separately via certificates — so TLS 1.3 suite names only have two components: cipher and hash. Use the selector below to compare both.
{/callout}

<div class="refdeck-cs-widget">
  <div class="refdeck-cs-picker">
    <button type="button" class="refdeck-cs-pick active" data-suite="tls12">TLS 1.2 example</button>
    <button type="button" class="refdeck-cs-pick" data-suite="tls13">TLS 1.3 example</button>
    <button type="button" class="refdeck-cs-pick" data-suite="old">Deprecated example</button>
  </div>
  <div class="refdeck-cs-string" id="refdeck-cs-string"></div>
  <div class="refdeck-cs-detail" id="refdeck-cs-detail">Select a section of the name above for details of that section.</div>
</div>

<style>
.refdeck-cs-widget {
  border: 1px solid rgba(127, 127, 127, 0.25);
  border-radius: 8px;
  padding: 0.9em;
  margin: 0.75em 0;
  background: rgba(127, 127, 127, 0.05);
}
.refdeck-cs-picker {
  display: flex;
  gap: 0.5em;
  flex-wrap: wrap;
  margin-bottom: 0.75em;
}
.refdeck-cs-pick {
  font: inherit;
  font-size: 0.85em;
  padding: 0.35em 0.7em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.3);
  background: rgba(127, 127, 127, 0.08);
  color: inherit;
  cursor: pointer;
}
.refdeck-cs-pick.active {
  background: rgba(127, 127, 127, 0.28);
  font-weight: 600;
}
.refdeck-cs-string {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.05em;
  line-height: 2.2;
  word-break: break-word;
}
.refdeck-cs-seg {
  cursor: pointer;
  padding: 0.15em 0.3em;
  border-radius: 4px;
  border-bottom: 2px solid transparent;
}
.refdeck-cs-seg:hover {
  background: rgba(127, 127, 127, 0.18);
}
.refdeck-cs-seg.selected {
  background: rgba(127, 127, 127, 0.3);
  border-bottom-color: currentColor;
  font-weight: 600;
}
.refdeck-cs-detail {
  margin-top: 0.6em;
  padding: 0.6em 0.7em;
  border-radius: 6px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.15);
  min-height: 3em;
  font-size: 0.95em;
  line-height: 1.4;
}
.refdeck-cs-detail b {
  display: block;
  margin-bottom: 0.2em;
}
</style>

<script>
(function () {
  var SUITES = {
    tls12: {
      label: "TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384",
      segs: [
        { text: "TLS", key: "protocol" },
        { text: "_", key: null },
        { text: "ECDHE", key: "kex" },
        { text: "_", key: null },
        { text: "RSA", key: "auth" },
        { text: "_", key: null },
        { text: "WITH", key: "with" },
        { text: "_", key: null },
        { text: "AES_256_GCM", key: "cipher" },
        { text: "_", key: null },
        { text: "SHA384", key: "hash" }
      ]
    },
    tls13: {
      label: "TLS_AES_256_GCM_SHA384",
      segs: [
        { text: "TLS", key: "protocol" },
        { text: "_", key: null },
        { text: "AES_256_GCM", key: "cipher13" },
        { text: "_", key: null },
        { text: "SHA384", key: "hash" }
      ]
    },
    old: {
      label: "TLS_RSA_WITH_RC4_128_SHA",
      segs: [
        { text: "TLS", key: "protocol" },
        { text: "_", key: null },
        { text: "RSA", key: "kexauth" },
        { text: "_", key: null },
        { text: "WITH", key: "with" },
        { text: "_", key: null },
        { text: "RC4_128", key: "cipher-old" },
        { text: "_", key: null },
        { text: "SHA", key: "hash-old" }
      ]
    }
  };

  var DETAILS = {
    protocol: ["Protocol", "Which protocol this suite applies to — always “TLS” (or “SSL” in the original, now-forbidden Netscape-era naming)."],
    kex: ["Key exchange — ECDHE", "Elliptic-curve Diffie-Hellman Ephemeral: how client and server agree on a shared secret. “Ephemeral” means a fresh key pair per session, giving forward secrecy — a later key/cert compromise can't decrypt past sessions."],
    auth: ["Authentication — RSA", "The algorithm used to verify the server's certificate/identity (signing the key exchange). Separate from RSA-as-key-exchange, which TLS 1.2 also supports but which lacks forward secrecy."],
    cipher: ["Bulk cipher — AES-256-GCM", "AES with a 256-bit key, in GCM (Galois/Counter Mode) — an AEAD mode providing both confidentiality and built-in integrity (authenticated encryption), so no separate MAC step is needed."],
    hash: ["Hash — SHA-384", "Used in the handshake's key derivation (HKDF/PRF) and, for non-AEAD ciphers, message authentication. Not the same role as a certificate's signature hash."],
    cipher13: ["Bulk cipher — AES-256-GCM", "Same AEAD cipher meaning as TLS 1.2. TLS 1.3 suite names drop key exchange and authentication entirely — any public-key exchange is (EC)DHE, and authentication is negotiated via separate signature_algorithms extensions, not encoded in the suite name."],
    kexauth: ["Key exchange + authentication — RSA", "In this older style, a single “RSA” here means RSA is used for *both* key exchange and authentication — no ephemeral key exchange, so no forward secrecy: if the server's private key is ever compromised, every past session encrypted under it can be decrypted retroactively."],
    "cipher-old": ["Bulk cipher — RC4-128", "RC4 is a stream cipher with known statistical biases in its keystream — practical plaintext-recovery attacks exist. Deprecated (RFC 7465, 2015) and removed from modern browsers/servers."],
    "hash-old": ["Hash — SHA-1", "Used here for HMAC message authentication (a different, still-reasonable role for SHA-1 even though it's broken for collision resistance) — but this whole suite is obsolete because of RC4 and lack of forward secrecy, not primarily because of this hash."],
    "with": ["With", "Separates the key exchange and authentication part of the name from the cipher and hash. It is not an algorithm itself."]
  };

  var stringEl = document.getElementById("refdeck-cs-string");
  var detailEl = document.getElementById("refdeck-cs-detail");
  var buttons = document.querySelectorAll(".refdeck-cs-pick");

  function renderSuite(id) {
    var suite = SUITES[id];
    stringEl.innerHTML = "";
    detailEl.textContent = "Select a section of the name above for details of that section.";
    suite.segs.forEach(function (seg) {
      if (!seg.key) {
        stringEl.appendChild(document.createTextNode(seg.text));
        return;
      }
      var span = document.createElement("span");
      span.className = "refdeck-cs-seg";
      span.textContent = seg.text;
      span.dataset.key = seg.key;
      span.addEventListener("click", function () {
        document.querySelectorAll(".refdeck-cs-seg.selected").forEach(function (s) {
          s.classList.remove("selected");
        });
        span.classList.add("selected");
        var d = DETAILS[seg.key];
        detailEl.innerHTML = "<b>" + d[0] + "</b>" + d[1];
      });
      stringEl.appendChild(span);
    });
  }

  buttons.forEach(function (btn) {
    btn.addEventListener("click", function () {
      buttons.forEach(function (b) { b.classList.remove("active"); });
      btn.classList.add("active");
      renderSuite(btn.dataset.suite);
    });
  });

  renderSuite("tls12");
})();
</script>

## Common suites in use today (TLS 1.2 and 1.3)

| Suite                                     | Notes                                                                                                  |
| :---------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| `TLS_AES_256_GCM_SHA384`                  | TLS 1.3 default-strength suite                                                                         |
| `TLS_AES_128_GCM_SHA256`                  | TLS 1.3, faster/smaller key, still considered secure                                                   |
| `TLS_CHACHA20_POLY1305_SHA256`            | TLS 1.3, ChaCha20-Poly1305 AEAD — fast in software without AES hardware acceleration (mobile/embedded) |
| `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`   | TLS 1.2, forward secrecy via ECDHE, widely supported                                                   |
| `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` | TLS 1.2, ECDSA certificates (smaller/faster than RSA at equivalent security)                           |

## Deprecated

{callout type="danger" title="Do not enable these"}
Disable all of these server-side. Modern browsers have dropped most of them, though some still offer RSA key exchange and CBC suites for older servers. They are not safe to use.
{/callout}

| Suite pattern                                                          | Why it's broken                                                                                                                                                                                    |
| :--------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Anything with `RC4`                                                    | Statistical keystream biases allow practical plaintext recovery (RFC 7465)                                                                                                                         |
| Anything starting `TLS_RSA_WITH_` (RSA as key exchange, not just auth) | No forward secrecy — a leaked server key retroactively decrypts all past sessions                                                                                                                  |
| Anything with `3DES` / `DES`                                           | Small 64-bit block size enables birthday-bound attacks (e.g. Sweet32); DES's 56-bit key is brute-forceable outright                                                                                |
| Anything with `NULL` (no encryption) or `EXPORT`                       | No confidentiality at all, or deliberately weakened for 1990s export restrictions                                                                                                                  |
| Anything with `MD5`                                                    | Used as the suite's hash/MAC; MD5 is obsolete, with broken collision resistance, and new designs should not use it even as HMAC-MD5                                                                |
| Non-AEAD `_CBC_` suites (e.g. `AES_256_CBC_SHA`)                       | Vulnerable to padding-oracle attacks (Lucky 13; POODLE in SSL 3.0) and, in TLS 1.0, to BEAST unless carefully mitigated; AEAD (`_GCM_`, ChaCha20-Poly1305) suites avoid the whole class of problem |

## Reading the four components (TLS 1.2 style)

```
TLS _ ECDHE  _   RSA   _WITH_  AES_256_GCM  _  SHA384
     ^kex        ^auth          ^cipher         ^hash
```

1. **Key exchange** — how the shared secret is derived (`ECDHE`, `DHE`, `RSA`, `ECDH`)
2. **Authentication** — how the server proves its identity (`RSA`, `ECDSA`, `PSK`)
3. **Bulk cipher** — the symmetric cipher (and mode) that encrypts the actual data (`AES_128_GCM`, `AES_256_GCM`, `CHACHA20_POLY1305`, `3DES_EDE_CBC`)
4. **Hash** — used in the handshake's PRF/key derivation and, for non-AEAD ciphers, the MAC (`SHA256`, `SHA384`, `SHA`/`SHA-1`)
