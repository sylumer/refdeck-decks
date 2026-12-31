---
theme: default
version: 1.0
tags: [macos, uti, file-types, reference]
---

# Uniform Type Identifiers (UTI)

Apple's system for identifying *kinds* of data — files, clipboard payloads, drag-and-drop content — by an abstract, hierarchical identifier instead of a file extension. A UTI like `public.png` doesn't just mean ".png files"; it sits in a **conformance hierarchy** so code can ask "is this a kind of image?" without knowing every possible image format up front.

Click any node below to expand it and see what it means and what conforms to it.

<div id="utiPanel" class="refdeck-uti-panel" aria-live="polite">
  <div class="refdeck-uti-panel-id">Select a type</div>
  <div id="utiPanelDesc" class="refdeck-uti-panel-desc">Click any identifier in the tree to see its description and conformance chain here.</div>
  <div id="utiPanelChain" class="refdeck-uti-panel-chain"></div>
</div>

<div id="utiTree" class="refdeck-uti-tree" role="tree"></div>

<style>
.refdeck-uti-panel {
  margin: 0.5em 0 0.75em;
  padding: 0.7em 0.9em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.2);
  min-height: 4.5em;
}
.refdeck-uti-panel-id {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-weight: 700;
  font-size: 1.05em;
}
.refdeck-uti-panel-desc {
  margin-top: 0.3em;
  font-size: 0.92em;
  opacity: 0.9;
  line-height: 1.35;
}
.refdeck-uti-panel-chain {
  margin-top: 0.5em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.8em;
  opacity: 0.75;
  line-height: 1.6;
}
.refdeck-uti-panel-chain .refdeck-uti-chain-arrow {
  opacity: 0.5;
  margin: 0 0.3em;
}
.refdeck-uti-tree {
  border: 1px solid rgba(127, 127, 127, 0.2);
  border-radius: 8px;
  padding: 0.5em 0.5em 0.5em 0;
  background: rgba(127, 127, 127, 0.03);
}
.refdeck-uti-node {
  list-style: none;
}
.refdeck-uti-row {
  display: flex;
  align-items: center;
  gap: 0.4em;
  padding: 0.28em 0.5em;
  border-radius: 5px;
  cursor: pointer;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.88em;
}
.refdeck-uti-row:hover,
.refdeck-uti-row:focus-visible {
  background: rgba(127, 127, 127, 0.12);
  outline: none;
}
.refdeck-uti-row.selected {
  background: rgba(59, 130, 246, 0.18);
  font-weight: 600;
}
.refdeck-uti-twisty {
  display: inline-block;
  width: 1em;
  text-align: center;
  opacity: 0.6;
  transition: transform 0.1s ease;
  flex-shrink: 0;
}
.refdeck-uti-twisty.open {
  transform: rotate(90deg);
}
.refdeck-uti-twisty.leaf {
  visibility: hidden;
}
.refdeck-uti-conforms {
  opacity: 0.55;
  font-weight: 400;
  font-size: 0.85em;
}
.refdeck-uti-children {
  margin: 0;
  padding-left: 1.3em;
  border-left: 1px dashed rgba(127, 127, 127, 0.25);
  margin-left: 0.6em;
}
.refdeck-uti-children[hidden] {
  display: none;
}
</style>

<script>
(function () {
  // Illustrative subset of Apple's real UTI conformance tree - not exhaustive.
  // [id, description, examples/notes, children]
  // Each type sits under one parent it really conforms to; any other parents are named in its note.
  // [id, description, examples/notes, children]
  var ITEM = [
    "public.item", "A root abstract type for things with a physical form - files, directories, pasteboard items.",
    "Not every UTI conforms to it: public.content, public.archive and public.executable stand apart.",
    [
      ["public.data", "Generic 'a blob of bytes with a format' type. Most concrete file types conform to it.", "",
        [
          ["public.text", "Human-readable text content, any encoding.", "Base for plain text, markup and data formats. Also conforms to public.content.",
            [
              ["public.plain-text", "Text with no markup/styling.", "e.g. .txt files.",
                [
                  ["public.utf8-plain-text", "Plain text specifically UTF-8 encoded.", "The most common concrete text UTI in practice.", []],
                  ["public.source-code", "Text that's source code in some programming/scripting language.", "Editors use this to decide 'show line numbers, offer syntax highlighting'.",
                    [
                      ["public.script", "Source code that is run by an interpreter.", "",
                        [
                          ["public.shell-script", "A shell script (#!/bin/sh, #!/bin/bash, ...).", "", []]
                        ]
                      ]
                    ]
                  ]
                ]
              ],
              ["public.json", "JSON data.", "Conforms to public.text, but not to public.source-code.", []],
              ["public.xml", "XML data.", "", []]
            ]
          ],
          ["public.image", "Base type for raster/vector image formats.", "Spotlight's kind:image and NSImage-reading APIs key off this. Also conforms to public.content.",
            [
              ["public.png", "PNG image.", "Lossless, supports transparency.", []],
              ["public.jpeg", "JPEG image.", "Lossy, no transparency.", []],
              ["com.compuserve.gif", "GIF image.", "Note the com.compuserve.* reverse-DNS - a non-Apple-defined public type, contributed by the format's original owner.", []],
              ["public.svg-image", "SVG vector image.", "Also conforms to public.xml as a text-based format.", []]
            ]
          ],
          ["public.audiovisual-content", "Base type for anything with a time dimension - audio or video.", "Also conforms to public.content.",
            [
              ["public.movie", "Video content with a visual track.", "",
                [
                  ["public.mpeg-4", "MPEG-4 container (.mp4).", "",
                    [
                      ["com.apple.m4v-video", "Apple's MPEG-4 video variant (.m4v).", "", []]
                    ]
                  ]
                ]
              ],
              ["public.audio", "Audio-only content.", "",
                [
                  ["public.mp3", "MP3 audio.", "", []]
                ]
              ]
            ]
          ],
          ["com.pkware.zip-archive", "ZIP archive format.", "Also conforms to public.archive.",
            [
              ["public.zip-archive", "ZIP archive.", "", []]
            ]
          ]
        ]
      ],
      ["public.directory", "Anything that is a filesystem directory.", "",
        [
          ["public.folder", "An ordinary folder, as the Finder shows it.", "", []],
          ["com.apple.package", "A folder that Finder and apps treat as a single opaque file - a 'package'.", "The mechanism behind .app and similar 'file that's secretly a folder' types.",
            [
              ["com.apple.application-bundle", "A macOS app bundle (.app).", "Also conforms to com.apple.application, and through it public.executable.", []]
            ]
          ]
        ]
      ]
    ]
  ];

  var CONTENT = [
    "public.content", "A root abstract type for document-like content a user would open or view.",
    "Separate from public.item: text, images and audiovisual types conform to both this and public.data.",
    [
      ["public.composite-content", "Content that mixes kinds of data.", "",
        [
          ["com.adobe.pdf", "PDF document.", "Adobe-defined public type; also conforms to public.data.", []]
        ]
      ]
    ]
  ];

  var treeEl = document.getElementById("utiTree");
  var panelId = document.querySelector(".refdeck-uti-panel-id");
  var panelDesc = document.getElementById("utiPanelDesc");
  var panelChain = document.getElementById("utiPanelChain");

  function buildNode(node, chain) {
    var id = node[0], desc = node[1], note = node[2], children = node[3];
    var li = document.createElement("li");
    li.className = "refdeck-uti-node";

    var row = document.createElement("div");
    row.className = "refdeck-uti-row";
    row.setAttribute("role", "treeitem");
    row.setAttribute("tabindex", "0");

    var twisty = document.createElement("span");
    twisty.className = "refdeck-uti-twisty" + (children.length ? "" : " leaf");
    twisty.textContent = "▸";
    row.appendChild(twisty);

    var label = document.createElement("span");
    label.textContent = id;
    row.appendChild(label);

    if (children.length) {
      var count = document.createElement("span");
      count.className = "refdeck-uti-conforms";
      count.textContent = "(" + children.length + " conform" + (children.length === 1 ? "s" : "") + ")";
      row.appendChild(count);
    }

    li.appendChild(row);

    var childList = null;
    if (children.length) {
      childList = document.createElement("ul");
      childList.className = "refdeck-uti-children";
      childList.hidden = true;
      children.forEach(function (child) {
        childList.appendChild(buildNode(child, chain.concat(id)));
      });
      li.appendChild(childList);
    }

    function select() {
      document.querySelectorAll(".refdeck-uti-row.selected").forEach(function (n) {
        n.classList.remove("selected");
      });
      row.classList.add("selected");
      panelId.textContent = id;
      panelDesc.textContent = desc + (note ? " " + note : "");
      var fullChain = chain.concat(id);
      panelChain.innerHTML = fullChain.map(function (c, i) {
        return (i > 0 ? '<span class="refdeck-uti-chain-arrow">&rarr;</span>' : "") + c;
      }).join("");
    }

    row.addEventListener("click", function () {
      select();
      if (childList) {
        childList.hidden = !childList.hidden;
        twisty.classList.toggle("open", !childList.hidden);
      }
    });
    row.addEventListener("keydown", function (e) {
      if (e.key === "Enter" || e.key === " ") {
        e.preventDefault();
        row.click();
      }
    });

    return li;
  }

  var root = document.createElement("ul");
  root.className = "refdeck-uti-children";
  root.style.marginLeft = "0";
  root.style.paddingLeft = "0.3em";
  root.style.borderLeft = "none";
  root.appendChild(buildNode(ITEM, []));
  root.appendChild(buildNode(CONTENT, []));
  treeEl.appendChild(root);

  // Expand the root by default so the tree isn't empty-looking on first render.
  treeEl.querySelector(".refdeck-uti-row").click();
})();
</script>

## Declaring and importing types

Apps that introduce a new file format don't just pick an extension — they declare a UTI for it in their `Info.plist`, under one of two arrays:

| Key                          | Use it when...                                                                                                                                       |
| :--------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| `UTExportedTypeDeclarations` | Your app *owns* the format (you invented it) — declares the UTI to the system, along with which extensions/MIME types/conformance parents it maps to |
| `UTImportedTypeDeclarations` | Your app *consumes* a format it doesn't own, and the owner hasn't already declared it system-wide                                                    |

A declaration specifies `UTTypeIdentifier` (the UTI string), `UTTypeConformsTo` (parent UTI(s) — this is what builds the hierarchy), and `UTTypeTagSpecification` (the mapping to file extensions, MIME types, and/or OSTypes so the system can resolve a plain `.foo` file back to your UTI).

## Why this exists instead of just using extensions

- A file can conform to multiple ancestor types at once (a `.json` file is `public.json` **and** `public.text` **and** `public.data`) — code that only cares "is this text?" doesn't need a list of every text-like extension.
- The mapping from UTI to extension/MIME type is many-to-many and centrally registered, so a format isn't limited to one canonical extension, and apps agree on what a given file *is* regardless of which extension happens to be on it.
- Newer API (since Big Sur) generally prefers the Swift `UTType` struct over raw UTI strings, but the underlying identifiers and hierarchy are unchanged.

## Notes

- The tree above is a representative, illustrative subset for learning the mechanism — not the full system type registry, which has hundreds of entries.
- `public.*` identifiers are Apple/system-defined and can be used by any app; reverse-DNS identifiers like `com.adobe.pdf` or `com.compuserve.gif` are also "public" (openly documented, usable by anyone) despite the company-style prefix — that prefix just records who originally registered the type, not that it's private to them.
- A private, app-specific format should use your own reverse-DNS UTI (e.g.&nbsp;`com.example.myapp.project`), conforming to the most specific applicable public ancestor.
