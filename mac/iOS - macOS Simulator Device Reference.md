---
theme: default
version: 1.0
tags: [xcode, simulator, ios, macos, reference]
---

# iOS / macOS Simulator Device Reference

The device/runtime catalogue behind Xcode's Simulator — device families, OS runtimes, and the `xcrun simctl` commands for driving simulators from the command line.

Pick a device family below to see its current OS family, minimum practical runtime, and a couple of representative devices - [**Last Updated: 2026-12-30**]

<div id="simPicker" class="refdeck-sim-picker" role="list"></div>
<div id="simDetail" class="refdeck-sim-detail" aria-live="polite"></div>

<style>
.refdeck-sim-picker {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5em;
  margin: 0.75em 0;
}
.refdeck-sim-chip {
  padding: 0.4em 0.85em;
  border-radius: 999px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  cursor: pointer;
  font-size: 0.95em;
}
.refdeck-sim-chip:hover,
.refdeck-sim-chip:focus-visible {
  background: rgba(127, 127, 127, 0.15);
}
.refdeck-sim-chip.active {
  background: rgba(127, 127, 127, 0.22);
  border-color: currentColor;
  font-weight: 600;
}
.refdeck-sim-detail {
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  padding: 0.85em 1em;
  min-height: 6.5em;
}
.refdeck-sim-detail dl {
  margin: 0;
  display: grid;
  grid-template-columns: max-content 1fr;
  gap: 0.3em 1em;
}
.refdeck-sim-detail dt {
  opacity: 0.7;
}
.refdeck-sim-detail dd {
  margin: 0;
}
</style>

<script>
(function () {
  var FAMILIES = [
    {
      id: "iphone",
      label: "iPhone",
      runtime: "iOS",
      minPractical: "iOS 26",
      examples: ["iPhone 17e", "iPhone 17", "iPhone 18 Pro Max"],
      simctlType: "com.apple.CoreSimulator.SimDeviceType.iPhone-18-Pro"
    },
    {
      id: "ipad",
      label: "iPad",
      runtime: "iPadOS",
      minPractical: "iPadOS 26",
      examples: ["iPad (A16)", "iPad Air 11-inch (M4)", "iPad Pro 13-inch (M5)"],
      simctlType: "com.apple.CoreSimulator.SimDeviceType.iPad-Pro-13-inch-M5-12GB"
    },
    {
      id: "watch",
      label: "Apple Watch",
      runtime: "watchOS",
      minPractical: "watchOS 26",
      examples: ["Apple Watch Series 12 (42mm)", "Apple Watch Ultra 4 (49mm)"],
      simctlType: "com.apple.CoreSimulator.SimDeviceType.Apple-Watch-Ultra-4-49mm"
    },
    {
      id: "tv",
      label: "Apple TV",
      runtime: "tvOS",
      minPractical: "tvOS 26",
      examples: ["Apple TV 4K (3rd generation)", "Apple TV 4K (4th generation)"],
      simctlType: "com.apple.CoreSimulator.SimDeviceType.Apple-TV-4K-4th-generation-4K"
    },
    {
      id: "vision",
      label: "Apple Vision Pro",
      runtime: "visionOS",
      minPractical: "visionOS 26",
      examples: ["Apple Vision Pro"],
      simctlType: "com.apple.CoreSimulator.SimDeviceType.Apple-Vision-Pro-4K"
    }
  ];

  var picker = document.getElementById("simPicker");
  var detail = document.getElementById("simDetail");

  function render(fam) {
    document.querySelectorAll(".refdeck-sim-chip").forEach(function (c) {
      c.classList.toggle("active", c.dataset.id === fam.id);
    });
    detail.innerHTML =
      "<dl>" +
      "<dt>Runtime</dt><dd>" + fam.runtime + "</dd>" +
      "<dt>Practical minimum</dt><dd>" + fam.minPractical + "</dd>" +
      "<dt>Example devices</dt><dd>" + fam.examples.join(", ") + "</dd>" +
      "<dt>Create with</dt><dd><code>xcrun simctl create \"My " + fam.label + "\" " + fam.simctlType + " [runtimeID]</code></dd>" +
      "</dl>";
  }

  FAMILIES.forEach(function (fam, i) {
    var chip = document.createElement("button");
    chip.type = "button";
    chip.className = "refdeck-sim-chip";
    chip.dataset.id = fam.id;
    chip.textContent = fam.label;
    chip.setAttribute("role", "listitem");
    chip.addEventListener("click", function () { render(fam); });
    picker.appendChild(chip);
    if (i === 0) render(fam);
  });
})();
</script>

## Device families & runtimes

| Family           | Runtime OS  | Typical devices                                                                        |
| :--------------- | :---------- | :------------------------------------------------------------------------------------- |
| iPhone           | iOS 27      | iPhone 17, iPhone 17e, iPhone Air, iPhone 18 Pro / Pro Max, iPhone Duo                 |
| iPad             | iPadOS 27   | iPad (A16), iPad mini (A20 Pro), iPad Air 11/13-inch (M4), iPad Pro 11/13-inch (M5)    |
| Apple Watch      | watchOS 27  | Apple Watch Series 12, Apple Watch SE 3, Apple Watch Ultra 4                           |
| Apple TV         | tvOS 27     | Apple TV 4K (2nd, 3rd and 4th generation)                                              |
| Apple Vision Pro | visionOS 27 | Apple Vision Pro                                                                       |
| Mac              | macOS 27    | Not simulated — a "Designed for iPad"/Catalyst app instead runs natively on a real Mac |

A **runtime** is a specific OS version's simulator support files (e.g. "iOS 27.2"); a **device type** is the hardware model (e.g. "iPhone 18 Pro"); a **device** (or "simulator") is a device type paired with a runtime, created once and reused — the thing that shows up in Xcode's device menu and `simctl list devices`.

## `xcrun simctl` — listing

| Command                               | Does                                               |
| :------------------------------------ | :------------------------------------------------- |
| `xcrun simctl list`                   | List devices, device types, and runtimes           |
| `xcrun simctl list devices`           | List created simulator devices, grouped by runtime |
| `xcrun simctl list devices available` | Same, excluding unavailable runtimes               |
| `xcrun simctl list devicetypes`       | List installable device types (hardware models)    |
| `xcrun simctl list runtimes`          | List installed OS runtimes                         |
| `xcrun simctl list -j`                | Any of the above as JSON                           |

## `xcrun simctl` — managing devices

| Command                                         | Does                                                |
| :---------------------------------------------- | :-------------------------------------------------- |
| `xcrun simctl create NAME DEVICETYPE [RUNTIME]` | Create a new simulator device                       |
| `xcrun simctl delete UDID`                      | Delete a device                                     |
| `xcrun simctl delete unavailable`               | Delete devices whose runtime is no longer installed |
| `xcrun simctl boot UDID`                        | Boot a device without opening the Simulator app UI  |
| `xcrun simctl shutdown UDID`                    | Shut a device down                                  |
| `xcrun simctl shutdown all`                     | Shut down every booted device                       |
| `xcrun simctl erase UDID`                       | Reset a device to factory state (wipes its data)    |
| `xcrun simctl clone UDID NEWNAME`               | Duplicate an existing device                        |

## `xcrun simctl` — working with an app

| Command                                         | Does                                 |
| :---------------------------------------------- | :----------------------------------- |
| `xcrun simctl install UDID PATH.app`            | Install a built `.app` onto a device |
| `xcrun simctl uninstall UDID BUNDLE_ID`         | Remove an installed app              |
| `xcrun simctl launch UDID BUNDLE_ID`            | Launch an installed app              |
| `xcrun simctl terminate UDID BUNDLE_ID`         | Force-quit a running app             |
| `xcrun simctl openurl UDID "myapp://..."`       | Open a URL (deep link) on a device   |
| `xcrun simctl io UDID screenshot out.png`       | Take a screenshot                    |
| `xcrun simctl io UDID recordVideo out.mov`      | Record video (Ctrl-C to stop)        |
| `xcrun simctl push UDID BUNDLE_ID payload.apns` | Simulate a push notification         |

`UDID` can be a device's UUID, or the shorthand `booted` to mean "whichever device is currently booted."

```bash
xcrun simctl boot "iPhone 18 Pro"
xcrun simctl install booted build/RefDeck.app
xcrun simctl launch booted com.thoughtasylum.refdeck
```

## Notes

- Simulator runtimes install separately from Xcode itself — Xcode → Settings → Platforms (or `xcodebuild -downloadPlatform iOS`) — so a fresh Xcode install may have zero runtimes until one is downloaded.
- "Designed for iPad"/Mac Catalyst apps run natively on Apple silicon Macs, not inside a simulated iPad — there's no Mac entry in the simulator's own device list for that reason.
