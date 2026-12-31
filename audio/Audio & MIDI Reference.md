---
theme: default
version: 1.0
tags: [audio, midi, music-production, reference]
plugins: [com.thoughtasylum.math]
---

# Audio & MIDI Reference

Note-to-frequency conversion, MIDI note/CC numbers, and the basics of digital audio sampling.

## Note name, frequency, and MIDI number

Standard tuning: A4 = 440 Hz = MIDI note 69. Every other note's frequency:

{math}f = 440 \times 2^{(n - 69)/12}{/math}

where {math inline="true"}n{/math} is the MIDI note number. Each semitone step is a factor of `2^(1/12) ≈ 1.0595`; a full octave doubles the frequency.

Hover over a key for its note name, frequency, and MIDI number. Press and hold it to hear the note. Middle C (C4) is MIDI 60.

<div id="pianoWrap" class="refdeck-piano-wrap">
  <svg id="pianoSvg" viewBox="0 0 490 140" xmlns="http://www.w3.org/2000/svg"></svg>
</div>
<div id="pianoInfo" class="refdeck-piano-info">Hover a key</div>

<style>
.refdeck-piano-wrap { max-width: 490px; margin: 0.5em auto 0; }
.refdeck-piano-wrap svg {
  width: 100%;
  height: auto;
  touch-action: none;
  -webkit-user-select: none;
  user-select: none;
  -webkit-touch-callout: none;
}
.refdeck-piano-white {
  fill: #f4f4f4;
  stroke: #777;
  stroke-width: 1;
  cursor: pointer;
}
.refdeck-piano-white:hover, .refdeck-piano-white.is-active { fill: #bbb; }
.refdeck-piano-black {
  fill: #222;
  stroke: #777;
  stroke-width: 1;
  cursor: pointer;
}
.refdeck-piano-black:hover, .refdeck-piano-black.is-active { fill: #666; }
.refdeck-piano-info {
  margin-top: 0.5em;
  padding: 0.5em 0.8em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  min-height: 1.4em;
  text-align: center;
}
</style>

<script>
(function () {
  var svg = document.getElementById("pianoSvg");
  var info = document.getElementById("pianoInfo");
  var ns = "http://www.w3.org/2000/svg";
  // Two octaves, C3 (MIDI 48) through B4 (MIDI 71).
  var whiteNames = ["C", "D", "E", "F", "G", "A", "B"];
  var whiteMidi = [];
  for (var oct = 3; oct <= 4; oct++) {
    ["C", "D", "E", "F", "G", "A", "B"].forEach(function (n) {
      var offsets = { C: 0, D: 2, E: 4, F: 5, G: 7, A: 9, B: 11 };
      whiteMidi.push({ name: n + oct, midi: (oct + 1) * 12 + offsets[n] });
    });
  }
  var whiteWidth = 490 / whiteMidi.length;

  function freq(n) { return 440 * Math.pow(2, (n - 69) / 12); }

  function showInfo(name, midi) {
    info.textContent = name + "  —  " + freq(midi).toFixed(2) + " Hz  —  MIDI " + midi;
  }

  // Sound: one note at a time, for as long as the key is pressed.
  var audio = null;
  var stopNote = null;

  function release() {
    if (stopNote) { stopNote(); stopNote = null; }
  }

  function press(midi) {
    release();
    var Ctx = window.AudioContext || window.webkitAudioContext;
    if (!Ctx) { return; }
    audio = audio || new Ctx();
    if (audio.state !== "running") { audio.resume(); }
    var osc = audio.createOscillator();
    var gain = audio.createGain();
    osc.type = "triangle";
    osc.frequency.value = freq(midi);
    // Short fades in and out avoid clicks.
    gain.gain.value = 0;
    gain.gain.setTargetAtTime(0.25, audio.currentTime, 0.005);
    osc.connect(gain);
    gain.connect(audio.destination);
    osc.start();
    stopNote = function () {
      gain.gain.cancelScheduledValues(audio.currentTime);
      gain.gain.setTargetAtTime(0, audio.currentTime, 0.03);
      osc.stop(audio.currentTime + 0.3);
    };
  }

  // On the window, so letting go outside the key still stops the note.
  ["pointerup", "pointercancel", "blur", "pagehide"].forEach(function (type) {
    window.addEventListener(type, release);
  });

  function addKey(rect, name, midi) {
    rect.addEventListener("mouseenter", function () { showInfo(name, midi); rect.classList.add("is-active"); });
    rect.addEventListener("mouseleave", function () { rect.classList.remove("is-active"); });
    rect.addEventListener("pointerdown", function (event) {
      if (event.button !== 0) { return; }
      showInfo(name, midi);
      press(midi);
    });
    svg.appendChild(rect);
  }

  whiteMidi.forEach(function (w, i) {
    var rect = document.createElementNS(ns, "rect");
    rect.setAttribute("x", i * whiteWidth);
    rect.setAttribute("y", 0);
    rect.setAttribute("width", whiteWidth);
    rect.setAttribute("height", 140);
    rect.setAttribute("class", "refdeck-piano-white");
    addKey(rect, w.name, w.midi);
  });

  // Black keys sit between whites, skipping the E-F and B-C gaps.
  var blackAfter = { 0: true, 1: true, 3: true, 4: true, 5: true }; // index within an octave (C,D,E,F,G,A,B)
  var blackWidth = whiteWidth * 0.6;
  whiteMidi.forEach(function (w, i) {
    var posInOctave = i % 7;
    if (blackAfter[posInOctave]) {
      var x = (i + 1) * whiteWidth - blackWidth / 2;
      var rect = document.createElementNS(ns, "rect");
      rect.setAttribute("x", x);
      rect.setAttribute("y", 0);
      rect.setAttribute("width", blackWidth);
      rect.setAttribute("height", 88);
      rect.setAttribute("class", "refdeck-piano-black");
      var midi = w.midi + 1;
      var name = w.name.charAt(0) + "♯" + w.name.slice(1);
      addKey(rect, name, midi);
    }
  });
})();
</script>

## Reference octave (C4–B4)

| Note          | MIDI # | Frequency (Hz) |
| :------------ | -----: | -------------: |
| C4 (middle C) |     60 |         261.63 |
| C♯4 / D♭4     |     61 |         277.18 |
| D4            |     62 |         293.66 |
| D♯4 / E♭4     |     63 |         311.13 |
| E4            |     64 |         329.63 |
| F4            |     65 |         349.23 |
| F♯4 / G♭4     |     66 |         369.99 |
| G4            |     67 |        391.995 |
| G♯4 / A♭4     |     68 |         415.30 |
| A4            |     69 |     **440.00** |
| A♯4 / B♭4     |     70 |         466.16 |
| B4            |     71 |         493.88 |

Every octave up doubles these; every octave down halves them (C5 = 523.25 Hz, C3 = 130.81 Hz). MIDI note numbering: middle C is note 60, so `octave = floor(midi / 12) - 1` and `note-within-octave = midi mod 12` (0 = C).

## MIDI CC (Control Change) numbers

The most commonly used controllers, out of the full 0–127 range:

| CC # | Controller             | CC # | Controller                 |
| ---: | :--------------------- | ---: | :------------------------- |
|    0 | Bank select (MSB)      |   66 | Sostenuto pedal            |
|    1 | Modulation wheel       |   67 | Soft pedal                 |
|    2 | Breath controller      |   71 | Filter resonance           |
|    5 | Portamento time        |   74 | Filter cutoff / brightness |
|    6 | Data entry (MSB)       |   84 | Portamento control         |
|    7 | Channel volume         |   91 | Reverb send level          |
|    8 | Balance                |   93 | Chorus send level          |
|   10 | Pan                    |  120 | All sound off              |
|   11 | Expression             |  121 | Reset all controllers      |
|   64 | Sustain pedal (on/off) |  122 | Local control on/off       |
|   65 | Portamento on/off      |  123 | All notes off              |

CC values run 0–127. For on/off controllers (like sustain, CC 64), ≥64 is commonly treated as "on."

## Sample rate & bit depth basics

**Sample rate** — how many amplitude snapshots are taken per second. The Nyquist–Shannon theorem: to faithfully represent a frequency, the sample rate must be more than double it. Human hearing tops out around 20 kHz, which is why 44.1 kHz (CD audio) and 48 kHz (video/broadcast standard) are the common baselines — both comfortably clear the ~40 kHz Nyquist requirement.

| Sample rate | Common use                                                     |
| ----------: | :------------------------------------------------------------- |
|    44.1 kHz | CD audio, most music distribution                              |
|      48 kHz | Video, film, broadcast — the standard to match picture         |
|      96 kHz | High-resolution audio, professional recording headroom         |
|     192 kHz | Archival / mastering, diminishing audible returns above 96 kHz |

**Bit depth** — how many amplitude levels each sample can take, which sets the dynamic range (quietest to loudest signal without noise or clipping). Roughly {math inline="true"}6.02{/math} dB of dynamic range per bit:

|    Bit depth | Dynamic range (approx.) | Common use                                         |
| -----------: | ----------------------: | :------------------------------------------------- |
|       16-bit |                  ~96 dB | CD audio                                           |
|       24-bit |                 ~144 dB | Studio recording/mixing headroom                   |
| 32-bit float |   Effectively unbounded | Internal DAW processing (no hard clipping ceiling) |

Higher sample rate ≠ higher bit depth — they solve different problems: sample rate is about frequency range, bit depth is about dynamic range and noise floor.
