---
theme: default
version: 1.0
tags: [shell, terminal, ansi, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.copy]
---

# ANSI Escape Codes Reference

- Terminal control sequences for colour (SGR — Select Graphic Rendition) and cursor movement.
- All sequences start with the escape character `ESC` (`\033`, `\x1b`, or `\e` depending on context) followed by `[`.

## Live colour picker

Click a swatch to preview it on sample text and see its exact escape sequence.

<div class="rd-ansi" id="rdAnsi">
  <div class="rd-ansi-preview" id="rdAnsiPreview">The quick brown fox jumps over the lazy dog</div>
  <div class="rd-ansi-seq" id="rdAnsiSeq">\033[0m (reset / default)</div>

  <div class="rd-ansi-section">Standard foreground (30-37)</div>
  <div class="rd-ansi-row" id="rdAnsiFg30"></div>

  <div class="rd-ansi-section">Bright foreground (90-97)</div>
  <div class="rd-ansi-row" id="rdAnsiFg90"></div>

  <div class="rd-ansi-section">Standard background (40-47)</div>
  <div class="rd-ansi-row" id="rdAnsiBg40"></div>

  <div class="rd-ansi-controls">
    <button type="button" data-style="1">Bold</button>
    <button type="button" data-style="3">Italic</button>
    <button type="button" data-style="4">Underline</button>
    <button type="button" id="rdAnsiReset">Reset</button>
  </div>
</div>

<style>
.rd-ansi {
  margin: 1em 0;
  padding: 0.9em 1em 1em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.18);
}
.rd-ansi-preview {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  padding: 0.6em 0.8em;
  border-radius: 6px;
  background: #1e1e1e;
  color: #d4d4d4;
  margin-bottom: 0.5em;
  font-size: 1em;
}
.rd-ansi-seq {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.85em;
  opacity: 0.75;
  margin-bottom: 0.8em;
}
.rd-ansi-section {
  font-size: 0.82em;
  opacity: 0.7;
  margin: 0.6em 0 0.3em;
}
.rd-ansi-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35em;
}
.rd-ansi-swatch {
  width: 2em;
  height: 1.6em;
  border-radius: 4px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  cursor: pointer;
  font-size: 0;
}
.rd-ansi-swatch:hover {
  outline: 2px solid rgba(127, 127, 127, 0.6);
}
.rd-ansi-controls {
  margin-top: 0.8em;
  display: flex;
  gap: 0.5em;
}
.rd-ansi-controls button {
  font: inherit;
  font-size: 0.82em;
  cursor: pointer;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: transparent;
  color: inherit;
  padding: 0.3em 0.7em;
  border-radius: 999px;
  opacity: 0.8;
}
.rd-ansi-controls button.rd-ansi-active {
  opacity: 1;
  background: rgba(127, 127, 127, 0.25);
}
</style>

<script>
(function () {
  var preview = document.getElementById('rdAnsiPreview');
  var seqOut = document.getElementById('rdAnsiSeq');
  if (!preview) return;

  var names = ['Black', 'Red', 'Green', 'Yellow', 'Blue', 'Magenta', 'Cyan', 'White'];
  var hex30 = ['#000000', '#cd3131', '#0dbc79', '#e5e510', '#2472c8', '#bc3fbc', '#11a8cd', '#e5e5e5'];
  var hex90 = ['#666666', '#f14c4c', '#23d18b', '#f5f543', '#3b8eea', '#d670d6', '#29b8db', '#ffffff'];

  var state = { fg: null, bg: null, styles: {} };

  function buildRow(container, base, hexes, isBg) {
    hexes.forEach(function (hex, i) {
      var code = base + i;
      var btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'rd-ansi-swatch';
      btn.style.background = hex;
      btn.title = names[i] + ' (' + code + ')';
      btn.addEventListener('click', function () {
        if (isBg) { state.bg = code; } else { state.fg = code; }
        render();
      });
      container.appendChild(btn);
    });
  }

  buildRow(document.getElementById('rdAnsiFg30'), 30, hex30, false);
  buildRow(document.getElementById('rdAnsiFg90'), 90, hex90, false);
  buildRow(document.getElementById('rdAnsiBg40'), 40, hex30, true);

  var styleHex = { 1: null, 3: null, 4: null };
  document.querySelectorAll('.rd-ansi-controls button[data-style]').forEach(function (btn) {
    var code = btn.getAttribute('data-style');
    btn.addEventListener('click', function () {
      state.styles[code] = !state.styles[code];
      btn.classList.toggle('rd-ansi-active', !!state.styles[code]);
      render();
    });
  });

  document.getElementById('rdAnsiReset').addEventListener('click', function () {
    state = { fg: null, bg: null, styles: {} };
    document.querySelectorAll('.rd-ansi-controls button[data-style]').forEach(function (b) {
      b.classList.remove('rd-ansi-active');
    });
    render();
  });

  function codeToCss(code) {
    if (code === null) return null;
    if (code >= 30 && code <= 37) return hex30[code - 30];
    if (code >= 90 && code <= 97) return hex90[code - 90];
    if (code >= 40 && code <= 47) return hex30[code - 40];
    return null;
  }

  function render() {
    var parts = Object.keys(state.styles).filter(function (k) { return state.styles[k]; });
    if (state.fg !== null) parts.push(String(state.fg));
    if (state.bg !== null) parts.push(String(state.bg));

    preview.style.color = state.fg !== null ? codeToCss(state.fg) : '#d4d4d4';
    preview.style.background = state.bg !== null ? codeToCss(state.bg) : '#1e1e1e';
    preview.style.fontWeight = state.styles[1] ? 'bold' : 'normal';
    preview.style.fontStyle = state.styles[3] ? 'italic' : 'normal';
    preview.style.textDecoration = state.styles[4] ? 'underline' : 'none';

    seqOut.textContent = parts.length
      ? '\\033[' + parts.join(';') + 'm  (ESC[' + parts.join(';') + 'm)'
      : '\\033[0m (reset / default)';
  }

  render();
})();
</script>

## SGR (colour/style) codes

### Text styles

| Code | Effect                             |
| :--- | :--------------------------------- |
| `0`  | Reset all                          |
| `1`  | Bold / bright                      |
| `2`  | Dim                                |
| `3`  | Italic (not universally supported) |
| `4`  | Underline                          |
| `5`  | Blink (rarely supported)           |
| `7`  | Reverse (swap fg/bg)               |
| `8`  | Hidden                             |
| `9`  | Strikethrough                      |
| `22` | Normal intensity (undo bold/dim)   |
| `23` | Not italic                         |
| `24` | Not underlined                     |
| `27` | Not reversed                       |

### Standard foreground / background (30-37 / 40-47)

| Colour  | Foreground | Background |
| :------ | :--------: | :--------: |
| Black   | `30`       | `40`       |
| Red     | `31`       | `41`       |
| Green   | `32`       | `42`       |
| Yellow  | `33`       | `43`       |
| Blue    | `34`       | `44`       |
| Magenta | `35`       | `45`       |
| Cyan    | `36`       | `46`       |
| White   | `37`       | `47`       |
| Default | `39`       | `49`       |

### Bright variants (90-97 / 100-107)

Same colour order, offset by 60: bright black (grey) is `90`/`100`, bright white is `97`/`107`.

### 256-colour mode

```
\033[38;5;<n>m   # foreground, n = 0-255
\033[48;5;<n>m   # background, n = 0-255
```

Ranges: `0-15` standard/bright 16 colours, `16-231` a 6×6×6 colour cube, `232-255` a 24-step greyscale ramp.

### 24-bit truecolor

```
\033[38;2;<r>;<g>;<b>m   # foreground
\033[48;2;<r>;<g>;<b>m   # background
```

```bash
echo -e "\033[38;2;255;100;0mOrange text\033[0m"
```

{copy label="Copy example"}echo -e "\033[38;2;255;100;0mOrange text\033[0m"{/copy}

{callout type="note"}
256-colour and truecolor support depend on the terminal emulator and `$TERM`/`$COLORTERM`. Most modern terminals (iTerm2, Windows Terminal, most Linux emulators) support both. macOS's `Terminal.app` supports 256 colours, but only gained 24-bit colour in macOS Tahoe 26. Minimal SSH sessions may support neither.
{/callout}

## Cursor movement

| Sequence            | Effect                                            |
| :------------------ | :------------------------------------------------ |
| `\033[<n>A`         | Cursor up `n` lines                               |
| `\033[<n>B`         | Cursor down `n` lines                             |
| `\033[<n>C`         | Cursor forward (right) `n` columns                |
| `\033[<n>D`         | Cursor back (left) `n` columns                    |
| `\033[<n>E`         | Cursor to beginning of line, `n` lines down       |
| `\033[<n>F`         | Cursor to beginning of line, `n` lines up         |
| `\033[<n>G`         | Cursor to column `n` (absolute)                   |
| `\033[<row>;<col>H` | Cursor to absolute row/column (also `f`)          |
| `\033[s`            | Save cursor position                              |
| `\033[u`            | Restore cursor position                           |
| `\033[6n`           | Query cursor position (terminal replies on stdin) |

## Clearing / erasing

| Sequence  | Effect                                   |
| :-------- | :--------------------------------------- |
| `\033[0J` | Clear from cursor to end of screen       |
| `\033[1J` | Clear from cursor to beginning of screen |
| `\033[2J` | Clear entire screen                      |
| `\033[3J` | Clear the scrollback only (xterm)        |
| `\033[0K` | Clear from cursor to end of line         |
| `\033[1K` | Clear from cursor to beginning of line   |
| `\033[2K` | Clear entire line                        |

## Other useful sequences

| Sequence      | Effect                            |
| :------------ | :-------------------------------- |
| `\033[?25l`   | Hide cursor                       |
| `\033[?25h`   | Show cursor                       |
| `\033[?1049h` | Switch to alternate screen buffer |
| `\033[?1049l` | Switch back to main screen buffer |
| `\a` (`\007`) | Terminal bell                     |

```bash
# Progress-style line overwrite: return to column 1, clear line, reprint
printf "\rProgress: %d%%\033[K" "$pct"
```

{callout type="tip" title="Quick test"}
`echo -e "\033[31mRed\033[0m \033[1;32mBold green\033[0m"` is a fast way to sanity-check that your terminal renders ANSI colour without writing a whole script.
{/callout}
