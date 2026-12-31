---
theme: default
version: 1.0
tags: [macos, library, filesystem, troubleshooting, reference]
plugins: [com.thoughtasylum.kbd, com.thoughtasylum.callout]
---

# macOS Library Folder Map

`~/Library/` is where every app on the Mac keeps its settings, caches, and support files — the place to look when troubleshooting "this app is broken/stuck/won't remember my settings."

Select a folder below to see what lives in it and why.

{callout type="tip"}
Finder hides `~/Library/` by default. Reveal it once with Finder's **Go** menu while holding {kbd}OPT{/kbd}, or jump straight there with {kbd}CMD+SHIFT+G{/kbd} then typing `~/Library`.
{/callout}

---

<div id="libTree" class="refdeck-lib-tree" role="tree"></div>

<div id="libPanel" class="refdeck-lib-panel" aria-live="polite">
  <div id="libPanelPath" class="refdeck-lib-panel-path">Select a folder</div>
  <div id="libPanelDesc" class="refdeck-lib-panel-desc">Click any folder in the tree to see what lives there and why it matters for troubleshooting.</div>
</div>

<style>
.refdeck-lib-panel {
  margin: 0.5em 0 0.75em;
  padding: 0.7em 0.9em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.2);
  min-height: 4.5em;
}
.refdeck-lib-panel-path {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-weight: 700;
  font-size: 1.02em;
  word-break: break-all;
}
.refdeck-lib-panel-desc {
  margin-top: 0.35em;
  font-size: 0.92em;
  opacity: 0.9;
  line-height: 1.4;
}
.refdeck-lib-tree {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 0.5em;
}
.refdeck-lib-folder {
  display: flex;
  align-items: center;
  gap: 0.5em;
  padding: 0.6em 0.7em;
  border-radius: 8px;
  border: 1px solid rgba(127, 127, 127, 0.25);
  background: rgba(127, 127, 127, 0.05);
  cursor: pointer;
  font-size: 0.92em;
  line-height: 1.25;
}
.refdeck-lib-folder:hover,
.refdeck-lib-folder:focus-visible {
  background: rgba(127, 127, 127, 0.14);
  outline: none;
}
.refdeck-lib-folder.selected {
  border-color: rgba(59, 130, 246, 0.7);
  background: rgba(59, 130, 246, 0.14);
  font-weight: 600;
}
.refdeck-lib-folder-icon {
  font-size: 1.3em;
  flex-shrink: 0;
}
</style>

<script>
(function () {
  var FOLDERS = [
    ["Application Support", "📦",
      "General-purpose storage for an app's own data that isn't a simple key/value preference — databases, downloaded resources, custom themes/plugins, licence state. Path is usually <code>~/Library/Application Support/&lt;App Name or Bundle ID&gt;/</code>. Safe to delete an app's subfolder to reset it to a fresh-install state, but you'll lose any saved data/settings stored there."],
    ["Preferences", "⚙️",
      "Per-app settings as <code>.plist</code> files, one per bundle identifier (e.g. <code>com.apple.finder.plist</code>). Backs the defaults CLI directly — deleting or renaming one resets that app's settings to defaults on next launch. cfprefsd caches these in memory, so an app must be quit before you edit/delete its plist, or the running app can overwrite your change on quit."],
    ["Caches", "🗑️",
      "Regenerable data an app rebuilds automatically if it's missing - thumbnails, compiled shaders, downloaded assets kept for speed. Always safe to delete (worst case: the app is slower or re-downloads something the next time it needs it), which makes it the first place to clear when troubleshooting a corrupted-cache issue or reclaiming disk space."],
    ["Containers", "🔒",
      "Home for sandboxed apps (most Mac App Store apps, and any app opting into App Sandbox). Each sandboxed app gets its own private mini-filesystem here at <code>~/Library/Containers/&lt;Bundle ID&gt;/</code>, itself containing that app's own <code>Library/</code> (with its own Application Support, Preferences, Caches, etc.) - the OS enforces that the app can't see outside this box without an explicit entitlement or user-granted access."],
    ["LaunchAgents", "⏱️",
      "Per-user job definitions (<code>.plist</code> files) for launchd - background helpers, sync agents, update checkers that a user-installed app registers to run at login, on an interval, or on a schedule. Each plist says what to run and when. A misbehaving background helper eating CPU is often traced back to a stray file here."],
    ["Logs", "📋",
      "Text log files apps choose to write for their own diagnostics, viewable in Console.app under the matching path. Distinct from macOS's unified system log (accessed via the log command or Console's live stream) - this folder is only for apps that opt to write plain log files here rather than (or in addition to) the unified logging system."]
  ];

  var tree = document.getElementById("libTree");
  var panelPath = document.getElementById("libPanelPath");
  var panelDesc = document.getElementById("libPanelDesc");

  FOLDERS.forEach(function (f) {
    var name = f[0], icon = f[1], desc = f[2];
    var el = document.createElement("div");
    el.className = "refdeck-lib-folder";
    el.setAttribute("role", "treeitem");
    el.setAttribute("tabindex", "0");
    el.innerHTML = '<span class="refdeck-lib-folder-icon">' + icon + '</span><span>' + name + '</span>';
    el.addEventListener("click", function () {
      document.querySelectorAll(".refdeck-lib-folder.selected").forEach(function (n) {
        n.classList.remove("selected");
      });
      el.classList.add("selected");
      panelPath.textContent = "~/Library/" + name + "/";
      panelDesc.innerHTML = desc; // HTML, so write literal < > as &lt; &gt; in FOLDERS
    });
    el.addEventListener("keydown", function (e) {
      if (e.key === "Enter" || e.key === " ") {
        e.preventDefault();
        el.click();
      }
    });
    tree.appendChild(el);
  });

  tree.firstChild.click();
})();
</script>

---

## User vs. system Library

Everything above is under `~/Library/` (your home folder) — settings and data for *your* account only. There's a parallel, mostly-analogous structure at `/Library/` (no `~`), used for things installed for every user on the Mac (system-wide fonts, system-wide LaunchDaemons, some Application Support entries shared across accounts). When troubleshooting, check `~/Library/` first — it covers the overwhelming majority of per-app issues.

## Other subfolders worth knowing

| Folder                                                        | What's there                                                                                          |
| :------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------- |
| `~/Library/Fonts/`                                            | Fonts installed for your account only (vs. system-wide `/Library/Fonts/`)                             |
| `~/Library/Containers/com.apple.Safari/Data/Library/Cookies/` | Safari's cookie store                                                                                 |
| `~/Library/Saved Application State/`                          | Per-app window/tab restoration state (the thing that reopens your windows after a crash or relaunch)  |
| `~/Library/Group Containers/`                                 | Shared sandbox storage for apps from the same developer (e.g. an app and its extensions sharing data) |
| `~/Library/Mail/`, `~/Library/Messages/`, etc.                | Local data stores for Apple's own bundled apps                                                        |

{callout type="warning"}
Never delete `~/Library` itself, or move/rename the whole folder — many apps (and macOS itself) assume it exists at a fixed path. Delete individual subfolders/files inside it when troubleshooting a specific app, not the container.
{/callout}
