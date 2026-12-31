---
theme: default
version: 1.0
tags: [photography, exposure, camera, reference]
---

# Exposure Triangle

Aperture, shutter speed, and ISO all control how much light reaches the sensor — and each one also has a side effect (depth of field, motion blur, noise). "Correct" exposure isn't one setting, it's any combination that lands on the same total.

## Try it: three sliders, one exposure

Each slider moves in full stops. Moving one slider by a stop and another the opposite way by the same amount leaves total exposure unchanged — that's reciprocity, the whole point of the triangle. The swatch, marker and stop counter track the net effect from the starting position. The shades are a guide, not a simulation: they cover every stop the sliders can reach, from -8 to +18, where a real photo would clip to black or white much sooner.

<div id="etWrap" class="refdeck-et-wrap">
  <div class="refdeck-et-controls">
    <div class="refdeck-et-sliders">
      <div class="refdeck-et-row">
        <label for="etAperture">Aperture: <span id="etApertureVal">f/8</span></label>
        <input type="range" id="etAperture" min="0" max="8" value="5" step="1">
      </div>
      <div class="refdeck-et-row">
        <label for="etShutter">Shutter: <span id="etShutterVal">1/125s</span></label>
        <input type="range" id="etShutter" min="0" max="12" value="7" step="1">
      </div>
      <div class="refdeck-et-row">
        <label for="etIso">ISO: <span id="etIsoVal">100</span></label>
        <input type="range" id="etIso" min="0" max="6" value="0" step="1">
      </div>
    </div>
    <div id="etSwatch" class="refdeck-et-swatch" aria-hidden="true"></div>
  </div>
  <div class="refdeck-et-result">
    <div class="refdeck-et-scale" aria-hidden="true">
      <div id="etMarker" class="refdeck-et-marker"></div>
      <div id="etShades" class="refdeck-et-shades"></div>
    </div>
    <div id="etStops" class="refdeck-et-stops">Net: 0 stops (matches starting exposure)</div>
  </div>
</div>

<style>
.refdeck-et-wrap { max-width: 480px; margin: 0.5em 0; }
.refdeck-et-controls { display: flex; align-items: center; gap: 1em; }
.refdeck-et-sliders { flex: 1; min-width: 0; }
.refdeck-et-swatch {
  flex: 0 0 72px; height: 72px;
  border: 1px solid rgba(127, 127, 127, 0.4);
  border-radius: 8px;
  transition: background-color 0.1s ease;
}
.refdeck-et-row { display: flex; align-items: center; gap: 0.6em; margin: 0.5em 0; }
.refdeck-et-row label { flex: 0 0 150px; font-size: 0.9em; }
.refdeck-et-row input[type="range"] { flex: 1; min-width: 0; }
.refdeck-et-result { margin-top: 0.8em; }
.refdeck-et-scale { position: relative; padding-top: 12px; }
.refdeck-et-marker {
  position: absolute; top: 0;
  border: 7px solid transparent;
  border-top: 9px solid currentColor;
  border-bottom: 0;
  transform: translateX(-50%);
  transition: left 0.1s ease;
}
.refdeck-et-shades {
  display: flex; height: 32px; overflow: hidden;
  border: 1px solid rgba(127, 127, 127, 0.4);
  border-radius: 4px;
}
.refdeck-et-shades div { flex: 1; }
.refdeck-et-stops { margin-top: 0.4em; font-size: 0.9em; }
</style>

<script>
(function () {
  var apertures = ["f/1.4", "f/2", "f/2.8", "f/4", "f/5.6", "f/8", "f/11", "f/16", "f/22"];
  var shutters = ["1s", "1/2s", "1/4s", "1/8s", "1/15s", "1/30s", "1/60s", "1/125s", "1/250s", "1/500s", "1/1000s", "1/2000s", "1/4000s"];
  var isos = ["100", "200", "400", "800", "1600", "3200", "6400"];
  var defaultA = 5, defaultS = 7, defaultI = 0;

  var aEl = document.getElementById("etAperture"), sEl = document.getElementById("etShutter"), iEl = document.getElementById("etIso");
  var aVal = document.getElementById("etApertureVal"), sVal = document.getElementById("etShutterVal"), iVal = document.getElementById("etIsoVal");
  var swatch = document.getElementById("etSwatch"), marker = document.getElementById("etMarker"), shades = document.getElementById("etShades"), stopsEl = document.getElementById("etStops");

  // One shade per net stop the sliders can reach, black to white, with 0 at mid-grey.
  var minStops = -8, maxStops = 18, count = maxStops - minStops + 1;
  for (var n = minStops; n <= maxStops; n++) {
    var shade = document.createElement("div");
    var lightness = 50 + n * 50 / (n < 0 ? -minStops : maxStops);
    shade.style.backgroundColor = "hsl(0, 0%, " + lightness.toFixed(1) + "%)";
    shades.appendChild(shade);
  }

  function update() {
    var ai = parseInt(aEl.value, 10), si = parseInt(sEl.value, 10), ii = parseInt(iEl.value, 10);
    aVal.textContent = apertures[ai];
    sVal.textContent = shutters[si];
    iVal.textContent = isos[ii];
    // Narrower aperture (+index) and faster shutter (+index) each cost 1 stop of light;
    // higher ISO (+index) gains 1 stop of sensitivity.
    var netStops = -(ai - defaultA) - (si - defaultS) + (ii - defaultI);
    marker.style.left = ((netStops - minStops + 0.5) / count * 100) + "%";
    swatch.style.backgroundColor = shades.children[netStops - minStops].style.backgroundColor;
    var label = netStops === 0 ? "Net: 0 stops (matches starting exposure)" :
      "Net: " + (netStops > 0 ? "+" : "") + netStops + " stop" + (Math.abs(netStops) === 1 ? "" : "s") +
      (netStops > 0 ? " brighter" : " darker") + " than the starting exposure";
    stopsEl.textContent = label;
  }

  [aEl, sEl, iEl].forEach(function (el) { el.addEventListener("input", update); });
  update();
})();
</script>

## Aperture (f-stop) — controls depth of field

Lower f-number = wider opening = more light + shallower depth of field (blurrier background). Each full stop below halves or doubles the light versus its neighbour.

`f/1.4 → f/2 → f/2.8 → f/4 → f/5.6 → f/8 → f/11 → f/16 → f/22`

Wide (f/1.4–f/2.8): portraits, low light, subject isolation. Narrow (f/11–f/22): landscapes, group shots, anything needing everything in focus.

## Shutter speed — controls motion blur

Full-stop shutter speeds, each one double the light of the next-faster value:

`1s → 1/2 → 1/4 → 1/8 → 1/15 → 1/30 → 1/60 → 1/125 → 1/250 → 1/500 → 1/1000 → 1/2000 → 1/4000`

Fast (1/500 and up): freezes motion — sports, wildlife. Slow (1/30 and under, usually on a tripod): intentional blur — light trails, waterfalls, panning shots. 1/60s is the rough hand-holding cutoff for a normal lens without stabilisation.

## ISO — controls sensitivity (and noise)

Doubling ISO doubles sensor sensitivity — one stop brighter for the same aperture and shutter, at the cost of more visible noise/grain:

`100 → 200 → 400 → 800 → 1600 → 3200 → 6400`

Keep ISO as low as the light allows; raise it only once aperture and shutter are already set where the shot needs them.

## Equivalent exposure examples

All four rows below let in the *same* total light — each step down trades one full stop of aperture for one full stop of shutter speed, ISO held constant:

| Aperture | Shutter | ISO | Effect                                |
| :------- | :------ | :-- | :------------------------------------ |
| f/2.8    | 1/1000s | 400 | Shallow depth of field, frozen motion |
| f/4      | 1/500s  | 400 | —                                     |
| f/5.6    | 1/250s  | 400 | —                                     |
| f/8      | 1/125s  | 400 | Deeper focus, more motion blur risk   |

Same idea trading ISO against shutter, aperture held at f/4:

| Aperture | Shutter | ISO | Effect                                    |
| :------- | :------ | :-- | :---------------------------------------- |
| f/4      | 1/60s   | 100 | Cleanest image, needs steady hands/tripod |
| f/4      | 1/125s  | 200 | —                                         |
| f/4      | 1/250s  | 400 | —                                         |
| f/4      | 1/500s  | 800 | Freezes more motion, more visible noise   |
