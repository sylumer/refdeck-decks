---
theme: default
version: 1.0
tags: [physics, spectrum, reference]
---

# The Electromagnetic Spectrum

The full range, radio through gamma rays. Frequency and wavelength are related by `c = fλ` (speed of light = frequency × wavelength), and photon energy by `E = hf` (Planck's constant × frequency) — as frequency goes up, wavelength shrinks and photon energy rises, across every row below.

## Visual overview

Log-scale wavelength axis (each step is ×10 the previous) — the visible band really is that narrow sliver in the middle, zoomed in below to show the ROYGBIV detail a 13px-wide strip can't:

<svg viewBox="0 0 980 215" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:900px;font-family:-apple-system,sans-serif;">
  <g stroke="#0002" stroke-width="1">
    <rect x="50"  y="60" width="96"  height="40" fill="#b23a9c"/>
    <rect x="146" y="60" width="144" height="40" fill="#7d4fc9"/>
    <rect x="290" y="60" width="75.8" height="40" fill="#6a5acd"/>
    <rect x="365.8" y="60" width="13" height="40" fill="url(#rainbow)"/>
    <rect x="378.8" y="60" width="151.2" height="40" fill="#c94f4f"/>
    <rect x="530" y="60" width="144" height="40" fill="#3a8fc9"/>
    <rect x="674" y="60" width="240" height="40" fill="#3ac97e"/>
  </g>
  <defs>
    <linearGradient id="rainbow" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#8b00ff"/><stop offset="6.25%" stop-color="#8b00ff"/>
      <stop offset="17.2%" stop-color="#4b0082"/><stop offset="28.9%" stop-color="#2e6fdb"/>
      <stop offset="47.7%" stop-color="#2eb84a"/><stop offset="62.5%" stop-color="#e8e12e"/>
      <stop offset="70.3%" stop-color="#ff8c1a"/><stop offset="87.5%" stop-color="#e0201f"/>
      <stop offset="100%" stop-color="#e0201f"/>
    </linearGradient>
  </defs>
  <path d="M928,80 l-14,-6 v12 z" fill="#3ac97e"/>
  <g font-size="12" text-anchor="middle" fill="currentColor">
    <text x="98" y="48">Gamma</text><text x="218" y="48">X-ray</text>
    <text x="328" y="48">UV</text><text x="454" y="48">Infrared</text>
    <text x="602" y="48">Microwave</text><text x="794" y="48">Radio</text>
  </g>
  <g font-size="10" text-anchor="middle" fill="currentColor" fill-opacity="0.75">
    <text x="50" y="115">&lt;0.01nm</text><text x="146" y="115">0.01nm</text>
    <text x="290" y="115">10nm</text><text x="378.8" y="115">700nm</text>
    <text x="530" y="115">1mm</text><text x="674" y="115">1m</text>
    <text x="914" y="115">&gt;1km</text>
  </g>
  <g stroke="#999" stroke-width="1">
    <line x1="50" y1="100" x2="50" y2="106"/><line x1="146" y1="100" x2="146" y2="106"/>
    <line x1="290" y1="100" x2="290" y2="106"/><line x1="378.8" y1="100" x2="378.8" y2="106"/>
    <line x1="530" y1="100" x2="530" y2="106"/><line x1="674" y1="100" x2="674" y2="106"/>
    <line x1="914" y1="100" x2="914" y2="106"/>
  </g>
  <line x1="372" y1="100" x2="372" y2="140" stroke="#999" stroke-dasharray="2,2"/>
  <line x1="372" y1="140" x2="200" y2="160" stroke="#999" stroke-dasharray="2,2"/>
  <line x1="372" y1="140" x2="700" y2="160" stroke="#999" stroke-dasharray="2,2"/>
  <text x="372" y="132" text-anchor="middle" font-size="10" fill="currentColor" fill-opacity="0.75">visible is ~1 octave wide</text>
  <rect x="200" y="160" width="500" height="34" fill="url(#rainbow)" stroke="#0002"/>
  <g font-size="11" text-anchor="middle" fill="#fff">
    <text x="231" y="180">Violet</text><text x="286" y="180">Indigo</text>
    <text x="345" y="180">Blue</text><text x="438" y="180" fill="#111">Green</text>
    <text x="512" y="180" fill="#111">Yellow</text><text x="552" y="180" fill="#111">Orange</text>
    <text x="638" y="180">Red</text>
  </g>
  <g font-size="10" text-anchor="middle" fill="currentColor" fill-opacity="0.75">
    <text x="200" y="206">380nm</text><text x="700" y="206">700nm</text>
  </g>
  <line x1="342.5" y1="28" x2="342.5" y2="105" stroke="#e5533d" stroke-width="1.5" stroke-dasharray="4,2"/>
  <text x="342.5" y="20" text-anchor="middle" font-size="10" fill="#e5533d">← ionising · about 10 eV (124 nm) · non-ionising →</text>
</svg>

## Overview

| Region           | Wavelength             | Frequency       | Photon energy      | Common sources / uses                                                  |
| :--------------- | :--------------------- | :-------------- | :----------------- | :--------------------------------------------------------------------- |
| Radio waves      | > 1 mm (up to 100+ km) | < 300 GHz       | < ~1.24 meV        | Broadcasting, Wi-Fi, mobile, radar                                     |
| Microwaves       | 1 mm–1 m               | 300 MHz–300 GHz | ~1.24 µeV–1.24 meV | Microwave ovens, satellite links, radar, Wi-Fi (overlaps top of radio) |
| Infrared (IR)    | 700 nm–1 mm            | 300 GHz–430 THz | ~1.24 meV–1.7 eV   | Thermal imaging, remote controls, fibre optics, heat radiation         |
| Visible light    | 380–700 nm             | 430–790 THz     | ~1.7–3.3 eV        | What human eyes detect                                                 |
| Ultraviolet (UV) | 10–380 nm              | 790 THz–30 PHz  | ~3.3–124 eV        | Sunburn/tanning, sterilisation, fluorescence, Sun's UV output          |
| X-rays           | 0.01–10 nm             | 30 PHz–30 EHz   | ~124 eV–124 keV    | Medical/dental imaging, airport security, crystallography              |
| Gamma rays       | < 0.01 nm              | > 30 EHz        | > 124 keV          | Nuclear decay, cosmic events, radiotherapy, sterilisation              |

## Visible light spectrum (the "ROYGBIV" band)

| Colour | Approx. wavelength |
| :----- | :----------------- |
| Red    | 620–700 nm         |
| Orange | 590–620 nm         |
| Yellow | 570–590 nm         |
| Green  | 495–570 nm         |
| Blue   | 450–495 nm         |
| Indigo | 420–450 nm         |
| Violet | 380–420 nm         |

Boundaries are approximate and vary by source — human colour perception doesn't have hard edges, and there's no universal standard for exactly where "blue" ends and "violet" begins.

## Handy reference numbers

- **Speed of light** `c` = 299,792,458 m/s (≈ 3×10⁸ m/s for quick mental maths)
- **Planck's constant** `h` = 6.626×10⁻³⁴ J·s (≈ 4.136×10⁻¹⁵ eV·s)
- Visible light is a vanishingly small sliver of the full spectrum — roughly one octave (380–700 nm) out of the 50+ octaves the known spectrum spans from long radio waves to high-energy gamma rays.
- The atmosphere is largely opaque outside a couple of narrow "windows" — visible light and most radio wavelengths pass through relatively freely, which is *why* those are the two ranges ground-based astronomy and everyday radio communication both rely on; most IR, UV, X-ray, and gamma astronomy has to be done from space or high altitude.

## Ionising vs. non-ionising

The dividing line that actually matters for biological/safety purposes sits partway through UV, not at any of the named-region boundaries above: photons energetic enough to strip electrons from atoms (ionising radiation) start in the far ultraviolet (about 10 eV, or 124 nm) and include all X-rays and gamma rays. Everything below that — radio, microwave, IR, and most of UV — is non-ionising. Microwaves and IR mainly heat tissue, but UV is the exception: although non-ionising, UV-B and UV-C are absorbed directly by DNA and can damage it by fusing neighbouring bases.
