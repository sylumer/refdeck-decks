---
theme: default
version: 1.0
tags: [music, music-theory, scales, chords, reference]
---

# Music Theory Reference

Scales, intervals, key signatures, and how chords are built from them.

## Intervals (semitones from the root)

| Semitones | Interval name | Semitones | Interval name |
| --------: | :------------ | --------: | :------------ |
|         0 | Unison        |         7 | Perfect 5th   |
|         1 | Minor 2nd     |         8 | Minor 6th     |
|         2 | Major 2nd     |         9 | Major 6th     |
|         3 | Minor 3rd     |        10 | Minor 7th     |
|         4 | Major 3rd     |        11 | Major 7th     |
|         5 | Perfect 4th   |        12 | Octave        |
|         6 | Tritone       |           |               |

## Scale patterns (whole/half steps)

| Scale                     | Pattern (W = whole, H = half) | Semitone steps |
| :------------------------ | :---------------------------- | :------------- |
| Major (Ionian)            | W-W-H-W-W-W-H                 | 2-2-1-2-2-2-1  |
| Natural minor (Aeolian)   | W-H-W-W-H-W-W                 | 2-1-2-2-1-2-2  |
| Harmonic minor            | W-H-W-W-H-WH-H                | 2-1-2-2-1-3-1  |
| Melodic minor (ascending) | W-H-W-W-W-W-H                 | 2-1-2-2-2-2-1  |

Example: C major = C-D-E-F-G-A-B-C (no sharps/flats). A natural minor = A-B-C-D-E-F-G-A — the "relative minor" of C major, sharing the same key signature but starting on the 6th degree.

## Circle of fifths

Click a key to see its relative minor and its closest neighbours (the keys one step either way share all but one accidental). Outer ring is major keys, inner ring their relative minors.

<div id="cofWrap" class="refdeck-cof-wrap">
  <svg id="cofSvg" viewBox="0 0 340 340" xmlns="http://www.w3.org/2000/svg"></svg>
</div>
<div id="cofInfo" class="refdeck-cof-info">Click a key on the wheel.</div>

<style>
.refdeck-cof-wrap { max-width: 340px; margin: 0.5em auto; }
.refdeck-cof-wrap svg { width: 100%; height: auto; }
.refdeck-cof-major, .refdeck-cof-minor {
  cursor: pointer;
  fill: rgba(127, 127, 127, 0.12);
  stroke: rgba(127, 127, 127, 0.4);
  stroke-width: 1;
  transition: fill 0.1s ease;
}
.refdeck-cof-major:hover, .refdeck-cof-minor:hover { fill: rgba(127, 127, 127, 0.3); }
.refdeck-cof-major.is-selected, .refdeck-cof-minor.is-selected { fill: rgba(127, 127, 127, 0.55); }
.refdeck-cof-major.is-related, .refdeck-cof-minor.is-related { fill: rgba(127, 127, 127, 0.32); }
.refdeck-cof-label { font-size: 13px; fill: currentColor; pointer-events: none; text-anchor: middle; dominant-baseline: middle; }
.refdeck-cof-label-minor { font-size: 10px; fill: currentColor; pointer-events: none; text-anchor: middle; dominant-baseline: middle; opacity: 0.85; }
.refdeck-cof-info {
  margin-top: 0.5em;
  padding: 0.6em 0.8em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  min-height: 2.4em;
}
</style>

<script>
(function () {
  var majors = ["C", "G", "D", "A", "E", "B", "F♯", "D♭", "A♭", "E♭", "B♭", "F"];
  var minors = ["Am", "Em", "Bm", "F♯m", "C♯m", "G♯m", "D♯m", "B♭m", "Fm", "Cm", "Gm", "Dm"];
  var svg = document.getElementById("cofSvg");
  var info = document.getElementById("cofInfo");
  var ns = "http://www.w3.org/2000/svg";
  var cx = 170, cy = 170, rOuter = 160, rMid = 105, rInner = 55;

  function wedge(rOut, rIn, i, n, cls) {
    var a0 = (i / n) * 2 * Math.PI - Math.PI / n - Math.PI / 2;
    var a1 = (i / n) * 2 * Math.PI + Math.PI / n - Math.PI / 2;
    var p = function (r, a) { return [cx + r * Math.cos(a), cy + r * Math.sin(a)]; };
    var p0 = p(rOut, a0), p1 = p(rOut, a1), p2 = p(rIn, a1), p3 = p(rIn, a0);
    var d = "M" + p0.join(",") + " A" + rOut + "," + rOut + " 0 0 1 " + p1.join(",") +
      " L" + p2.join(",") + " A" + rIn + "," + rIn + " 0 0 0 " + p3.join(",") + " Z";
    var el = document.createElementNS(ns, "path");
    el.setAttribute("d", d);
    el.setAttribute("class", cls);
    return el;
  }

  function labelPos(r, i, n) {
    var a = (i / n) * 2 * Math.PI - Math.PI / 2;
    return [cx + r * Math.cos(a), cy + r * Math.sin(a)];
  }

  var majorEls = [], minorEls = [];
  majors.forEach(function (name, i) {
    var el = wedge(rOuter, rMid, i, 12, "refdeck-cof-major");
    el.dataset.index = i;
    svg.appendChild(el);
    majorEls.push(el);
    var lp = labelPos((rOuter + rMid) / 2, i, 12);
    var t = document.createElementNS(ns, "text");
    t.setAttribute("x", lp[0]); t.setAttribute("y", lp[1]);
    t.setAttribute("class", "refdeck-cof-label");
    t.textContent = name;
    svg.appendChild(t);
  });
  minors.forEach(function (name, i) {
    var el = wedge(rMid, rInner, i, 12, "refdeck-cof-minor");
    el.dataset.index = i;
    svg.appendChild(el);
    minorEls.push(el);
    var lp = labelPos((rMid + rInner) / 2, i, 12);
    var t = document.createElementNS(ns, "text");
    t.setAttribute("x", lp[0]); t.setAttribute("y", lp[1]);
    t.setAttribute("class", "refdeck-cof-label-minor");
    t.textContent = name;
    svg.appendChild(t);
  });

  function clearAll() {
    majorEls.concat(minorEls).forEach(function (el) {
      el.classList.remove("is-selected", "is-related");
    });
  }

  function select(i) {
    clearAll();
    majorEls[i].classList.add("is-selected");
    minorEls[i].classList.add("is-selected");
    var left = (i + 11) % 12, right = (i + 1) % 12;
    [left, right].forEach(function (j) {
      majorEls[j].classList.add("is-related");
      minorEls[j].classList.add("is-related");
    });
    info.innerHTML = "<strong>" + majors[i] + " major</strong> / relative minor <strong>" +
      minors[i] + "</strong> — closest keys (one accidental away): <strong>" + majors[left] +
      "</strong> and <strong>" + majors[right] + "</strong>.";
  }

  majorEls.forEach(function (el, i) { el.addEventListener("click", function () { select(i); }); });
  minorEls.forEach(function (el, i) { el.addEventListener("click", function () { select(i); }); });

  select(0);
})();
</script>

Moving clockwise adds a sharp (or removes a flat); moving anticlockwise adds a flat (or removes a sharp). Adjacent keys on the wheel differ by exactly one accidental — the basis for smooth key changes ("modulation") in composition.

## Key signatures

| Sharps | Major key | Relative minor | Flats | Major key | Relative minor |
| :----- | :-------- | :------------- | :---- | :-------- | :------------- |
| 0      | C         | Am             | 0     | C         | Am             |
| 1      | G         | Em             | 1     | F         | Dm             |
| 2      | D         | Bm             | 2     | B♭        | Gm             |
| 3      | A         | F♯m            | 3     | E♭        | Cm             |
| 4      | E         | C♯m            | 4     | A♭        | Fm             |
| 5      | B         | G♯m            | 5     | D♭        | B♭m            |
| 6      | F♯        | D♯m            | 6     | G♭        | E♭m            |
| 7      | C♯        | A♯m            | 7     | C♭        | A♭m            |

Order sharps are added: F♯ C♯ G♯ D♯ A♯ E♯ B♯ ("**F**ather **C**harles **G**oes **D**own **A**nd **E**nds **B**attle"). Order flats are added is the exact reverse: B♭ E♭ A♭ D♭ G♭ C♭ F♭.

## Building common chords (from scale degrees)

Stack thirds on a scale degree. Using semitone offsets from the chord root:

| Chord            | Formula (semitones) | Example (root C) |
| :--------------- | :------------------ | :--------------- |
| Major triad      | 0, 4, 7             | C, E, G          |
| Minor triad      | 0, 3, 7             | C, E♭, G         |
| Diminished triad | 0, 3, 6             | C, E♭, G♭        |
| Augmented triad  | 0, 4, 8             | C, E, G♯         |
| Major 7th        | 0, 4, 7, 11         | C, E, G, B       |
| Dominant 7th     | 0, 4, 7, 10         | C, E, G, B♭      |
| Minor 7th        | 0, 3, 7, 10         | C, E♭, G, B♭     |

## Diatonic chords of a major key

Triads built on each scale degree, using only notes from the key — the pattern (major/minor/diminished) is the same for every major key:

| Degree     | I     | ii    | iii   | IV    | V     | vi    | vii°       |
| :--------- | ----- | ----- | ----- | ----- | ----- | ----- | ---------- |
| Quality    | Major | Minor | Minor | Major | Major | Minor | Diminished |
| In C major | C     | Dm    | Em    | F     | G     | Am    | Bdim       |

The I–V–vi–IV (or vi–IV–I–V) progression underlies a huge share of popular music.
