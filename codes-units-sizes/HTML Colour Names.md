---
theme: default
version: 1.0
tags: [css, html, colour, reference]
---

# HTML Colour Names

The 148 [CSS extended colour keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color) (the standard "HTML colour names" — includes X11/SVG names plus `rebeccapurple`).

Hover (or tab to, via keyboard) a swatch below to see it enlarged with its name and hex code — or switch to click mode to select a swatch and copy its name or hex code.

<div id="colourNamePreview" class="refdeck-colour-preview" aria-live="polite">
  <div id="colourNamePreviewSwatch" class="refdeck-colour-preview-swatch"></div>
  <div class="refdeck-colour-preview-text">
    <div id="colourNamePreviewName" class="refdeck-colour-preview-name">Hover a swatch</div>
    <div id="colourNamePreviewHex" class="refdeck-colour-preview-hex">&nbsp;</div>
    <div id="colourNamePreviewActions" class="refdeck-colour-preview-actions" hidden>
      <button type="button" id="colourCopyNameBtn" class="refdeck-colour-copy-btn">Copy name</button>
      <button type="button" id="colourCopyHexBtn" class="refdeck-colour-copy-btn">Copy hex</button>
    </div>
  </div>
  <label class="refdeck-colour-mode-toggle">
    <input type="checkbox" id="colourModeToggle" class="refdeck-colour-toggle-input" />
    <span class="refdeck-colour-toggle-row">
      <span class="refdeck-colour-toggle-track"><span class="refdeck-colour-toggle-thumb"></span></span>
      <span class="refdeck-colour-toggle-text-main">Toggle Hover /<br>Click Mode</span>
    </span>
    <span class="refdeck-colour-toggle-text-sub">This enables options to copy the colour.</span>
  </label>
</div>

<div id="colourNameGrid" class="refdeck-colour-grid" role="list"></div>

<style>
input.colourModeToggle {
  font-size: 2.2em;
}

.refdeck-colour-preview {
  display: flex;
  align-items: center;
  gap: 1em;
  margin: 0.5em 0 1em;
  padding: 0.6em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  min-height: 84px;
}
.refdeck-colour-preview-swatch {
  width: 72px;
  height: 72px;
  flex-shrink: 0;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.15);
  border: 1px solid rgba(127, 127, 127, 0.25);
  transition: background-color 0.05s ease;
}
.refdeck-colour-preview-name {
  font-weight: 600;
  font-size: 1.1em;
  text-transform: capitalize;
}
.refdeck-colour-preview-hex {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  opacity: 0.75;
}
.refdeck-colour-preview-actions {
  display: flex;
  gap: 0.5em;
  margin-top: 0.5em;
}
.refdeck-colour-preview-actions[hidden] {
  display: none;
}
.refdeck-colour-copy-btn {
  font: inherit;
  font-size: 0.85em;
  padding: 0.25em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.1);
  cursor: pointer;
  min-width: 6.5em;
}
.refdeck-colour-copy-btn:hover,
.refdeck-colour-copy-btn:focus-visible {
  background: rgba(127, 127, 127, 0.2);
}
.refdeck-colour-mode-toggle {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.35em;
  margin-left: auto;
  padding-left: 1em;
  max-width: 13em;
  font-size: 1em;
  line-height: 1.2;
  cursor: pointer;
  flex-shrink: 0;
  align-self: center;
}
.refdeck-colour-toggle-row {
  display: flex;
  align-items: center;
  gap: 0.5em;
}
.refdeck-colour-toggle-input {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}
.refdeck-colour-toggle-track {
  position: relative;
  width: 36px;
  height: 20px;
  border-radius: 10px;
  background: rgba(127, 127, 127, 0.4);
  flex-shrink: 0;
  transition: background-color 0.15s ease;
}
.refdeck-colour-toggle-thumb {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.35);
  transition: transform 0.15s ease;
}
.refdeck-colour-toggle-input:checked + .refdeck-colour-toggle-row .refdeck-colour-toggle-track {
  background: #3b82f6;
}
.refdeck-colour-toggle-input:checked + .refdeck-colour-toggle-row .refdeck-colour-toggle-thumb {
  transform: translateX(16px);
}
.refdeck-colour-toggle-input:focus-visible + .refdeck-colour-toggle-row .refdeck-colour-toggle-track {
  outline: 2px solid rgba(127, 127, 127, 0.6);
  outline-offset: 2px;
}
.refdeck-colour-toggle-text-main {
  opacity: 0.85;
}
.refdeck-colour-toggle-text-sub {
  padding-top: 0.5em;
  opacity: 0.65;
  font-size: 0.9em;
}
.refdeck-colour-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(28px, 1fr));
  gap: 4px;
}
.refdeck-colour-swatch {
  aspect-ratio: 1 / 1;
  border-radius: 4px;
  border: 1px solid rgba(127, 127, 127, 0.25);
  cursor: pointer;
  padding: 0;
  min-width: 24px;
}
.refdeck-colour-swatch:hover,
.refdeck-colour-swatch:focus-visible {
  outline: 2px solid rgba(127, 127, 127, 0.6);
  outline-offset: 1px;
  transform: scale(1.15);
  position: relative;
  z-index: 1;
}
</style>

<script>
(function () {
  var COLOURS = [
    ["aliceblue","#F0F8FF"],["antiquewhite","#FAEBD7"],["aqua","#00FFFF"],["aquamarine","#7FFFD4"],
    ["azure","#F0FFFF"],["beige","#F5F5DC"],["bisque","#FFE4C4"],["black","#000000"],
    ["blanchedalmond","#FFEBCD"],["blue","#0000FF"],["blueviolet","#8A2BE2"],["brown","#A52A2A"],
    ["burlywood","#DEB887"],["cadetblue","#5F9EA0"],["chartreuse","#7FFF00"],["chocolate","#D2691E"],
    ["coral","#FF7F50"],["cornflowerblue","#6495ED"],["cornsilk","#FFF8DC"],["crimson","#DC143C"],
    ["cyan","#00FFFF"],["darkblue","#00008B"],["darkcyan","#008B8B"],["darkgoldenrod","#B8860B"],
    ["darkgray","#A9A9A9"],["darkgreen","#006400"],["darkgrey","#A9A9A9"],["darkkhaki","#BDB76B"],
    ["darkmagenta","#8B008B"],["darkolivegreen","#556B2F"],["darkorange","#FF8C00"],["darkorchid","#9932CC"],
    ["darkred","#8B0000"],["darksalmon","#E9967A"],["darkseagreen","#8FBC8F"],["darkslateblue","#483D8B"],
    ["darkslategray","#2F4F4F"],["darkslategrey","#2F4F4F"],["darkturquoise","#00CED1"],["darkviolet","#9400D3"],
    ["deeppink","#FF1493"],["deepskyblue","#00BFFF"],["dimgray","#696969"],["dimgrey","#696969"],
    ["dodgerblue","#1E90FF"],["firebrick","#B22222"],["floralwhite","#FFFAF0"],["forestgreen","#228B22"],
    ["fuchsia","#FF00FF"],["gainsboro","#DCDCDC"],["ghostwhite","#F8F8FF"],["gold","#FFD700"],
    ["goldenrod","#DAA520"],["gray","#808080"],["green","#008000"],["greenyellow","#ADFF2F"],
    ["grey","#808080"],["honeydew","#F0FFF0"],["hotpink","#FF69B4"],["indianred","#CD5C5C"],
    ["indigo","#4B0082"],["ivory","#FFFFF0"],["khaki","#F0E68C"],["lavender","#E6E6FA"],
    ["lavenderblush","#FFF0F5"],["lawngreen","#7CFC00"],["lemonchiffon","#FFFACD"],["lightblue","#ADD8E6"],
    ["lightcoral","#F08080"],["lightcyan","#E0FFFF"],["lightgoldenrodyellow","#FAFAD2"],["lightgray","#D3D3D3"],
    ["lightgreen","#90EE90"],["lightgrey","#D3D3D3"],["lightpink","#FFB6C1"],["lightsalmon","#FFA07A"],
    ["lightseagreen","#20B2AA"],["lightskyblue","#87CEFA"],["lightslategray","#778899"],["lightslategrey","#778899"],
    ["lightsteelblue","#B0C4DE"],["lightyellow","#FFFFE0"],["lime","#00FF00"],["limegreen","#32CD32"],
    ["linen","#FAF0E6"],["magenta","#FF00FF"],["maroon","#800000"],["mediumaquamarine","#66CDAA"],
    ["mediumblue","#0000CD"],["mediumorchid","#BA55D3"],["mediumpurple","#9370DB"],["mediumseagreen","#3CB371"],
    ["mediumslateblue","#7B68EE"],["mediumspringgreen","#00FA9A"],["mediumturquoise","#48D1CC"],["mediumvioletred","#C71585"],
    ["midnightblue","#191970"],["mintcream","#F5FFFA"],["mistyrose","#FFE4E1"],["moccasin","#FFE4B5"],
    ["navajowhite","#FFDEAD"],["navy","#000080"],["oldlace","#FDF5E6"],["olive","#808000"],
    ["olivedrab","#6B8E23"],["orange","#FFA500"],["orangered","#FF4500"],["orchid","#DA70D6"],
    ["palegoldenrod","#EEE8AA"],["palegreen","#98FB98"],["paleturquoise","#AFEEEE"],["palevioletred","#DB7093"],
    ["papayawhip","#FFEFD5"],["peachpuff","#FFDAB9"],["peru","#CD853F"],["pink","#FFC0CB"],
    ["plum","#DDA0DD"],["powderblue","#B0E0E6"],["purple","#800080"],["rebeccapurple","#663399"],
    ["red","#FF0000"],["rosybrown","#BC8F8F"],["royalblue","#4169E1"],["saddlebrown","#8B4513"],
    ["salmon","#FA8072"],["sandybrown","#F4A460"],["seagreen","#2E8B57"],["seashell","#FFF5EE"],
    ["sienna","#A0522D"],["silver","#C0C0C0"],["skyblue","#87CEEB"],["slateblue","#6A5ACD"],
    ["slategray","#708090"],["slategrey","#708090"],["snow","#FFFAFA"],["springgreen","#00FF7F"],
    ["steelblue","#4682B4"],["tan","#D2B48C"],["teal","#008080"],["thistle","#D8BFD8"],
    ["tomato","#FF6347"],["turquoise","#40E0D0"],["violet","#EE82EE"],["wheat","#F5DEB3"],
    ["white","#FFFFFF"],["whitesmoke","#F5F5F5"],["yellow","#FFFF00"],["yellowgreen","#9ACD32"]
  ];

  var grid = document.getElementById("colourNameGrid");
  var previewSwatch = document.getElementById("colourNamePreviewSwatch");
  var previewName = document.getElementById("colourNamePreviewName");
  var previewHex = document.getElementById("colourNamePreviewHex");
  var previewActions = document.getElementById("colourNamePreviewActions");
  var modeToggle = document.getElementById("colourModeToggle");
  var copyNameBtn = document.getElementById("colourCopyNameBtn");
  var copyHexBtn = document.getElementById("colourCopyHexBtn");

  var clickMode = false;
  var current = null;

  function placeholderText() {
    return clickMode ? "Click a swatch" : "Hover a swatch";
  }

  function show(name, hex) {
    current = { name: name, hex: hex };
    previewSwatch.style.backgroundColor = hex;
    previewName.textContent = name;
    previewHex.textContent = hex.toUpperCase();
    previewActions.hidden = !clickMode;
  }

  function copyText(text, btn) {
    var original = btn.textContent;
    function done(ok) {
      btn.textContent = ok ? "Copied!" : "Copy failed";
      setTimeout(function () { btn.textContent = original; }, 1200);
    }
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(function () { done(true); }, function () { done(false); });
    } else {
      try {
        var ta = document.createElement("textarea");
        ta.value = text;
        ta.style.position = "fixed";
        ta.style.opacity = "0";
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
        done(true);
      } catch (e) {
        done(false);
      }
    }
  }

  modeToggle.addEventListener("change", function () {
    clickMode = modeToggle.checked;
    if (current) {
      previewActions.hidden = !clickMode;
    } else {
      previewName.textContent = placeholderText();
      previewActions.hidden = true;
    }
  });

  copyNameBtn.addEventListener("click", function () {
    if (current) copyText(current.name, copyNameBtn);
  });
  copyHexBtn.addEventListener("click", function () {
    if (current) copyText(current.hex, copyHexBtn);
  });

  COLOURS.forEach(function (entry) {
    var name = entry[0];
    var hex = entry[1];
    var btn = document.createElement("button");
    btn.type = "button";
    btn.className = "refdeck-colour-swatch";
    btn.style.backgroundColor = hex;
    btn.setAttribute("role", "listitem");
    btn.setAttribute("aria-label", name + " " + hex);
    btn.title = name + " (" + hex + ")";
    btn.addEventListener("mouseenter", function () { if (!clickMode) show(name, hex); });
    btn.addEventListener("focus", function () { if (!clickMode) show(name, hex); });
    btn.addEventListener("click", function () { if (clickMode) show(name, hex); });
    grid.appendChild(btn);
  });
})();
</script>

## Notes

- `gray`/`grey`, `darkgray`/`darkgrey`, and the other spelling-variant pairs are genuinely duplicate colours in the spec — both spellings resolve to the same hex value.
- `rebeccapurple` (`#663399`) is the one modern addition to the list, added to CSS Color Module Level 4 in memory of Rebecca Meyer, Eric Meyer's daughter.
- These are the exact same keywords accepted anywhere a `<color>` value is valid in CSS (`color:`, `background:`, `border-color:`, SVG `fill`/`stroke`, etc.).
