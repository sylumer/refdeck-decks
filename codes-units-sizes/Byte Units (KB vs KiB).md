---
theme: default
version: 1.0
tags: [bytes, storage, units, reference]
plugins: [com.thoughtasylum.callout]
---

# Byte Units (KB vs KiB)

Why a "1 TB" drive shows up as roughly 931 GB in your OS, why RAM is always sized in suspiciously round binary numbers, and the decimal/binary unit split that causes both.

{callout type="warning" title="KB has meant two different things for decades"}
Historically, `KB`/`MB`/`GB` were used informally to mean **both** the SI decimal values (1000, 1,000,000, ...) and the binary values (1024, 1,048,576, ...) depending on context — memory manufacturers and OS kernels leaned binary, storage/network vendors leaned decimal. The `KiB`/`MiB`/`GiB` series exists specifically to remove that ambiguity, but plenty of software (and most people) still just say "KB" and mean 1024.
{/callout}

## The two systems side by side

| Decimal (SI, base 10) | Value         | Binary (IEC, base 2) | Value         | Binary ÷ Decimal |
| :-------------------- | ------------: | :------------------- | ------------: | :--------------- |
| 1 kB (kilobyte)       | 1,000         | 1 KiB (kibibyte)     | 1,024         | 1.024×           |
| 1 MB (megabyte)       | 1,000,000     | 1 MiB (mebibyte)     | 1,048,576     | 1.049×           |
| 1 GB (gigabyte)       | 1,000,000,000 | 1 GiB (gibibyte)     | 1,073,741,824 | 1.074×           |
| 1 TB (terabyte)       | 10¹²          | 1 TiB (tebibyte)     | 2⁴⁰           | 1.100×           |
| 1 PB (petabyte)       | 10¹⁵          | 1 PiB (pebibyte)     | 2⁵⁰           | 1.126×           |

The gap compounds — it's only 2.4% at kilo, but by tebi/tera it's already 10%. That 10% is exactly why a "1 TB" (10¹² byte, decimal) drive reports as roughly 931 GiB when an OS that reports in binary units (mislabelled "GB") divides that same byte count by 2⁴⁰ instead of 10⁹.

## Try it — see both readings of a byte count

<div class="refdeck-byte-wrap">
  <label>Bytes <input type="text" id="byteInput" inputmode="numeric" placeholder="e.g. 1000000000" /></label>
</div>
<div id="byteResult" class="refdeck-byte-result"></div>

<style>
.refdeck-byte-wrap { margin: 0.8em 0 0.4em; }
.refdeck-byte-wrap label {
  display: flex;
  flex-direction: column;
  gap: 0.3em;
  font-size: 0.85em;
  font-weight: 600;
  opacity: 0.85;
  max-width: 320px;
}
.refdeck-byte-wrap input {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-byte-result {
  display: flex;
  gap: 1.5em;
  flex-wrap: wrap;
  margin: 0.6em 0 1em;
  font-size: 0.92em;
}
.refdeck-byte-result div { min-width: 180px; }
.refdeck-byte-result strong { display: block; font-size: 0.8em; opacity: 0.7; font-weight: 600; }
</style>

<script>
(function () {
  var input = document.getElementById("byteInput");
  var out = document.getElementById("byteResult");
  var DECIMAL = [["kB", 1e3], ["MB", 1e6], ["GB", 1e9], ["TB", 1e12]];
  var BINARY = [["KiB", 1024], ["MiB", 1024 ** 2], ["GiB", 1024 ** 3], ["TiB", 1024 ** 4]];

  function bestUnit(bytes, table) {
    var chosen = table[0];
    table.forEach(function (u) { if (bytes >= u[1]) chosen = u; });
    return chosen[0] + " " + (bytes / chosen[1]).toFixed(3);
  }

  function render() {
    var bytes = Number(input.value);
    if (input.value.trim() === "" || isNaN(bytes) || bytes < 0) { out.innerHTML = ""; return; }
    out.innerHTML =
      "<div><strong>Decimal (SI)</strong>" + bestUnit(bytes, DECIMAL) + "</div>" +
      "<div><strong>Binary (IEC)</strong>" + bestUnit(bytes, BINARY) + "</div>";
  }

  input.addEventListener("input", render);
  input.value = "1000000000";
  render();
})();
</script>

## Why storage vendors and OSes disagree

- **Storage vendors** (hard drive/SSD manufacturers) advertise capacity in **decimal** — a "1 TB" drive genuinely contains 1,000,000,000,000 bytes. This has been standard practice since well before the ambiguity was formalised, and it's also just easier marketing maths.
- **Operating systems** historically reported sizes in **binary**, while still printing the decimal-looking label "GB" — Windows' File Explorer is the most visible offender still doing this today. macOS switched to genuinely decimal reporting (with correct `GB` labels) starting around Snow Leopard/OS X 10.6. Command-line tools vary: `df -h` and `ls -lh` report binary units, while `df -H` reports decimal ones.
- **RAM** is priced and labelled in binary-aligned decimal-looking numbers (`8 GB`, `16 GB`) but is *physically* binary — DRAM capacity is built from power-of-two address lines, so it's actually 8×2³⁰ bytes, not 8×10⁹. This is the one case where "GB" meaning `GiB` isn't really optional; the hardware doesn't come in decimal-round sizes.
- The visible symptom for most people: a "1 TB" drive showing up as "931 GB" (or "931 GiB" on a correctly-labelled system) — that's the same physical byte count read through the other unit.

## Historical context

The IEC formally defined `KiB`/`MiB`/`GiB`/... in 1998 specifically to end this ambiguity, building on an earlier, less widely adopted JEDEC memory-industry convention that used `K`/`M`/`G` for binary values just for RAM specifically. Adoption of the `-ibi-` units has been slow and uneven — KDE shows them by default, whereas GNOME shows decimal `kB`/`MB` and GNU `df -h` prints a bare `K`/`M`/`G` for binary values. Most consumer software (and most people, in speech) still says "megabyte" and lets context (or bytes) disambiguate.

{callout type="tip" title="When it actually matters"}
Anywhere a size crosses a trust or billing boundary — cloud storage invoices, download size estimates, "how much space is left" UI — verify which base the number you're reading (or writing) uses. A factor of 1.074× per GB is small until someone reconciles an invoice against it.
{/callout}
