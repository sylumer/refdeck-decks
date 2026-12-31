---
theme: default
version: 1.0
tags: [ascii, unicode, utf-8, character-codes, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.copy]
---

# ASCII and Unicode Reference

The 128-character ASCII table (including control character names), an index of common Unicode blocks, and how UTF-8 encodes code points into bytes. Character *code points*, not terminal *control sequences*.

## Searchable ASCII table (0-127)

Type to filter by character, name, or code (decimal/hex). Hover a cell for details, or click to lock it. Click another cell to move the lock, or the same one to unlock.

<div id="asciiPreview" class="refdeck-ascii-preview">
  <div id="asciiPreviewChar" class="refdeck-ascii-preview-char">?</div>
  <div class="refdeck-ascii-preview-text">
    <div id="asciiPreviewName" class="refdeck-ascii-preview-name">Hover a cell</div>
    <div id="asciiPreviewMeta" class="refdeck-ascii-preview-meta">&nbsp;</div>
  </div>
</div>

<input type="text" id="asciiSearch" class="refdeck-ascii-search" placeholder="Filter: e.g. 'A', 'newline', '0x41', '65'">

<div id="asciiGrid" class="refdeck-ascii-grid"></div>

<style>
.refdeck-ascii-preview {
  display: flex;
  align-items: center;
  gap: 1em;
  margin: 0.5em 0 0.6em;
  padding: 0.6em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  min-height: 64px;
}
.refdeck-ascii-preview-char {
  width: 56px;
  height: 56px;
  flex: none;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  border-radius: 6px;
  background: rgba(127, 127, 127, 0.12);
  border: 1px solid rgba(127, 127, 127, 0.25);
}
.refdeck-ascii-preview-name {
  font-weight: 600;
  font-size: 0.95em;
}
.refdeck-ascii-preview-meta {
  font-size: 0.82em;
  opacity: 0.75;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  margin-top: 0.2em;
}
.refdeck-ascii-search {
  font: inherit;
  font-size: 0.9em;
  width: 100%;
  box-sizing: border-box;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
  margin-bottom: 0.6em;
}
.refdeck-ascii-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(42px, 1fr));
  gap: 3px;
  max-height: 320px;
  overflow-y: auto;
  padding: 2px;
}
.refdeck-ascii-cell {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 0.35em 0.1em;
  border-radius: 4px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.15);
  cursor: pointer;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.85em;
  line-height: 1.2;
}
.refdeck-ascii-cell:hover,
.refdeck-ascii-cell:focus {
  background: rgba(127, 127, 127, 0.25);
  outline: none;
}
.refdeck-ascii-cell[aria-pressed="true"] {
  background: rgba(59, 130, 246, 0.3);
  border-color: #3b82f6;
}
.refdeck-ascii-cell-dec {
  font-size: 0.68em;
  opacity: 0.6;
}
.refdeck-ascii-cell.refdeck-ascii-hidden {
  display: none;
}
</style>

<script>
(function () {
  var grid = document.getElementById('asciiGrid');
  if (!grid) return;
  var search = document.getElementById('asciiSearch');
  var pChar = document.getElementById('asciiPreviewChar');
  var pName = document.getElementById('asciiPreviewName');
  var pMeta = document.getElementById('asciiPreviewMeta');

  var controlNames = [
    'NUL (null)', 'SOH (start of heading)', 'STX (start of text)', 'ETX (end of text)',
    'EOT (end of transmission)', 'ENQ (enquiry)', 'ACK (acknowledge)', 'BEL (bell)',
    'BS (backspace)', 'TAB (horizontal tab)', 'LF (line feed / newline)', 'VT (vertical tab)',
    'FF (form feed)', 'CR (carriage return)', 'SO (shift out)', 'SI (shift in)',
    'DLE (data link escape)', 'DC1 (device control 1 / XON)', 'DC2 (device control 2)',
    'DC3 (device control 3 / XOFF)', 'DC4 (device control 4)', 'NAK (negative acknowledge)',
    'SYN (synchronous idle)', 'ETB (end of transmission block)', 'CAN (cancel)',
    'EM (end of medium)', 'SUB (substitute)', 'ESC (escape)', 'FS (file separator)',
    'GS (group separator)', 'RS (record separator)', 'US (unit separator)'
  ];

  var cells = [];
  var locked = null;
  for (var i = 0; i < 128; i++) {
    var isControl = i < 32 || i === 127;
    var name = i === 127 ? 'DEL (delete)' : (isControl ? controlNames[i] : ('printable character "' + String.fromCharCode(i) + '"'));
    var display = isControl ? '•' : String.fromCharCode(i);
    if (i === 32) { name = 'SP (space)'; display = '␣'; }
    var searchable = (i === 32 ? 'space' : String.fromCharCode(i)) + ' ' + name.toLowerCase() + ' ' + i + ' 0x' + i.toString(16);

    var cell = document.createElement('div');
    cell.className = 'refdeck-ascii-cell';
    cell.tabIndex = 0;
    cell.setAttribute('role', 'button');
    cell.setAttribute('aria-pressed', 'false');
    cell.dataset.search = searchable;
    cell.dataset.char = String.fromCharCode(i);
    cell.dataset.dec = i;
    cell.innerHTML = '<span>' + display + '</span><span class="refdeck-ascii-cell-dec">' + i + '</span>';

    (function (code, nm, disp, ctrl) {
      function show() {
        pChar.textContent = disp;
        pName.textContent = nm;
        pMeta.textContent = 'Dec ' + code + '  Hex 0x' + code.toString(16).toUpperCase().padStart(2, '0') + '  Oct ' + code.toString(8).padStart(3, '0') + (ctrl ? '  (control character)' : '');
      }
      function preview() { if (!locked) show(); }
      cell.addEventListener('mouseenter', preview);
      cell.addEventListener('focus', preview);
      cell.addEventListener('click', function () {
        if (locked) locked.setAttribute('aria-pressed', 'false');
        locked = locked === this ? null : this;
        if (locked) locked.setAttribute('aria-pressed', 'true');
        show();
      });
      cell.addEventListener('keydown', function (e) {
        if (e.key !== 'Enter' && e.key !== ' ') return;
        e.preventDefault();
        this.click();
      });
    })(i, name, display, isControl);

    grid.appendChild(cell);
    cells.push(cell);
  }

  search.addEventListener('input', function () {
    var raw = search.value.trim();
    var q = raw.toLowerCase();
    cells.forEach(function (c) {
      // A single character means that exact character (or code); longer queries search names and codes.
      var match = !q || (raw.length === 1
        ? c.dataset.char === raw || c.dataset.dec === raw
        : c.dataset.search.indexOf(q) !== -1);
      c.classList.toggle('refdeck-ascii-hidden', !match);
    });
  });
})();
</script>

## Printable ASCII (32-126)

| Range     | Contents                                      |
| :-------- | :-------------------------------------------- |
| `32`      | Space                                         |
| `33-47`   | Punctuation (`! " # $ % & ' ( ) * + , - . /`) |
| `48-57`   | Digits `0`-`9`                                |
| `58-64`   | Punctuation (`: ; < = > ? @`)                 |
| `65-90`   | Uppercase `A`-`Z`                             |
| `91-96`   | Punctuation (`` [ \ ] ^ _ ` ``)               |
| `97-122`  | Lowercase `a`-`z`                             |
| `123-126` | Punctuation (`{ \| } ~`)                      |

Case conversion trick: uppercase and lowercase letters differ by exactly `32` (bit `0x20`) — `'a'` (`97`) − `'A'` (`65`) = `32`.

## Control characters (0-31, 127)

The most commonly encountered ones day-to-day:

| Dec   | Hex    | Name | Notes                                                  |
| :---: | :----: | :--- | :----------------------------------------------------- |
| `0`   | `0x00` | NUL  | String terminator in C                                 |
| `7`   | `0x07` | BEL  | Terminal bell/beep                                     |
| `8`   | `0x08` | BS   | Backspace                                              |
| `9`   | `0x09` | TAB  | Horizontal tab                                         |
| `10`  | `0x0A` | LF   | Line feed — newline on Unix/macOS/Linux                |
| `13`  | `0x0D` | CR   | Carriage return — with LF (`CRLF`), newline on Windows |
| `27`  | `0x1B` | ESC  | Escape — starts ANSI/VT100 control sequences           |
| `127` | `0x7F` | DEL  | Delete                                                 |

{callout type="note" title="Line ending differences"}
Unix/macOS/Linux use bare `LF` (`\n`). Classic (pre-OS X) Mac OS used bare `CR` (`\r`). Windows uses `CRLF` (`\r\n`). Mismatched line endings are a classic source of "why does this file look wrong" bugs when moving files between platforms.
{/callout}

## Common Unicode blocks

Unicode extends ASCII (code points `U+0000`-`U+007F` are identical to ASCII 0-127) up to `U+10FFFF`, organised into named blocks:

| Block                     | Range                | Contents                                                                   |
| :------------------------ | :------------------- | :------------------------------------------------------------------------- |
| Basic Latin               | `U+0000`-`U+007F`    | ASCII                                                                      |
| Latin-1 Supplement        | `U+0080`-`U+00FF`    | Accented Latin letters, `©`, `®`, `°`, `±`                                 |
| Latin Extended-A/B        | `U+0100`-`U+024F`    | Additional accented/extended Latin letters                                 |
| General Punctuation       | `U+2000`-`U+206F`    | Em dash `—`, en dash `–`, curly quotes, ellipsis `…`                       |
| Currency Symbols          | `U+20A0`-`U+20CF`    | `€`, `£`, `¥`, `₹`, `₿`                                                    |
| Letterlike Symbols        | `U+2100`-`U+214F`    | `™`, `℃`, `℉`, `Ω` (ohm sign)                                              |
| Arrows                    | `U+2190`-`U+21FF`    | `←` `↑` `→` `↓` and variants                                               |
| Mathematical Operators    | `U+2200`-`U+22FF`    | `∀`, `∑`, `√`, `∞`, `≠`, `≤`, `≥`                                          |
| Box Drawing               | `U+2500`-`U+257F`    | `─` `│` `┌` `┐` `└` `┘` (used by `tree`, TUIs)                             |
| Geometric Shapes          | `U+25A0`-`U+25FF`    | `■` `●` `▲` `◆`                                                            |
| Miscellaneous Symbols     | `U+2600`-`U+26FF`    | `☀` `☁` `☂` `★`                                                            |
| Dingbats                  | `U+2700`-`U+27BF`    | `✓` `✗` `✂` `✈`                                                            |
| CJK Unified Ideographs    | `U+4E00`-`U+9FFF`    | Chinese, Japanese Kanji, Korean Hanja                                      |
| Hiragana / Katakana       | `U+3040`-`U+30FF`    | Japanese syllabaries                                                       |
| Hangul Syllables          | `U+AC00`-`U+D7A3`    | Korean                                                                     |
| Emoji (various blocks)    | `U+1F300`-`U+1FAFF`  | Most modern emoji (Misc Symbols & Pictographs, Supplemental Symbols, etc.) |
| Supplementary Private Use | `U+F0000`-`U+10FFFD` | Reserved for private/app-specific use (e.g. some icon fonts)               |

## UTF-8 encoding basics

UTF-8 encodes each Unicode code point as 1-4 bytes, is backward-compatible with ASCII (every ASCII byte is valid, unchanged, UTF-8), and is self-synchronising (you can tell a byte's role without scanning from the start).

| Code point range     | Bytes | Byte pattern                          |
| :------------------- | :---: | :------------------------------------ |
| `U+0000`-`U+007F`    | 1     | `0xxxxxxx`                            |
| `U+0080`-`U+07FF`    | 2     | `110xxxxx 10xxxxxx`                   |
| `U+0800`-`U+FFFF`    | 3     | `1110xxxx 10xxxxxx 10xxxxxx`          |
| `U+10000`-`U+10FFFF` | 4     | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

The leading byte's bit pattern tells you how many bytes follow; every continuation byte starts with `10`, so it can never be mistaken for the start of a character — this is what lets you resynchronise mid-stream after corruption, and why you never need to scan backward far to find a character boundary.


### Example 1
```sh
# Show a character's UTF-8 byte sequence
echo -n "€" | xxd
# 00000000: e282 ac                                  ...
```

{copy label="Copy example 1"}echo -n "€" | xxd{/copy}


### Example 2
```sh
# Show the Unicode code point of a character
echo -n "€" | python3 -c "import sys; print(hex(ord(sys.stdin.read())))"
# 0x20ac
```

{copy label="Copy example 2"}echo -n "€" | python3 -c "import sys; print(hex(ord(sys.stdin.read())))"{/copy}

## Notes
{callout type="tip" title="Why UTF-8 won"}
It is ASCII-compatible (no re-encoding needed for English text), byte-order-independent (no BOM ambiguity like UTF-16 has), and compact for Latin scripts — which is why it's the dominant encoding for the web, source code, and most modern file formats.
{/callout}
