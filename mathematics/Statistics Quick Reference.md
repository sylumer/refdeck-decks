---
theme: default
version: 1.0
tags: [mathematics, statistics, probability, reference]
plugins: [com.thoughtasylum.math]
---

# Statistics Quick Reference

## Measures of central tendency

| Measure | Definition                                                                                                      | Best for                                     |
| :------ | :-------------------------------------------------------------------------------------------------------------- | :------------------------------------------- |
| Mean    | {math}\bar{x} = \dfrac{1}{n}\sum_{i=1}^{n} x_i{/math}                                                           | Symmetric data with no extreme outliers      |
| Median  | The middle value when data is sorted (average of the two middle values if {math inline="true"}n{/math} is even) | Skewed data, or data with outliers           |
| Mode    | The most frequently occurring value                                                                             | Categorical data, or spotting multiple peaks |

Example: for `{2, 3, 3, 5, 9}` — mean = 4.4, median = 3, mode = 3. The single outlier (9) pulls the mean up but barely moves the median, which is why median household income (say) is reported more often than mean.

## Measures of spread

{math}\text{Variance: } \sigma^2 = \frac{1}{n}\sum_{i=1}^n (x_i - \bar{x})^2 \qquad \text{Standard deviation: } \sigma = \sqrt{\sigma^2}{/math}

Standard deviation is in the same units as the original data (variance is in squared units), which is why it's the more commonly quoted figure. Dividing by `n − 1` instead of `n` gives the *sample* variance/standard deviation — the standard correction (Bessel's correction) when working from a sample rather than an entire population, which is what most calculator/spreadsheet `STDEV` functions compute by default.

## The normal distribution

Adjust mean and standard deviation and watch the bell curve respond — shifting left/right with the mean, widening/narrowing with the standard deviation.

<div id="ndWrap" class="refdeck-nd-wrap">
  <svg id="ndSvg" viewBox="0 0 480 220" xmlns="http://www.w3.org/2000/svg"></svg>
  <div class="refdeck-nd-row">
    <label for="ndMean">Mean (μ): <span id="ndMeanVal">0</span></label>
    <input type="range" id="ndMean" min="-3" max="3" value="0" step="0.5">
  </div>
  <div class="refdeck-nd-row">
    <label for="ndSd">Std. dev. (σ): <span id="ndSdVal">1</span></label>
    <input type="range" id="ndSd" min="0.5" max="2.5" value="1" step="0.25">
  </div>
</div>

<style>
.refdeck-nd-wrap { max-width: 480px; margin: 0.5em 0; }
.refdeck-nd-wrap svg { width: 100%; height: auto; }
.refdeck-nd-row { display: flex; align-items: center; gap: 0.6em; margin: 0.4em 0; }
.refdeck-nd-row label { flex: 0 0 130px; font-size: 0.85em; }
.refdeck-nd-row input[type="range"] { flex: 1; }
.refdeck-nd-curve { fill: none; stroke: currentColor; stroke-width: 2; }
.refdeck-nd-band { fill: rgba(127, 127, 127, 0.18); }
.refdeck-nd-axis { stroke: currentColor; stroke-opacity: 0.3; }
.refdeck-nd-tick { font-size: 9px; fill: currentColor; opacity: 0.7; text-anchor: middle; }
</style>

<script>
(function () {
  var svg = document.getElementById("ndSvg");
  var ns = "http://www.w3.org/2000/svg";
  var meanEl = document.getElementById("ndMean"), sdEl = document.getElementById("ndSd");
  var meanVal = document.getElementById("ndMeanVal"), sdVal = document.getElementById("ndSdVal");
  var W = 480, H = 220, padB = 30, padT = 10;
  var xMin = -6, xMax = 6;

  function xToPx(x) { return ((x - xMin) / (xMax - xMin)) * W; }
  function pdf(x, mu, sigma) {
    return (1 / (sigma * Math.sqrt(2 * Math.PI))) * Math.exp(-0.5 * Math.pow((x - mu) / sigma, 2));
  }

  function draw() {
    var mu = parseFloat(meanEl.value), sigma = parseFloat(sdEl.value);
    meanVal.textContent = mu; sdVal.textContent = sigma;
    while (svg.firstChild) svg.removeChild(svg.firstChild);

    var axis = document.createElementNS(ns, "line");
    axis.setAttribute("x1", 0); axis.setAttribute("y1", H - padB);
    axis.setAttribute("x2", W); axis.setAttribute("y2", H - padB);
    axis.setAttribute("class", "refdeck-nd-axis");
    svg.appendChild(axis);

    for (var t = xMin; t <= xMax; t++) {
      var tx = xToPx(t);
      var tick = document.createElementNS(ns, "text");
      tick.setAttribute("x", tx); tick.setAttribute("y", H - 10);
      tick.setAttribute("class", "refdeck-nd-tick");
      tick.textContent = t;
      svg.appendChild(tick);
    }

    var maxY = pdf(mu, mu, sigma);
    var scaleY = (H - padB - padT) / maxY;
    function yToPx(y) { return (H - padB) - y * scaleY; }

    var pathD = "";
    for (var i = 0; i <= 200; i++) {
      var x = xMin + (i / 200) * (xMax - xMin);
      var y = pdf(x, mu, sigma);
      pathD += (i === 0 ? "M" : "L") + xToPx(x) + "," + yToPx(y) + " ";
    }
    var path = document.createElementNS(ns, "path");
    path.setAttribute("d", pathD);
    path.setAttribute("class", "refdeck-nd-curve");
    svg.appendChild(path);

    // Shade +/-1 sigma band (~68% of the area).
    var bandD = "M" + xToPx(mu - sigma) + "," + (H - padB) + " ";
    for (var j = 0; j <= 40; j++) {
      var x2 = (mu - sigma) + (j / 40) * (2 * sigma);
      bandD += "L" + xToPx(x2) + "," + yToPx(pdf(x2, mu, sigma)) + " ";
    }
    bandD += "L" + xToPx(mu + sigma) + "," + (H - padB) + " Z";
    var band = document.createElementNS(ns, "path");
    band.setAttribute("d", bandD);
    band.setAttribute("class", "refdeck-nd-band");
    svg.insertBefore(band, path);
  }

  [meanEl, sdEl].forEach(function (el) { el.addEventListener("input", draw); });
  draw();
})();
</script>

The shaded band is `μ ± σ` — for any normal distribution it always covers about 68% of the data, regardless of where you set the sliders. This is the **68-95-99.7 rule**:

| Range    | % of data |
| :------- | :-------- |
| `μ ± 1σ` | ≈ 68%     |
| `μ ± 2σ` | ≈ 95%     |
| `μ ± 3σ` | ≈ 99.7%   |

## Basic probability notation

| Notation              | Meaning                                                                |
| :-------------------- | :--------------------------------------------------------------------- |
| `P(A)`                | Probability of event `A`, always `0 ≤ P(A) ≤ 1`                        |
| `P(Aᶜ)` or `P(not A)` | `1 − P(A)`                                                             |
| `P(A ∩ B)`            | Probability of **both** `A` and `B` (intersection)                     |
| `P(A ∪ B)`            | Probability of **either** `A` or `B` (union): `P(A) + P(B) − P(A ∩ B)` |
| `P(A ∣ B)`            | Conditional: probability of `A` **given** `B` has occurred             |
| Independent events    | `P(A ∩ B) = P(A) × P(B)`                                               |

{math}\text{Bayes' theorem: } P(A \mid B) = \frac{P(B \mid A)\, P(A)}{P(B)}{/math}

## Z-scores

A z-score standardises a value to "how many standard deviations from the mean":

{math}z = \frac{x - \mu}{\sigma}{/math}

`z = 0` is exactly average; `|z| > 2` is unusual (outside the ~95% band above); `|z| > 3` is rare (outside ~99.7%).
