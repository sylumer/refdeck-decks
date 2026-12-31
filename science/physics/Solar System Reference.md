---
theme: default
version: 1.0
tags: [astronomy, space, planets, science, reference]
plugins: [com.thoughtasylum.math]
---

# Solar System Reference

The eight planets to scale against each other, their orbital data, and how astronomers measure brightness.

## Relative sizes

Click a planet for its data. Radii below are true to each other (Jupiter really is about 11× Earth's diameter) but not to the distance scale further down — nothing fits on one screen at a consistent scale across both size and distance.

<div id="ssPreview" class="refdeck-ss-preview" aria-live="polite">
  <div id="ssPreviewName" class="refdeck-ss-preview-name">Click a planet</div>
  <div id="ssPreviewGrid" class="refdeck-ss-preview-grid">&nbsp;</div>
</div>

<div id="ssRow" class="refdeck-ss-row" role="list"></div>

<style>
[data-planet="Mercury"] { --planet: #9a948d; }
[data-planet="Venus"] { --planet: #dcc594; }
[data-planet="Earth"] { --planet: #6397b8; }
[data-planet="Mars"] { --planet: #bd7a60; }
[data-planet="Jupiter"] { --planet: #c29c80; }
[data-planet="Saturn"] { --planet: #c9ae6e; }
[data-planet="Uranus"] { --planet: #9ac6c8; }
[data-planet="Neptune"] { --planet: #6b7ab0; }
.refdeck-ss-row {
  display: flex;
  align-items: flex-end;
  gap: 0.6em;
  overflow-x: auto;
  padding: 1.2em 0.4em 0.6em;
}
.refdeck-ss-planet {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4em;
  flex-shrink: 0;
  cursor: pointer;
  background: none;
  border: none;
  font: inherit;
  color: inherit;
  padding: 0;
}
.refdeck-ss-dot {
  box-sizing: border-box;
  border-radius: 50%;
  background: var(--planet);
  opacity: 0.8;
  border: 1px solid rgba(127, 127, 127, 0.5);
  transition: opacity 0.1s ease, transform 0.1s ease;
}
.refdeck-ss-planet:hover .refdeck-ss-dot,
.refdeck-ss-planet.is-active .refdeck-ss-dot {
  opacity: 1;
  transform: scale(1.05);
}
.refdeck-ss-label { font-size: 0.75em; opacity: 0.85; }
.refdeck-ss-preview {
  margin: 0.5em 0 0.75em;
  padding: 0.6em 0.8em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  min-height: 66px;
}
.refdeck-ss-preview-name { font-weight: 600; margin-bottom: 0.3em; }
.refdeck-ss-preview-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 0.2em 1em;
  font-size: 0.85em;
  opacity: 0.9;
}
</style>

<script>
(function () {
  var data = [
    { name: "Mercury", diaKm: 4879, distAu: 0.39, period: "88 days", moons: 0 },
    { name: "Venus", diaKm: 12104, distAu: 0.72, period: "224.7 days", moons: 0 },
    { name: "Earth", diaKm: 12742, distAu: 1.00, period: "365.25 days", moons: 1 },
    { name: "Mars", diaKm: 6779, distAu: 1.52, period: "687 days", moons: 2 },
    { name: "Jupiter", diaKm: 139820, distAu: 5.20, period: "11.86 years", moons: 115 },
    { name: "Saturn", diaKm: 116460, distAu: 9.58, period: "29.4 years", moons: 293 },
    { name: "Uranus", diaKm: 50724, distAu: 19.2, period: "84.0 years", moons: 29 },
    { name: "Neptune", diaKm: 49244, distAu: 30.1, period: "164.8 years", moons: 16 }
  ];
  var maxDia = Math.max.apply(null, data.map(function (p) { return p.diaKm; }));
  var maxPx = 140;
  var row = document.getElementById("ssRow");
  var name = document.getElementById("ssPreviewName");
  var grid = document.getElementById("ssPreviewGrid");

  function show(p, btn) {
    Array.prototype.forEach.call(row.children, function (c) {
      c.classList.remove("is-active");
    });
    btn.classList.add("is-active");
    name.textContent = p.name;
    grid.innerHTML =
      "<div>Diameter: " + p.diaKm.toLocaleString() + " km</div>" +
      "<div>Distance from Sun: " + p.distAu + " AU</div>" +
      "<div>Orbital period: " + p.period + "</div>" +
      "<div>Moons: " + p.moons + "</div>";
  }

  data.forEach(function (p) {
    var px = (p.diaKm / maxDia) * maxPx;
    var btn = document.createElement("button");
    btn.type = "button";
    btn.className = "refdeck-ss-planet";
    btn.setAttribute("role", "listitem");
    var dot = document.createElement("div");
    dot.className = "refdeck-ss-dot";
    dot.dataset.planet = p.name;
    dot.style.width = px + "px";
    dot.style.height = px + "px";
    var label = document.createElement("div");
    label.className = "refdeck-ss-label";
    label.textContent = p.name;
    btn.appendChild(dot);
    btn.appendChild(label);
    btn.addEventListener("click", function () { show(p, btn); });
    row.appendChild(btn);
  });

  show(data[2], row.children[2]);
})();
</script>

## Planetary data

| Planet  | Distance from Sun (AU) | Distance (million km) | Diameter (km) | Orbital period | Moons |
| :------ | ---------------------: | --------------------: | ------------: | :------------- | ----: |
| Mercury | 0.39                   | 57.9                  | 4,879         | 88 days        | 0     |
| Venus   | 0.72                   | 108.2                 | 12,104        | 224.7 days     | 0     |
| Earth   | 1.00                   | 149.6                 | 12,742        | 365.25 days    | 1     |
| Mars    | 1.52                   | 227.9                 | 6,779         | 687 days       | 2     |
| Jupiter | 5.20                   | 778.5                 | 139,820       | 11.86 years    | 115   |
| Saturn  | 9.58                   | 1,434                 | 116,460       | 29.4 years     | 293   |
| Uranus  | 19.2                   | 2,871                 | 50,724        | 84.0 years     | 29    |
| Neptune | 30.1                   | 4,495                 | 49,244        | 164.8 years    | 16    |

1 AU (astronomical unit) = mean Earth–Sun distance ≈ 149.6 million km. Planetary data and moon counts were set in December 2026; moon counts are from [NASA/JPL](https://ssd.jpl.nasa.gov/sats/discovery.html). They keep growing as small, distant moons are confirmed.

## Apparent vs. absolute magnitude

Astronomers measure brightness on a **magnitude** scale that runs backwards: lower (more negative) numbers are brighter, and each step of 5 is a factor of exactly 100× in brightness (so one step ≈ 2.512× — the fifth root of 100).

- **Apparent magnitude** — how bright an object looks *from Earth*. Depends on both true luminosity and distance. The Sun (−26.7), full Moon (−12.7), Venus at its brightest (−4.9), and the faintest stars visible to the naked eye in a dark sky (≈ +6) are all on this scale.
- **Absolute magnitude** — how bright an object *actually is*, defined as the apparent magnitude it would have viewed from exactly 10 parsecs (≈ 32.6 light-years) away. This is the scale for comparing true stellar brightness independent of how far away something happens to be.

| Object                            | Apparent magnitude | Note                                                |
| :-------------------------------- | -----------------: | :-------------------------------------------------- |
| Sun                               | −26.7              | From Earth; its absolute magnitude is a modest +4.8 |
| Full Moon                         | −12.7              | Reflected sunlight only                             |
| Venus (brightest)                 | −4.9               | Brightest planet, never far from the Sun in the sky |
| Sirius (brightest star)           | −1.5               | Brightest star in the night sky                     |
| Naked-eye limit (dark sky)        | ≈ +6               | Roughly the faintest most people can see unaided    |
| Faintest seen by large telescopes | ≈ +30              | —                                                   |

## Distance, scaled

Squeezing 30 AU onto one bar means using a scale that isn't linear — this uses each planet's {math inline="true"}\log_{10}{/math} distance so the inner planets don't collapse into a single point next to Neptune.

<div class="refdeck-ss-distbar">
  <svg viewBox="0 0 620 60" xmlns="http://www.w3.org/2000/svg">
    <line x1="10" y1="40" x2="610" y2="40" stroke="currentColor" stroke-opacity="0.3"/>
  </svg>
</div>

<style>
.refdeck-ss-distbar svg { width: 100%; height: auto; }
.refdeck-ss-distbar circle { fill: var(--planet); }
</style>

<script>
(function () {
  var d = [
    { n: "Mercury", au: 0.39 }, { n: "Venus", au: 0.72 }, { n: "Earth", au: 1.0 },
    { n: "Mars", au: 1.52 }, { n: "Jupiter", au: 5.2 }, { n: "Saturn", au: 9.58 },
    { n: "Uranus", au: 19.2 }, { n: "Neptune", au: 30.1 }
  ];
  var svg = document.querySelector(".refdeck-ss-distbar svg");
  var logMin = Math.log10(0.39), logMax = Math.log10(30.1);
  d.forEach(function (p) {
    var frac = (Math.log10(p.au) - logMin) / (logMax - logMin);
    var x = 20 + frac * 580;
    var ns = "http://www.w3.org/2000/svg";
    var c = document.createElementNS(ns, "circle");
    c.setAttribute("cx", x); c.setAttribute("cy", 40); c.setAttribute("r", 5);
    c.setAttribute("data-planet", p.n);
    svg.appendChild(c);
    var t = document.createElementNS(ns, "text");
    t.setAttribute("x", x); t.setAttribute("y", 25);
    t.setAttribute("font-size", "10"); t.setAttribute("text-anchor", "middle");
    t.setAttribute("fill", "currentColor");
    t.textContent = p.n;
    svg.appendChild(t);
  });
})();
</script>
