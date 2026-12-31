---
theme: default
version: 1.0
tags: [binary, hexadecimal, number-bases, reference]
---

# Number Base Conversion

Binary, octal, decimal, and hexadecimal — place value, how to convert between them by hand, and the bit-width reference you always end up needing alongside them.

## Try it — type a number in any base

Type into any field; the other three update live. Binary/octal/hex accept optional `0b`/`0o`/`0x` prefixes (stripped automatically).

<div class="refdeck-base-conv">
  <label>Binary <input type="text" id="baseBin" inputmode="numeric" placeholder="e.g. 11011" /></label>
  <label>Octal <input type="text" id="baseOct" inputmode="numeric" placeholder="e.g. 33" /></label>
  <label>Decimal <input type="text" id="baseDec" inputmode="numeric" placeholder="e.g. 27" /></label>
  <label>Hexadecimal <input type="text" id="baseHex" inputmode="text" placeholder="e.g. 1B" /></label>
</div>
<p id="baseConvError" class="refdeck-base-conv-error" hidden></p>

<style>
.refdeck-base-conv {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 0.7em;
  margin: 0.8em 0;
}
.refdeck-base-conv label {
  display: flex;
  flex-direction: column;
  gap: 0.3em;
  font-size: 0.85em;
  font-weight: 600;
  opacity: 0.85;
}
.refdeck-base-conv input {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-weight: 400;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-base-conv input:invalid,
.refdeck-base-conv input.refdeck-base-invalid {
  border-color: rgba(220, 60, 50, 0.7);
}
.refdeck-base-conv-error {
  color: #d1242f;
  font-size: 0.85em;
}
</style>

<script>
(function () {
  var fields = {
    2: document.getElementById("baseBin"),
    8: document.getElementById("baseOct"),
    10: document.getElementById("baseDec"),
    16: document.getElementById("baseHex")
  };
  var error = document.getElementById("baseConvError");
  var prefixes = { 2: /^0b/i, 8: /^0o/i, 16: /^0x/i };

  function setAll(value) {
    Object.keys(fields).forEach(function (base) {
      fields[base].classList.remove("refdeck-base-invalid");
      fields[base].value = value.toString(Number(base)).toUpperCase();
    });
    error.hidden = true;
  }

  setAll(27);

  Object.keys(fields).forEach(function (baseStr) {
    var base = Number(baseStr);
    var input = fields[base];
    input.addEventListener("input", function () {
      var raw = input.value.trim();
      if (prefixes[base]) raw = raw.replace(prefixes[base], "");
      if (raw === "") {
        error.hidden = true;
        return;
      }
      var valid = new RegExp("^[0-9A-Fa-f]+$").test(raw);
      var digitsForBase = "0123456789ABCDEF".slice(0, base);
      var allInBase = raw.toUpperCase().split("").every(function (ch) {
        return digitsForBase.indexOf(ch) !== -1;
      });
      if (!valid || !allInBase) {
        input.classList.add("refdeck-base-invalid");
        error.textContent = "Not a valid base " + base + " digit sequence.";
        error.hidden = false;
        return;
      }
      var literal = { 2: "0b", 8: "0o", 10: "", 16: "0x" };
      var value = BigInt(literal[base] + raw); // BigInt: exact beyond 2^53
      Object.keys(fields).forEach(function (otherBaseStr) {
        var otherBase = Number(otherBaseStr);
        if (otherBase === base) return;
        fields[otherBase].classList.remove("refdeck-base-invalid");
        fields[otherBase].value = value.toString(otherBase).toUpperCase();
      });
      input.classList.remove("refdeck-base-invalid");
      error.hidden = true;
    });
  });
})();
</script>

## Place value

Every positional number system represents a value as a sum of digits × (base)^position, counting positions right-to-left from 0:

| Base | Name        | Digits used | `27` (decimal) written in this base |
| :--- | :---------- | :---------- | :---------------------------------- |
| 2    | Binary      | `0 1`       | `11011`                             |
| 8    | Octal       | `0–7`       | `33`                                |
| 10   | Decimal     | `0–9`       | `27`                                |
| 16   | Hexadecimal | `0–9 A–F`   | `1B`                                |

Worked example — `11011` in binary:

```txt
1×2⁴ + 1×2³ + 0×2² + 1×2¹ + 1×2⁰
= 16  +  8  +  0  +  2  +  1
= 27
```

## Converting decimal → any base (repeated division)

Divide by the target base repeatedly, keeping remainders; read the remainders bottom-to-top.

```txt
27 ÷ 2 = 13 remainder 1
13 ÷ 2 =  6 remainder 1
 6 ÷ 2 =  3 remainder 0
 3 ÷ 2 =  1 remainder 1
 1 ÷ 2 =  0 remainder 1
                        read bottom-up: 11011
```

## Converting binary ↔ hex/octal directly (no decimal needed)

Because 16 = 2⁴ and 8 = 2³, binary groups directly into hex nibbles or octal triplets — pad the leftmost group with zeros:

```txt
Binary:  0001 1011  →  hex digit per 4 bits    →  1   B  = 0x1B
Binary:  011 011    →  octal digit per 3 bits  →  3   3  = 0o33
```

This is *why* hex and octal exist as programming conveniences — they're compact, human-typeable stand-ins for binary that convert digit-by-digit with no arithmetic.

## Common bit-width reference

| Term         | Bits | Range (unsigned)             | Range (two's-complement signed) |
| :----------- | :--- | :--------------------------- | :------------------------------ |
| Bit          | 1    | 0–1                          | —                               |
| Nibble       | 4    | 0–15 (`0x0`–`0xF`)           | −8–7                            |
| Byte / octet | 8    | 0–255 (`0x00`–`0xFF`)        | −128–127                        |
| Word (x86)   | 16   | 0–65,535                     | −32,768–32,767                  |
| Dword        | 32   | 0–4,294,967,295              | −2,147,483,648–2,147,483,647    |
| Qword        | 64   | 0–18,446,744,073,709,551,615 | ±~9.2×10¹⁸                      |

A nibble is exactly one hex digit — that's the whole reason hex is the conventional way to write byte values (`0xFF` reads as two nibbles, `1111 1111` as eight bits).
