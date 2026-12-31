---
theme: default
version: 1.0
tags: [security, encoding, base64, reference]
---

# Base64 Encoding

How arbitrary binary data gets represented as plain ASCII text: the 64-character alphabet, the 3-bytes-to-4-characters grouping, padding, and the URL-safe variant.

## Try it

Type below — the encoder runs entirely in this card, live, byte-for-byte.

<div class="refdeck-b64-widget">
  <label for="refdeck-b64-input">Input text</label>
  <textarea id="refdeck-b64-input" rows="3" placeholder="Type something...">Hi</textarea>
  <div class="refdeck-b64-row">
    <div class="refdeck-b64-col">
      <label>Standard Base64</label>
      <div class="refdeck-b64-output" id="refdeck-b64-standard"></div>
    </div>
    <div class="refdeck-b64-col">
      <label>URL-safe Base64</label>
      <div class="refdeck-b64-output" id="refdeck-b64-urlsafe"></div>
    </div>
  </div>
  <div class="refdeck-b64-bits" id="refdeck-b64-bits"></div>
</div>

<style>
.refdeck-b64-widget {
  border: 1px solid rgba(127, 127, 127, 0.25);
  border-radius: 8px;
  padding: 0.9em;
  margin: 0.75em 0;
  background: rgba(127, 127, 127, 0.05);
}
.refdeck-b64-widget label {
  display: block;
  font-size: 0.85em;
  opacity: 0.75;
  margin-bottom: 0.25em;
}
.refdeck-b64-widget textarea {
  width: 100%;
  box-sizing: border-box;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.95em;
  padding: 0.5em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.3);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
  resize: vertical;
}
.refdeck-b64-row {
  display: flex;
  gap: 0.75em;
  margin-top: 0.6em;
  flex-wrap: wrap;
}
.refdeck-b64-col {
  flex: 1;
  min-width: 220px;
}
.refdeck-b64-output {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.95em;
  padding: 0.5em;
  border-radius: 6px;
  background: rgba(127, 127, 127, 0.1);
  border: 1px solid rgba(127, 127, 127, 0.2);
  min-height: 1.4em;
  word-break: break-all;
}
.refdeck-b64-bits {
  margin-top: 0.6em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.85em;
  opacity: 0.85;
  white-space: pre-wrap;
  line-height: 1.5;
}
</style>

<script>
(function () {
  var B64_CHARS = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";

  function bytesToBase64(bytes, urlSafe) {
    var chars = urlSafe
      ? B64_CHARS.slice(0, 62) + "-_"
      : B64_CHARS;
    var out = "";
    var i = 0;
    for (; i + 3 <= bytes.length; i += 3) {
      var n = (bytes[i] << 16) | (bytes[i + 1] << 8) | bytes[i + 2];
      out += chars[(n >> 18) & 63] + chars[(n >> 12) & 63] + chars[(n >> 6) & 63] + chars[n & 63];
    }
    var remaining = bytes.length - i;
    if (remaining === 1) {
      var n1 = bytes[i] << 16;
      out += chars[(n1 >> 18) & 63] + chars[(n1 >> 12) & 63] + (urlSafe ? "" : "==");
    } else if (remaining === 2) {
      var n2 = (bytes[i] << 16) | (bytes[i + 1] << 8);
      out += chars[(n2 >> 18) & 63] + chars[(n2 >> 12) & 63] + chars[(n2 >> 6) & 63] + (urlSafe ? "" : "=");
    }
    return out;
  }

  function bitsBreakdown(bytes) {
    if (bytes.length === 0) return "";
    var take = bytes.slice(0, 3);
    var bin = Array.prototype.map.call(take, function (b) {
      return b.toString(2).padStart(8, "0");
    }).join("");
    while (bin.length % 6 !== 0) bin += "0";
    var groups = [];
    for (var i = 0; i < bin.length; i += 6) groups.push(bin.slice(i, i + 6));
    var label = "First " + take.length + " byte" + (take.length === 1 ? "" : "s") + " as bits: "
      + Array.prototype.map.call(take, function (b) { return b.toString(2).padStart(8, "0"); }).join(" ")
      + "\nRegrouped into 6-bit chunks: " + groups.join(" ")
      + " -> indices " + groups.map(function (g) { return parseInt(g, 2); }).join(", ");
    return label;
  }

  function render() {
    var input = document.getElementById("refdeck-b64-input");
    var std = document.getElementById("refdeck-b64-standard");
    var url = document.getElementById("refdeck-b64-urlsafe");
    var bits = document.getElementById("refdeck-b64-bits");
    if (!input) return;
    var bytes = new TextEncoder().encode(input.value);
    std.textContent = bytesToBase64(bytes, false) || "(empty)";
    url.textContent = bytesToBase64(bytes, true) || "(empty)";
    bits.textContent = bitsBreakdown(bytes);
  }

  var el = document.getElementById("refdeck-b64-input");
  if (el) {
    el.addEventListener("input", render);
    render();
  }
})();
</script>

## The alphabet

Base64 represents data using only 64 printable, mail-safe characters — chosen so the encoded output survives being passed through text-oriented systems (email, JSON, XML) that might mangle raw binary:

| Index range | Characters                       |
| :---------- | :------------------------------- |
| 0–25        | `A`–`Z`                          |
| 26–51       | `a`–`z`                          |
| 52–61       | `0`–`9`                          |
| 62          | `+` (standard) or `-` (URL-safe) |
| 63          | `/` (standard) or `_` (URL-safe) |

Each character encodes exactly 6 bits (2⁶ = 64 possible values, hence "base 64").

## How 3 bytes become 4 characters

3 bytes = 24 bits, and 24 bits divides evenly into four 6-bit groups — that's the whole trick. Each 6-bit group (0–63) is looked up in the alphabet above to produce one output character:

```txt
Input bytes (ASCII "Man"):    M         a         n
                          01001101  01100001  01101110

Regroup into 6-bit chunks: 010011  010110  000101  101110
                              19      22       5      46

Base64 output:                 T       W       F       u
```

```txt
B64("Man")  →  "TWFu"
```

3 input bytes always produce exactly 4 output characters — so Base64-encoded data is always about **4/3 (≈33%) larger** than the original.

## Padding

Input isn't always a multiple of 3 bytes. When it isn't, the last group is padded with `=`:

| Remaining bytes   | Output              | Padding          |
| :---------------- | :------------------ | :--------------- |
| 3 (even multiple) | 4 characters        | none             |
| 2                 | 3 characters + `=`  | 1 pad character  |
| 1                 | 2 characters + `==` | 2 pad characters |

The padding character (`=`) isn't part of the 64-character alphabet — it's a placeholder marking "this last group had fewer than 3 source bytes," letting a decoder know exactly how many trailing bits to discard rather than treat them as data.

## URL-safe variant

Standard Base64's `+` and `/` are both reserved/special characters in URLs and filenames (`+` means "space" in query strings, `/` is a path separator). The URL-safe variant (RFC 4648 §5) substitutes them:

| Standard       | URL-safe                                                                                |
| :------------- | :-------------------------------------------------------------------------------------- |
| `+` (index 62) | `-`                                                                                     |
| `/` (index 63) | `_`                                                                                     |
| `=` padding    | often omitted entirely (length is inferred, or the caller pads it back before decoding) |

Everything else about the algorithm — the 3-bytes-to-4-characters grouping, the 64-symbol alphabet's first 62 entries — is identical; only those two symbols (and padding convention) differ, so standard and URL-safe Base64 are trivially convertible between each other.
