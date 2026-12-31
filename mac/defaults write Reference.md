---
theme: default
version: 1.0
tags: [macos, defaults, preferences, cli, reference]
plugins: [com.thoughtasylum.callout]
---

# `defaults write` Reference

The CLI for reading and writing macOS's per-app preference plists (`~/Library/Preferences/`) directly, bypassing whatever settings UI (or lack of one) an app provides.

{callout type="warning" title="Back up first"}
`defaults` writes straight into a preference plist with no undo. For anything beyond a quick, well-known toggle, read the current value first (`defaults read DOMAIN KEY`) so you can restore it, and quit the app before you write — a running app can silently overwrite your change with its own cached in-memory prefs. `killall cfprefsd` flushes the preferences cache, but is no substitute for quitting the app.
{/callout}

## Syntax

```bash
defaults read   [DOMAIN [KEY]]        # print the whole domain, or one key
defaults write  DOMAIN KEY VALUE      # set a key (creates the domain/key if missing)
defaults delete DOMAIN [KEY]          # remove a key, or the whole domain
defaults find   WORD                  # search every domain for a matching key/value
```

`DOMAIN` is normally a reverse-DNS bundle identifier (`com.apple.finder`), a path to a plist file, or `NSGlobalDomain` for the systemwide domain every Cocoa app reads.

## Value type flags

`write` needs a type flag whenever the value isn't a bare string:

| Flag         | Type                        | Example                                                                    |
| :----------- | :-------------------------- | :------------------------------------------------------------------------- |
| *(none)*     | string                      | `defaults write com.example.app Username "alice"`                          |
| `-bool`      | boolean                     | `defaults write com.example.app ShowHidden -bool true`                     |
| `-int`       | integer                     | `defaults write com.example.app RetryCount -int 5`                         |
| `-float`     | floating point              | `defaults write com.example.app Scale -float 1.5`                          |
| `-string`    | string (explicit)           | `defaults write com.example.app Theme -string "dark"`                      |
| `-array`     | array                       | `defaults write com.example.app Tags -array "a" "b" "c"`                   |
| `-array-add` | append to an existing array | `defaults write com.example.app Tags -array-add "d"`                       |
| `-dict`      | dictionary                  | `defaults write com.example.app Sizes -dict small 1 large 3`               |
| `-date`      | date                        | `defaults write com.example.app LastRun -date "2024-01-01 00:00:00 +0000"` |

{callout type="note"}
`-bool` accepts `true`/`false` or `yes`/`no`, but not `1`/`0`. Even so, `defaults read` shows the result as `1`/`0`.
{/callout}

## Common domains

| Domain                                              | Covers                                                                        |
| :-------------------------------------------------- | :---------------------------------------------------------------------------- |
| `NSGlobalDomain` (alias `-g`)                       | Systemwide AppKit defaults — text/keyboard behaviour every Cocoa app inherits |
| `com.apple.finder`                                  | Finder window/view options                                                    |
| `com.apple.dock`                                    | Dock size, position, autohide, Mission Control behaviour                      |
| `com.apple.screencapture`                           | Screenshot save location, format, shadow                                      |
| `com.apple.Safari`                                  | Safari preferences                                                            |
| `com.apple.menuextra.clock`                         | Menu bar clock format                                                         |
| `com.apple.spaces` / `com.apple.dock` (Spaces keys) | Mission Control / Spaces behaviour                                            |
| `com.apple.AppleMultitouchTrackpad`                 | Trackpad gesture settings                                                     |
| Any `com.example.yourapp`                           | Whatever a third-party app happens to store there                             |

{callout type="tip"}
Not sure of an app's domain? `defaults domains` lists every domain with a saved preference file, and `ls ~/Library/Preferences/*.plist` shows the files directly — the filename minus `.plist` is the domain.
{/callout}

## A curated table of popular (safe, reversible) tweaks

Most take effect immediately or after `killall Finder`/`killall Dock` — restart the affected app, not the whole Mac.

| What it does                           | Command                                                                                                                                                 | Undo                                                            |
| :------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------- |
| Show hidden files in Finder            | `defaults write com.apple.finder AppleShowAllFiles -bool true && killall Finder`                                                                        | Same command with `false`                                       |
| Show full path in Finder title bar     | `defaults write com.apple.finder _FXShowPosixPathInTitle -bool true && killall Finder`                                                                  | Same with `false`                                               |
| Disable window-open/close animations   | `defaults write NSGlobalDomain NSAutomaticWindowAnimationsEnabled -bool false`                                                                          | Same with `true`                                                |
| Save screenshots as JPG instead of PNG | `defaults write com.apple.screencapture type -string "jpg"`                                                                                             | `defaults delete com.apple.screencapture type`                  |
| Change screenshot save location        | `mkdir -p "$HOME/Desktop/Screenshots" && defaults write com.apple.screencapture location -string "$HOME/Desktop/Screenshots" && killall SystemUIServer` | `defaults delete com.apple.screencapture location`              |
| Disable the Dock's autohide delay      | `defaults write com.apple.dock autohide-delay -float 0 && killall Dock`                                                                                 | `defaults delete com.apple.dock autohide-delay && killall Dock` |
| Expand save panels by default          | `defaults write NSGlobalDomain NSNavPanelExpandedStateForSaveMode -bool true`                                                                           | Same with `false`                                               |
| Expand print panels by default         | `defaults write NSGlobalDomain PMPrintingExpandedStateForPrint -bool true`                                                                              | Same with `false`                                               |
| Disable "natural" scroll direction     | `defaults write NSGlobalDomain com.apple.swipescrolldirection -bool false`                                                                              | Same with `true`                                                |
| Faster key repeat (lower = faster)     | `defaults write NSGlobalDomain KeyRepeat -int 2`                                                                                                        | `defaults delete NSGlobalDomain KeyRepeat`                      |

{callout type="danger" title="NSGlobalDomain is shared"}
Every Cocoa app on the Mac reads `NSGlobalDomain`. A key that fixes one app's behaviour can change it for all of them — test on a key you understand, and know the undo command before you run the write.
{/callout}

## After writing

```bash
killall Finder          # Finder-related changes
killall Dock            # Dock/Mission Control changes
killall SystemUIServer  # menu bar extras
killall cfprefsd        # force-flush the preferences cache generally
```

Some keys (login window, some security settings) need a full logout/restart to take effect — there's no universal "reload everything" command.
