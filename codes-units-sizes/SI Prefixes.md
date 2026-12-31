---
theme: default
version: 1.0
tags: [si-units, metric, reference]
---

# SI Prefixes

The full set of SI metric multiplier prefixes, quetta down to quecto, as powers of ten.

## Try it — where does a value land?

Type a value; the slider and highlighted prefix show which magnitude it falls in.

<div class="refdeck-si-wrap">
  <input type="text" id="siValue" inputmode="decimal" placeholder="e.g. 4700 or 0.000033" value="4700" />
  <input type="range" id="siSlider" min="-30" max="30" step="1" value="3" />
  <div id="siResult" class="refdeck-si-result"></div>
</div>
<div id="siScale" class="refdeck-si-scale"></div>

<style>
.refdeck-si-wrap {
  display: flex;
  flex-direction: column;
  gap: 0.6em;
  margin: 0.8em 0 0.4em;
}
.refdeck-si-wrap input[type="text"] {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-si-wrap input[type="range"] {
  width: 100%;
}
.refdeck-si-result {
  font-size: 0.95em;
}
.refdeck-si-result strong {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}
.refdeck-si-scale {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(58px, 1fr));
  gap: 3px;
  margin-bottom: 0.8em;
}
.refdeck-si-tick {
  text-align: center;
  padding: 0.3em 0.1em;
  border-radius: 4px;
  font-size: 0.72em;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.15);
}
.refdeck-si-tick.refdeck-si-active {
  background: rgba(59, 130, 246, 0.25);
  border-color: rgba(59, 130, 246, 0.6);
  font-weight: 700;
}
.refdeck-si-tick .refdeck-si-sym {
  display: block;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}
</style>

<script>
(function () {
  var PREFIXES = [
    [30, "quetta", "Q"], [27, "ronna", "R"], [24, "yotta", "Y"], [21, "zetta", "Z"],
    [18, "exa", "E"], [15, "peta", "P"], [12, "tera", "T"], [9, "giga", "G"],
    [6, "mega", "M"], [3, "kilo", "k"], [2, "hecto", "h"], [1, "deca", "da"],
    [0, "(none)", ""],
    [-1, "deci", "d"], [-2, "centi", "c"], [-3, "milli", "m"], [-6, "micro", "μ"],
    [-9, "nano", "n"], [-12, "pico", "p"], [-15, "femto", "f"], [-18, "atto", "a"],
    [-21, "zepto", "z"], [-24, "yocto", "y"], [-27, "ronto", "r"], [-30, "quecto", "q"]
  ];

  var valueInput = document.getElementById("siValue");
  var slider = document.getElementById("siSlider");
  var result = document.getElementById("siResult");
  var scale = document.getElementById("siScale");

  PREFIXES.slice().reverse().forEach(function (p) {
    var div = document.createElement("div");
    div.className = "refdeck-si-tick";
    div.dataset.exp = p[0];
    div.innerHTML = "<span class=\"refdeck-si-sym\">" + (p[2] || "—") + "</span>" + p[0];
    scale.appendChild(div);
  });

  function nearestPrefix(exp) {
    var best = PREFIXES[0];
    PREFIXES.forEach(function (p) {
      if (p[0] <= exp && p[0] > best[0]) best = p;
      if (best[0] > exp) best = p;
    });
    // pick the largest prefix exponent <= exp, falling back to the smallest available
    var candidates = PREFIXES.filter(function (p) { return p[0] <= exp; });
    return candidates.length ? candidates[0] : PREFIXES[PREFIXES.length - 1];
  }

  function highlight(exp) {
    Array.prototype.forEach.call(scale.children, function (el) {
      el.classList.toggle("refdeck-si-active", Number(el.dataset.exp) === exp);
    });
  }

  function update(exp, fromSlider) {
    var prefix = nearestPrefix(exp);
    result.innerHTML = "10<sup>" + exp + "</sup> falls in the <strong>" + prefix[1] +
      "</strong> (" + (prefix[2] || "no prefix") + ") range.";
    highlight(prefix[0]);
    if (!fromSlider) slider.value = String(exp);
  }

  valueInput.addEventListener("input", function () {
    var v = Number(valueInput.value);
    if (valueInput.value.trim() === "" || isNaN(v)) return;
    var exp = v === 0 ? 0 : Math.floor(Math.log10(Math.abs(v))); // log10(0) is -Infinity
    update(clampExp(exp), false);
  });

  slider.addEventListener("input", function () {
    update(Number(slider.value), true);
  });

  function clampExp(e) { return Math.max(-30, Math.min(30, e)); }

  update(3, false);
})();
</script>

## Full prefix table

| Prefix   | Symbol | Factor                                    | Power of ten | Adopted |
| :------- | :----: | :---------------------------------------- | :----------: | :------ |
| quetta   | Q      | 1,000,000,000,000,000,000,000,000,000,000 | 10³⁰         | 2022    |
| ronna    | R      | 1,000,000,000,000,000,000,000,000,000     | 10²⁷         | 2022    |
| yotta    | Y      | 1,000,000,000,000,000,000,000,000         | 10²⁴         | 1991    |
| zetta    | Z      | 1,000,000,000,000,000,000,000             | 10²¹         | 1991    |
| exa      | E      | 1,000,000,000,000,000,000                 | 10¹⁸         | 1975    |
| peta     | P      | 1,000,000,000,000,000                     | 10¹⁵         | 1975    |
| tera     | T      | 1,000,000,000,000                         | 10¹²         | 1960    |
| giga     | G      | 1,000,000,000                             | 10⁹          | 1960    |
| mega     | M      | 1,000,000                                 | 10⁶          | 1960    |
| kilo     | k      | 1,000                                     | 10³          | 1795    |
| hecto    | h      | 100                                       | 10²          | 1795    |
| deca     | da     | 10                                        | 10¹          | 1795    |
| *(none)* | —      | 1                                         | 10⁰          | —       |
| deci     | d      | 0.1                                       | 10⁻¹         | 1795    |
| centi    | c      | 0.01                                      | 10⁻²         | 1795    |
| milli    | m      | 0.001                                     | 10⁻³         | 1795    |
| micro    | μ      | 0.000001                                  | 10⁻⁶         | 1960    |
| nano     | n      | 0.000000001                               | 10⁻⁹         | 1960    |
| pico     | p      | 0.000000000001                            | 10⁻¹²        | 1960    |
| femto    | f      | 0.000000000000001                         | 10⁻¹⁵        | 1964    |
| atto     | a      | 0.000000000000000001                      | 10⁻¹⁸        | 1964    |
| zepto    | z      | 10⁻²¹                                     | 10⁻²¹        | 1991    |
| yocto    | y      | 10⁻²⁴                                     | 10⁻²⁴        | 1991    |
| ronto    | r      | 10⁻²⁷                                     | 10⁻²⁷        | 2022    |
| quecto   | q      | 10⁻³⁰                                     | 10⁻³⁰        | 2022    |

`hecto`/`deca` and `deci`/`centi` are the low-magnitude outliers — everything else steps by factors of 1000 (10³), but these four step by 10 or 100 instead (hence `centi`metre and `hecto`pascal, neither of which fits the ×1000 pattern the rest of the table follows).

## Notes

- `k` (kilo) is lowercase; `K` is not an SI symbol — a common source of `kg` vs `Kg` mistakes.
- `M` (mega) is uppercase specifically to distinguish it from `m` (milli) — case is significant throughout SI, not stylistic.
- Prefixes attach directly to a unit with no space or hyphen: `km`, `mg`, `GB` — never `k m` or `k-m`.
- These are decimal (base-10) multipliers. Computing's KB-vs-KiB ambiguity — where "kilo" has historically also meant ×1024 — is a completely separate story.
