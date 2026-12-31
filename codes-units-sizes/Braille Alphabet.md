---
theme: default
version: 1.0
tags: [braille, accessibility, reference]
---

# Braille Alphabet

The standard 6-dot Braille cell (Grade 1 / uncontracted English Braille): letters a–z, numbers, and how the number indicator works.

## The 6-dot cell

Each cell is a 2-column, 3-row grid of dots, numbered by convention 1/2/3 down the left column and 4/5/6 down the right — every letter is defined as the set of raised dots in that fixed layout.

```
1 • • 4
2 • • 5
3 • • 6
```

## Try it — type a word

<div class="refdeck-braille-wrap">
  <input type="text" id="brailleInput" placeholder="Type letters or numbers" maxlength="40" />
</div>
<div id="brailleOutput" class="refdeck-braille-output"></div>

<style>
.refdeck-braille-wrap { margin: 0.8em 0 0.6em; }
.refdeck-braille-wrap input {
  width: 100%;
  box-sizing: border-box;
  font: inherit;
  font-size: 1.1em;
  padding: 0.5em 0.7em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-braille-output {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6em;
  margin-top: 0.8em;
  min-height: 90px;
}
.refdeck-braille-cell {
  display: grid;
  grid-template-columns: repeat(2, 16px);
  grid-template-rows: repeat(3, 16px);
  gap: 3px;
  padding: 8px;
  border-radius: 6px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.2);
}
.refdeck-braille-cell-label {
  text-align: center;
  font-size: 0.75em;
  opacity: 0.7;
  margin-top: 0.3em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}
.refdeck-braille-group { display: flex; flex-direction: column; align-items: center; }
.refdeck-braille-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: rgba(127, 127, 127, 0.15);
}
.refdeck-braille-dot.on {
  background: currentColor;
}
</style>

<script>
(function () {
  // Dot numbering: 1 4 / 2 5 / 3 6 (standard 6-dot cell layout).
  var LETTERS = {
    a: [1], b: [1,2], c: [1,4], d: [1,4,5], e: [1,5],
    f: [1,2,4], g: [1,2,4,5], h: [1,2,5], i: [2,4], j: [2,4,5],
    k: [1,3], l: [1,2,3], m: [1,3,4], n: [1,3,4,5], o: [1,3,5],
    p: [1,2,3,4], q: [1,2,3,4,5], r: [1,2,3,5], s: [2,3,4], t: [2,3,4,5],
    u: [1,3,6], v: [1,2,3,6], w: [2,4,5,6], x: [1,3,4,6], y: [1,3,4,5,6], z: [1,3,5,6]
  };
  var NUMBER_INDICATOR = [3,4,5,6];
  var LETTER_SIGN = [5,6]; // UEB grade 1 indicator
  // Digits reuse letters a-j: a=1 b=2 c=3 d=4 e=5 f=6 g=7 h=8 i=9 j=0
  var DIGIT_LETTER = ["j","a","b","c","d","e","f","g","h","i"]; // index 0-9

  function cellEl(dots, label) {
    var group = document.createElement("div");
    group.className = "refdeck-braille-group";
    var cell = document.createElement("div");
    cell.className = "refdeck-braille-cell";
    // grid-auto-flow column so dot order 1,2,3,4,5,6 maps to column-major 2x3
    cell.style.gridAutoFlow = "column";
    for (var d = 1; d <= 6; d++) {
      var dot = document.createElement("div");
      dot.className = "refdeck-braille-dot" + (dots.indexOf(d) !== -1 ? " on" : "");
      cell.appendChild(dot);
    }
    var lbl = document.createElement("div");
    lbl.className = "refdeck-braille-cell-label";
    lbl.textContent = label;
    group.appendChild(cell);
    group.appendChild(lbl);
    return group;
  }

  var input = document.getElementById("brailleInput");
  var output = document.getElementById("brailleOutput");

  function render() {
    output.innerHTML = "";
    var text = input.value.toLowerCase();
    var inNumberMode = false;
    for (var i = 0; i < text.length; i++) {
      var ch = text[i];
      if (ch === " " || ch === "-") {
        inNumberMode = false;
        output.appendChild(ch === " " ? cellEl([], "(space)") : cellEl([], "- (n/a)"));
        continue;
      }
      if (/[0-9]/.test(ch)) {
        if (!inNumberMode) {
          output.appendChild(cellEl(NUMBER_INDICATOR, "# (number sign)"));
          inNumberMode = true;
        }
        var letter = DIGIT_LETTER[Number(ch)];
        output.appendChild(cellEl(LETTERS[letter], ch));
        continue;
      }
      // Comma and full stop don't end number mode; a letter a-j there would read as a digit.
      if (inNumberMode && /[a-j]/.test(ch)) {
        output.appendChild(cellEl(LETTER_SIGN, "(letter sign)"));
      }
      if (ch !== "." && ch !== ",") inNumberMode = false;
      if (LETTERS[ch]) {
        output.appendChild(cellEl(LETTERS[ch], ch));
      } else {
        output.appendChild(cellEl([], ch + " (n/a)"));
      }
    }
  }

  input.addEventListener("input", render);
  input.value = "hello 123";
  render();
})();
</script>

## Letters a–z

| Letter | Dots    | Letter | Dots      | Letter | Dots      |
| :----- | :------ | :----- | :-------- | :----- | :-------- |
| a      | 1       | j      | 2,4,5     | s      | 2,3,4     |
| b      | 1,2     | k      | 1,3       | t      | 2,3,4,5   |
| c      | 1,4     | l      | 1,2,3     | u      | 1,3,6     |
| d      | 1,4,5   | m      | 1,3,4     | v      | 1,2,3,6   |
| e      | 1,5     | n      | 1,3,4,5   | w      | 2,4,5,6   |
| f      | 1,2,4   | o      | 1,3,5     | x      | 1,3,4,6   |
| g      | 1,2,4,5 | p      | 1,2,3,4   | y      | 1,3,4,5,6 |
| h      | 1,2,5   | q      | 1,2,3,4,5 | z      | 1,3,5,6   |
| i      | 2,4     | r      | 1,2,3,5   |        |           |

Note the pattern: letters a–j use only the top four dot positions (1,2,4,5); k–t repeat the same ten shapes with dot 3 added; u–z (skipping w, added later to the system) repeat them again with dots 3+6.

## Numbers

There's no separate set of digit shapes — digits reuse the letter-a-through-j dot patterns, preceded by the **number indicator** (dots 3,4,5,6) to signal "read the following letters as digits, not letters". This lasts until a space or any other symbol apart from a comma or full stop. A letter a–j straight after a number (including after a comma or full stop) is preceded by the **letter sign** (the grade 1 indicator, dots 5,6) so it is not read as a digit, so `1a` is number indicator, `a`, letter sign, `a`:

| Digit | Letter used | Dots    |
| :---- | :---------- | :------ |
| 1     | a           | 1       |
| 2     | b           | 1,2     |
| 3     | c           | 1,4     |
| 4     | d           | 1,4,5   |
| 5     | e           | 1,5     |
| 6     | f           | 1,2,4   |
| 7     | g           | 1,2,4,5 |
| 8     | h           | 1,2,5   |
| 9     | i           | 2,4     |
| 0     | j           | 2,4,5   |

Example: `123` = **number indicator** + `a` + `b` + `c` (i.e. the dot-1, dot-1/2, dot-1/4 cells), not three unique digit glyphs.

## Notes

- This card covers uncontracted **Grade 1** Braille (one cell per letter/number) — Grade 2 (not covered here) adds contractions (whole-word and multi-letter shorthand cells).
- Capitalisation, punctuation, and grade-2 contractions each add their own indicator cells beyond what's shown here; a real Braille transcription needs the full rule set, **not** just this letter table.
