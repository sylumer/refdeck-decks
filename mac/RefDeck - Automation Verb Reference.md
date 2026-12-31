---
theme: default
version: 1.0
tags: [refdeck, automation, meta]
---

# RefDeck — Automation Verb Reference

Last updated for RefDeck version 1.0.0.

## Core actions

| Action                            | RefDeck URL                         | Command Line Instruction              |
| :-------------------------------- | :---------------------------------- | :------------------------------------ |
| Open card by absolute path        | `refdeck://show?card=PATH`          | `refdeck open PATH`                   |
| Open card by deck + relative path | `refdeck://open?deck=NAME&path=REL` | `refdeck open --deck NAME --path REL` |
| Switch deck                       | `refdeck://deck?name=NAME`          | `refdeck deck NAME`                   |
| Show last opened card             | `refdeck://show-last`               | `refdeck show-last`                   |
| Close panel                       | `refdeck://close`                   | `refdeck close`                       |
| Toggle panel                      | `refdeck://toggle`                  | `refdeck toggle`                      |
| Show panel unconditionally        | —                                   | `refdeck show-panel`                  |
| Reveal current card in Finder     | `refdeck://reveal-card`             | `refdeck reveal-card`                 |
| Reveal current deck in Finder     | `refdeck://reveal-deck`             | `refdeck reveal-deck`                 |
| Reveal Plugins folder in Finder   | `refdeck://reveal-plugins`          | `refdeck reveal-plugins`              |
| Reveal Themes folder in Finder    | `refdeck://reveal-themes`           | `refdeck reveal-themes`               |
| Edit current card externally      | `refdeck://edit-card`               | `refdeck edit-card`                   |
| Quit                              | `refdeck://quit`                    | `refdeck quit`                        |

## Pin, dock & opacity

| Action            | RefDeck URL                                                           | Command Line Instruction                                                    |
| :---------------- | :-------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| Pin (stay on top) | `refdeck://pin`                                                       | `refdeck pin`                                                               |
| Unpin             | `refdeck://unpin`                                                     | `refdeck unpin`                                                             |
| Toggle pinned     | `refdeck://toggle-pin`                                                | `refdeck toggle-pin`                                                        |
| Dock the panel    | `refdeck://dock?edge=EDGE&position=POSITION&monitor=NAME&speed=SPEED` | `refdeck dock --edge EDGE --position POSITION --monitor NAME --speed SPEED` |
| Undock            | `refdeck://undock`                                                    | `refdeck undock`                                                            |
| Toggle docking    | `refdeck://toggle-dock`                                               | `refdeck toggle-dock`                                                       |
| Set opacity       | `refdeck://opacity?active=N&inactive=N`                               | `refdeck opacity --active N --inactive N`                                   |

Anything you leave out keeps its current setting.

- **Edge**: `left` / `right` / `top` / `bottom`
- **Position**: `start` / `centre` / `end`
- **Monitor**: a name from `refdeck list-monitors`, or `main`
- **Speed**: `slow` / `normal` / `fast`
- **Opacity**: a whole percentage from 30 to 100

## Favourites & recent cards

Slots are `1` to `9`, then `0` for the tenth.

| Action                   | RefDeck URL                                            | Command Line Instruction                            |
| :----------------------- | :----------------------------------------------------- | :-------------------------------------------------- |
| Show favourites pop-up   | `refdeck://favourites`                                 | `refdeck favourites`                                |
| Open a favourite         | `refdeck://favourite?slot=N`                           | `refdeck open-favourite N`                          |
| Assign a favourite       | `refdeck://favourite-assign?slot=N&deck=NAME&path=REL` | `refdeck assign-favourite N --deck NAME --path REL` |
| Clear a favourite        | `refdeck://favourite-clear?slot=N`                     | `refdeck clear-favourite N`                         |
| List favourites          | —                                                      | `refdeck list-favourites --format FORMAT`           |
| Show recent cards pop-up | `refdeck://recent-cards`                               | `refdeck recent-cards`                              |
| Open a recent card       | `refdeck://recent-card?slot=N`                         | `refdeck open-recent-card N`                        |
| List recent cards        | —                                                      | `refdeck list-recent-cards --format FORMAT`         |

**`--format`**: `names` (default) / `paths` / `json` / `alfred`. The URLs ask before they replace or clear a favourite. The CLI never does.

## Make cards

| Action                      | RefDeck URL                                                  | Command Line Instruction                                         |
| :-------------------------- | :----------------------------------------------------------- | :--------------------------------------------------------------- |
| Add card from the clipboard | `refdeck://add-card?deck=NAME&folder=REL&title=TITLE`        | `refdeck add-card --deck NAME --folder REL --title TITLE`        |
| Add card from a file        | —                                                            | `refdeck add-card --file PATH --deck NAME`                       |
| Add card from piped text    | —                                                            | `refdeck add-card --stdin --type markdown --deck NAME`           |
| Take screenshot card        | `refdeck://screenshot-card?deck=NAME&folder=REL&title=TITLE` | `refdeck screenshot-card --deck NAME --folder REL --title TITLE` |

- `--type` is `markdown` (default), `html` or `rtf`, and only works with `--stdin`.
- `--temporary` shows the result as the Scratch card instead of saving it. For a screenshot URL, use `temporary=1`.
- The `add-card` URL always shows the destination prompt, so a link can't save your clipboard without you seeing it. The CLI only prompts if you leave out the deck.
- Screenshot cards need **Take Screenshot Card** turned on in **Settings → Screenshots**.

## Export & print the current card

| Action                                       | Command Line Instruction       |
| :------------------------------------------- | :----------------------------- |
| Print the rendered HTML to the terminal      | `refdeck rendered-html`        |
| Save as HTML in Downloads                    | `refdeck export-html FILENAME` |
| Save as PDF in Downloads                     | `refdeck export-pdf FILENAME`  |
| Print on the default printer, with no dialog | `refdeck print-card`           |

## Install (async downloads)

| Action                                                | RefDeck URL                                | Command Line Instruction                   |
| :---------------------------------------------------- | :----------------------------------------- | :----------------------------------------- |
| Install theme from HTTPS ZIP                          | `refdeck://install?theme=URL&folder=NAME`  | `refdeck install-theme URL --folder NAME`  |
| Install card(s) from HTTPS .md/.markdown/.mmd or .zip | `refdeck://install?card=URL`               | `refdeck install-card URL`                 |
| Install plugin from HTTPS ZIP                         | `refdeck://install?plugin=URL&folder=NAME` | `refdeck install-plugin URL --folder NAME` |
| Install a whole deck from HTTPS ZIP                   | `refdeck://install?deck=URL&name=NAME`     | —                                          |

`folder` is only needed when a ZIP holds several themes, plugins or decks. For a deck, add `&folder=NAME` to the URL.

A URL returns immediately, and success or failure shows as an alert in RefDeck. The CLI waits for the download, then prints the installed theme name, file path or plugin name, or exits with an error. It never prompts: a theme or plugin with the same id is replaced, but a different theme with the same name makes the install fail. A card is saved into the active deck's root, with a number added if the name is taken (`README.md`, `README 2.md`, ...).

## Plugins & themes

| Action                       | RefDeck URL                      | Command Line Instruction    |
| :--------------------------- | :------------------------------- | :-------------------------- |
| Enable a plugin              | `refdeck://plugin-enable?id=ID`  | `refdeck enable-plugin ID`  |
| Disable a plugin             | `refdeck://plugin-disable?id=ID` | `refdeck disable-plugin ID` |
| Toggle a plugin              | `refdeck://plugin-toggle?id=ID`  | `refdeck toggle-plugin ID`  |
| List installed plugins       | —                                | `refdeck list-plugins`      |
| List installed themes        | —                                | `refdeck list-themes`       |
| Set the current card's theme | —                                | `refdeck set-theme NAME`    |

A plugin's id looks like `com.thoughtasylum.math`. Leave out the theme name, or use `default`, to go back to the default theme.

## Web server

| Action                    | RefDeck URL                          | Command Line Instruction               |
| :------------------------ | :----------------------------------- | :------------------------------------- |
| Set mode                  | `refdeck://webserver-mode?mode=MODE` | `refdeck web-server mode MODE`         |
| Start (current mode)      | `refdeck://webserver-start`          | `refdeck web-server enable`            |
| Stop                      | `refdeck://webserver-stop`           | `refdeck web-server disable`           |
| Toggle on/off             | `refdeck://webserver-toggle`         | `refdeck web-server toggle`            |
| Get status, mode and port | —                                    | `refdeck web-server status`            |
| Copy an address           | —                                    | `refdeck web-server copy-address KIND` |

**Mode**: `off` / `parallel` / `synced` / `solo`. **Kind**: `ip` / `hostname` / `tailscale`.

## Reads ("get" commands)

| Action                    | Command Line Instruction                             |
| :------------------------ | :--------------------------------------------------- |
| Current card name / path  | `refdeck current-card` / `refdeck current-card-path` |
| Current deck name / path  | `refdeck current-deck` / `refdeck current-deck-path` |
| Current card's theme name | `refdeck current-theme`                              |
| Panel visibility          | `refdeck panel-visible`                              |
| Pinned state              | `refdeck pinned`                                     |
| Docking state             | `refdeck dock-status`                                |
| Connected monitors        | `refdeck list-monitors`                              |
| Panel opacity             | `refdeck opacity`                                    |
| Plugins folder path       | `refdeck plugins-folder-path`                        |
| Themes folder path        | `refdeck themes-folder-path`                         |

These have no `refdeck://` URL form, because a URL can't hand anything back. Use the CLI, AppleScript or Shortcuts instead.

## Search & Scan

**Search** looks at names, paths and `#tags`. **Scan** looks at the text inside cards, and lists matches from the active deck higher. Both cover every deck, and match your words in any order.

| Action                         | RefDeck URL                   | Command Line Instruction                                        |
| :----------------------------- | :---------------------------- | :-------------------------------------------------------------- |
| Show Search pop-up, pre-filled | `refdeck://search?query=TEXT` | `refdeck search TEXT`                                           |
| Search, formatted output       | —                             | `refdeck search TEXT --scope SCOPE --deck NAME --format FORMAT` |
| Show Scan pop-up, pre-filled   | `refdeck://scan?query=TEXT`   | `refdeck scan TEXT`                                             |
| Scan, formatted output         | —                             | `refdeck scan TEXT --format FORMAT`                             |

- **Search `--scope`**: `everything` (default) / `decks` / `cards`. `--deck` only works with `cards`.
- **Search `--format`**: `names` / `paths` / `json` / `alfred`
- **Scan `--format`**: `names` / `paths` / `excerpts` / `json` / `alfred`

```bash
refdeck search git --scope cards --deck Work --format json
refdeck scan "npm install" --format excerpts
```

## Try it from a shell

```bash
open "refdeck://toggle"
open "refdeck://open?deck=My%20Deck&path=notes/cheatsheet.md"
open "refdeck://search?query=git"
open "refdeck://scan?query=npm%20install"
open "refdeck://dock?edge=left&position=start"
open "refdeck://install?plugin=https://example.com/plugin.zip"
```

## AppleScript, for reference

Every CLI subcommand runs an AppleScript command like these for you. In AppleScript, the `paths` format is called `name and path`.

```applescript
tell application "RefDeck"
    open deck card "cheatsheet.md" in deck "Work"
    get panel visible
    show panel
    set active of deck "Personal" to true
    search "git" scope cards in deck "Work" format json
    scan "npm install" format excerpts
    open favourite 3
    list recent cards format name and path
    set theme "Corkboard"
    toggle always on top
    dock panel edge "left" position "start" monitor "main" speed "fast"
    set inactive panel opacity to 60
    export rendered pdf "cheatsheet.pdf"
    add card in deck "Work" titled "Ports"
    set web server mode to synced
end tell
```

## Siri phrases

Say them exactly as shown, including any "in RefDeck" at the end:

| Phrase                                                      | Action              |
| :---------------------------------------------------------- | :------------------ |
| "Open a card in RefDeck" / "Open a card in DECK in RefDeck" | Open by deck + path |
| "Switch to DECK in RefDeck"                                 | Switch deck         |
| "Toggle RefDeck"                                            | Toggle panel        |
| "Search in RefDeck"                                         | Show Search pop-up  |
| "Scan in RefDeck"                                           | Show Scan pop-up    |
| "Open RefDeck favourite N"                                  | Open a favourite    |
| "Open RefDeck recent card N"                                | Open a recent card  |

Nearly everything else on this card is also an action in the Shortcuts app, without a Siri phrase. The exceptions are show panel, installing a whole deck, and listing, reading or setting themes.

## Notes

- `open?deck=&path=` finds a missing extension for you. It tries `.md`, `.mmd`, then `.markdown`. `show?card=` needs the full path, including the extension.
- The first time you open a card from a folder RefDeck can't read yet, it asks you to allow that folder. The CLI waits for your answer.
- The first time you use the CLI, macOS asks whether Terminal can control RefDeck. Click **Allow**.
- The CLI exits with an error if something goes wrong, such as a deck name that doesn't exist. A URL can't tell you.
