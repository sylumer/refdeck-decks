---
theme: default
version: 1.0
tags: [css, colour, colour-space, reference]
---

# Colour Space Conversion

The mathematically-based relationship between RGB, HEX, HSL, and CMYK.

## Try it — edit any field, watch the rest update

<div class="refdeck-cs-wrap">
  <div id="csSwatch" class="refdeck-cs-swatch"></div>
  <div class="refdeck-cs-fields">
    <label>HEX <input type="text" id="csHex" placeholder="#3B82F6" /></label>
    <label>RGB <input type="text" id="csRgb" placeholder="59, 130, 246" /></label>
    <label>HSL <input type="text" id="csHsl" placeholder="217, 91%, 60%" /></label>
    <label>CMYK <input type="text" id="csCmyk" placeholder="76, 47, 0, 4" /></label>
  </div>
</div>
<p id="csError" class="refdeck-cs-error" hidden></p>

<style>
.refdeck-cs-wrap {
  display: flex;
  gap: 1em;
  align-items: stretch;
  margin: 0.8em 0;
  flex-wrap: wrap;
}
.refdeck-cs-swatch {
  width: 96px;
  height: 96px;
  flex-shrink: 0;
  border-radius: 8px;
  border: 1px solid rgba(127, 127, 127, 0.3);
  background: #3b82f6;
}
.refdeck-cs-fields {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 0.6em;
  flex: 1;
  min-width: 260px;
}
.refdeck-cs-fields label {
  display: flex;
  flex-direction: column;
  gap: 0.3em;
  font-size: 0.85em;
  font-weight: 600;
  opacity: 0.85;
}
.refdeck-cs-fields input {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-weight: 400;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-cs-fields input.refdeck-cs-invalid {
  border-color: rgba(220, 60, 50, 0.7);
}
.refdeck-cs-error {
  color: #d1242f;
  font-size: 0.85em;
}
</style>

<script>
(function () {
  var hexInput = document.getElementById("csHex");
  var rgbInput = document.getElementById("csRgb");
  var hslInput = document.getElementById("csHsl");
  var cmykInput = document.getElementById("csCmyk");
  var swatch = document.getElementById("csSwatch");
  var error = document.getElementById("csError");

  function clamp(v, lo, hi) { return Math.min(hi, Math.max(lo, v)); }

  function rgbToHex(r, g, b) {
    function h(n) { return clamp(Math.round(n), 0, 255).toString(16).padStart(2, "0").toUpperCase(); }
    return "#" + h(r) + h(g) + h(b);
  }

  function hexToRgb(hex) {
    hex = hex.trim().replace(/^#/, "");
    if (hex.length === 3) hex = hex.split("").map(function (c) { return c + c; }).join("");
    if (!/^[0-9A-Fa-f]{6}$/.test(hex)) return null;
    return [parseInt(hex.slice(0, 2), 16), parseInt(hex.slice(2, 4), 16), parseInt(hex.slice(4, 6), 16)];
  }

  function rgbToHsl(r, g, b) {
    r /= 255; g /= 255; b /= 255;
    var max = Math.max(r, g, b), min = Math.min(r, g, b);
    var l = (max + min) / 2, h = 0, s = 0;
    var delta = max - min;
    if (delta !== 0) {
      s = delta / (1 - Math.abs(2 * l - 1));
      if (max === r) h = 60 * (((g - b) / delta) % 6);
      else if (max === g) h = 60 * ((b - r) / delta + 2);
      else h = 60 * ((r - g) / delta + 4);
      if (h < 0) h += 360;
    }
    return [Math.round(h), Math.round(s * 100), Math.round(l * 100)];
  }

  function hslToRgb(h, s, l) {
    s /= 100; l /= 100;
    var c = (1 - Math.abs(2 * l - 1)) * s;
    var x = c * (1 - Math.abs((h / 60) % 2 - 1));
    var m = l - c / 2;
    var rp, gp, bp;
    if (h < 60) { rp = c; gp = x; bp = 0; }
    else if (h < 120) { rp = x; gp = c; bp = 0; }
    else if (h < 180) { rp = 0; gp = c; bp = x; }
    else if (h < 240) { rp = 0; gp = x; bp = c; }
    else if (h < 300) { rp = x; gp = 0; bp = c; }
    else { rp = c; gp = 0; bp = x; }
    return [Math.round((rp + m) * 255), Math.round((gp + m) * 255), Math.round((bp + m) * 255)];
  }

  function rgbToCmyk(r, g, b) {
    r /= 255; g /= 255; b /= 255;
    var k = 1 - Math.max(r, g, b);
    if (k === 1) return [0, 0, 0, 100];
    var c = (1 - r - k) / (1 - k);
    var m = (1 - g - k) / (1 - k);
    var y = (1 - b - k) / (1 - k);
    return [Math.round(c * 100), Math.round(m * 100), Math.round(y * 100), Math.round(k * 100)];
  }

  function cmykToRgb(c, m, y, k) {
    c /= 100; m /= 100; y /= 100; k /= 100;
    return [
      Math.round(255 * (1 - c) * (1 - k)),
      Math.round(255 * (1 - m) * (1 - k)),
      Math.round(255 * (1 - y) * (1 - k))
    ];
  }

  function parseTriple(str, maxes) {
    var parts = str.split(/[,\s%]+/).filter(Boolean).map(Number);
    if (parts.length !== maxes.length || parts.some(isNaN)) return null;
    for (var i = 0; i < parts.length; i++) {
      if (parts[i] < 0 || parts[i] > maxes[i]) return null;
    }
    return parts;
  }

  function markInvalid(input, bad) {
    input.classList.toggle("refdeck-cs-invalid", !!bad);
  }

  function updateFrom(source, rgb) {
    error.hidden = true;
    [hexInput, rgbInput, hslInput, cmykInput].forEach(function (i) { markInvalid(i, false); });
    swatch.style.background = rgbToHex.apply(null, rgb);
    if (source !== hexInput) hexInput.value = rgbToHex.apply(null, rgb);
    if (source !== rgbInput) rgbInput.value = rgb.map(Math.round).join(", ");
    if (source !== hslInput) hslInput.value = rgbToHsl.apply(null, rgb).map(function (v, i) { return i === 0 ? v : v + "%"; }).join(", ");
    if (source !== cmykInput) cmykInput.value = rgbToCmyk.apply(null, rgb).join(", ");
  }

  hexInput.addEventListener("input", function () {
    var rgb = hexToRgb(hexInput.value);
    if (!rgb) { markInvalid(hexInput, true); error.textContent = "Not a valid hex colour (#RGB or #RRGGBB)."; error.hidden = false; return; }
    updateFrom(hexInput, rgb);
  });

  rgbInput.addEventListener("input", function () {
    var parts = parseTriple(rgbInput.value, [255, 255, 255]);
    if (!parts) { markInvalid(rgbInput, true); error.textContent = "RGB needs three numbers 0-255, e.g. 59, 130, 246."; error.hidden = false; return; }
    updateFrom(rgbInput, parts);
  });

  hslInput.addEventListener("input", function () {
    var parts = parseTriple(hslInput.value, [360, 100, 100]);
    if (!parts) { markInvalid(hslInput, true); error.textContent = "HSL needs hue 0-360, saturation/lightness 0-100%."; error.hidden = false; return; }
    updateFrom(hslInput, hslToRgb.apply(null, parts));
  });

  cmykInput.addEventListener("input", function () {
    var parts = parseTriple(cmykInput.value, [100, 100, 100, 100]);
    if (!parts) { markInvalid(cmykInput, true); error.textContent = "CMYK needs four percentages 0-100."; error.hidden = false; return; }
    updateFrom(cmykInput, cmykToRgb.apply(null, parts));
  });

  updateFrom(null, [59, 130, 246]);
})();
</script>

## RGB ↔ HEX

Purely a base conversion — each of R, G, B (0–255) becomes a 2-digit hex pair:

```
rgb(59, 130, 246)  →  3B  82  F6  →  #3B82F6
```

## RGB → HSL

With r, g, b normalised to 0–1, `max`/`min` of the three, and `Δ = max − min`:

```
L = (max + min) / 2

S = 0                          if Δ = 0
S = Δ / (1 − |2L − 1|)          otherwise

H = 60° × (((g − b) / Δ) mod 6)    if max = r
H = 60° × ((b − r) / Δ + 2)        if max = g
H = 60° × ((r − g) / Δ + 4)        if max = b
```

Hue is an angle on a colour wheel (0–360°); saturation and lightness are percentages.

## HSL → RGB

The reverse uses a "chroma" `C`, an intermediate `X`, and an offset `m` to re-add lightness:

```
C = (1 − |2L − 1|) × S
X = C × (1 − |(H / 60°) mod 2 − 1|)
m = L − C / 2
```

Then `(R', G', B')` before adding `m` back depends on which 60° segment `H` falls in (`0–60→(C,X,0)`, `60–120→(X,C,0)`, `120–180→(0,C,X)`, `180–240→(0,X,C)`, `240–300→(X,0,C)`, `300–360→(C,0,X)`); final RGB is `(R'+m, G'+m, B'+m) × 255`.

## RGB ↔ CMYK

CMYK is print-oriented: cyan/magenta/yellow ink plus black (K) added separately, because mixing C+M+Y alone only gets you to a muddy dark brown, not true black.

```
K = 1 − max(R, G, B)
C = (1 − R − K) / (1 − K)
M = (1 − G − K) / (1 − K)
Y = (1 − B − K) / (1 − K)
```

(with R, G, B normalised to 0–1; if `K = 1`, i.e. pure black, set `C = M = Y = 0` to avoid dividing by zero.) The reverse:

```
R = 255 × (1 − C) × (1 − K)
G = 255 × (1 − M) × (1 − K)
B = 255 × (1 − Y) × (1 − K)
```

CMYK→RGB→CMYK round-trips are lossy in practice (device-dependent ink/gamut differences) — this formula is the idealised "naive" conversion, not what a colour-managed print pipeline actually uses.
