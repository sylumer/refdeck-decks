---
theme: default
version: 1.0
tags: [roman-numerals, reference]
---

# Roman Numerals

Symbol values, the subtractive-notation rule, and a live bidirectional converter.

## Try it — type either side

<div class="refdeck-roman-wrap">
  <label>Arabic (1–3999) <input type="text" id="romanArabic" inputmode="numeric" placeholder="e.g. 1994" /></label>
  <label>Roman <input type="text" id="romanRoman" placeholder="e.g. MCMXCIV" /></label>
</div>
<p id="romanError" class="refdeck-roman-error" hidden></p>

<style>
.refdeck-roman-wrap {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 0.7em;
  margin: 0.8em 0;
}
.refdeck-roman-wrap label {
  display: flex;
  flex-direction: column;
  gap: 0.3em;
  font-size: 0.85em;
  font-weight: 600;
  opacity: 0.85;
}
.refdeck-roman-wrap input {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-weight: 400;
  font-size: 1.1em;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
  text-transform: uppercase;
}
.refdeck-roman-wrap input.refdeck-roman-invalid {
  border-color: rgba(220, 60, 50, 0.7);
}
.refdeck-roman-error {
  color: #d1242f;
  font-size: 0.85em;
}
</style>

<script>
(function () {
  var arabicInput = document.getElementById("romanArabic");
  var romanInput = document.getElementById("romanRoman");
  var error = document.getElementById("romanError");

  var TABLE = [
    [1000, "M"], [900, "CM"], [500, "D"], [400, "CD"],
    [100, "C"], [90, "XC"], [50, "L"], [40, "XL"],
    [10, "X"], [9, "IX"], [5, "V"], [4, "IV"], [1, "I"]
  ];
  var VALUES = { I: 1, V: 5, X: 10, L: 50, C: 100, D: 500, M: 1000 };

  function toRoman(n) {
    var out = "";
    TABLE.forEach(function (pair) {
      while (n >= pair[0]) { out += pair[1]; n -= pair[0]; }
    });
    return out;
  }

  function fromRoman(str) {
    str = str.toUpperCase();
    if (!/^[IVXLCDM]+$/.test(str)) return null;
    var total = 0;
    for (var i = 0; i < str.length; i++) {
      var cur = VALUES[str[i]];
      var next = VALUES[str[i + 1]];
      if (next && cur < next) { total -= cur; } else { total += cur; }
    }
    // Round-trip check: canonical form must match exactly (rejects e.g. "IIII", "VV", "IC")
    if (toRoman(total) !== str) return null;
    return total;
  }

  function markInvalid(input, bad, msg) {
    input.classList.toggle("refdeck-roman-invalid", !!bad);
    if (bad) { error.textContent = msg; error.hidden = false; } else { error.hidden = true; }
  }

  arabicInput.addEventListener("input", function () {
    var raw = arabicInput.value.trim();
    if (raw === "") return;
    var n = Number(raw);
    if (!Number.isInteger(n) || n < 1 || n > 3999) {
      markInvalid(arabicInput, true, "Enter a whole number from 1 to 3999 (standard notation's practical ceiling).");
      return;
    }
    markInvalid(arabicInput, false);
    markInvalid(romanInput, false);
    romanInput.value = toRoman(n);
  });

  romanInput.addEventListener("input", function () {
    var raw = romanInput.value.trim();
    if (raw === "") return;
    var n = fromRoman(raw);
    if (n === null) {
      markInvalid(romanInput, true, "Not a valid (canonical) Roman numeral.");
      return;
    }
    markInvalid(romanInput, false);
    markInvalid(arabicInput, false);
    arabicInput.value = String(n);
  });

  arabicInput.value = "1994";
  romanInput.value = toRoman(1994);
})();
</script>

## Symbol values

| Symbol | I   | V   | X   | L   | C   | D   | M    |
| :----- | :-: | :-: | :-: | :-: | :-: | :-: | :--: |
| Value  | 1   | 5   | 10  | 50  | 100 | 500 | 1000 |

## Rules

- **Addition**: symbols of equal or decreasing value, left to right, sum together — `VI` = 5+1 = 6, `XII` = 10+1+1 = 12.
- **Subtractive notation**: a smaller symbol placed *before* a larger one is subtracted, not added — but only for specific pairs: `I` before `V` or `X` (`IV`=4, `IX`=9), `X` before `L` or `C` (`XL`=40, `XC`=90), `C` before `D` or `M` (`CD`=400, `CM`=900). A symbol can only be subtracted from the next two higher symbols, never repeated in a subtractive pair (`IL` for 49 is invalid — it's `XLIX`), and never stack (`IIX` for 8 is invalid — it's `VIII`).
- **No symbol repeats more than 3 times** in a row — `IIII` for 4 is non-canonical (Roman clock faces are a well-known deliberate exception); the subtractive form always exists instead.
- Symbols are written largest-to-smallest overall, e.g. `MCMXCIV` = `M` + `CM` + `XC` + `IV` = 1000 + 900 + 90 + 4 = 1994.

## Worked examples

| Roman       | Breakdown                                | Value |
| :---------- | :--------------------------------------- | ----: |
| `XIV`       | X + IV = 10 + 4                          | 14    |
| `XLII`      | XL + II = 40 + 2                         | 42    |
| `MCMXCIV`   | M + CM + XC + IV = 1000 + 900 + 90 + 4   | 1994  |
| `MMXXIV`    | MM + XX + IV = 2000 + 20 + 4             | 2024  |
| `MMMCMXCIX` | MMM + CM + XC + IX = 3000 + 900 + 90 + 9 | 3999  |

## Largest practical number

Standard notation tops out at **3999** (`MMMCMXCIX`) — a 4th `M` would make 4000, but writing that subtractively would need a symbol for 5000, which standard notation doesn't have, so the convention stops here.

Larger numbers historically used a **vinculum** (a bar over a numeral, multiplying it by 1000) or the enclosed/apostrophus forms (`ↀ`, `ↁ`). This is rare in modern use.
