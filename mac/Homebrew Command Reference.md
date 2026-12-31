---
theme: default
version: 1.0
tags: [homebrew, macos, cli, reference]
plugins: [com.thoughtasylum.collapse, com.thoughtasylum.callout]
---

# Homebrew Command Reference

The `brew` commands you actually type, grouped by where they sit in a package's lifecycle: finding it, installing it, keeping it current, and cleaning up after it. Covers formulae (CLI tools/libraries) and casks (GUI apps) together — most subcommands work on both.

## Find & inspect

| Command                      | Does                                                      |
|:-----------------------------|:----------------------------------------------------------|
| `brew search NAME`           | Search formulae and casks by name                         |
| `brew info NAME`             | Details on a formula/cask: version, dependencies, caveats |
| `brew deps NAME`             | List a formula's dependencies                             |
| `brew uses --installed NAME` | List installed formulae and casks that depend on `NAME`   |
| `brew list`                  | List installed formulae and casks                         |
| `brew list --cask`           | List installed casks                                      |
| `brew list --versions`       | Installed formulae with their versions                    |

## Install & remove

| Command                            | Does                                                                             |
| :--------------------------------- | :------------------------------------------------------------------------------- |
| `brew install NAME`                | Install a formula                                                                |
| `brew install --cask NAME`         | Install a cask (GUI app)                                                         |
| `brew reinstall NAME`              | Reinstall a formula from scratch                                                 |
| `brew uninstall NAME`              | Remove a formula                                                                 |
| `brew uninstall --cask NAME`       | Remove a cask                                                                    |
| `brew uninstall --zap --cask NAME` | Remove a cask plus its app-specific data (where the cask defines a `zap` stanza) |

## Update & upgrade

| Command             | Does                                                                                                |
|:--------------------|:----------------------------------------------------------------------------------------------------|
| `brew update`       | Update Homebrew itself and refresh the formula/cask index — does **not** upgrade anything installed |
| `brew outdated`     | List installed formulae and casks with newer versions available                                     |
| `brew upgrade`      | Upgrade all outdated, unpinned formulae and casks                                                   |
| `brew upgrade NAME` | Upgrade just one formula or cask                                                                    |
| `brew pin NAME`     | Prevent a formula from being upgraded by `brew upgrade`                                             |
| `brew unpin NAME`   | Allow it to be upgraded again                                                                       |

{callout type="tip" title="update vs. upgrade"}
`update` refreshes Homebrew's own metadata (what's available); `upgrade` installs newer versions of what you already have. Running `upgrade` without `update` first just uses whatever index was last fetched.
{/callout}

## Cleanup

| Command             | Does                                                            |
| :------------------ | :-------------------------------------------------------------- |
| `brew cleanup`      | Remove old versions and cached downloads for installed formulae |
| `brew cleanup NAME` | Clean up just one formula                                       |
| `brew cleanup -n`   | Dry run — show what would be removed without removing it        |
| `brew doctor`       | Diagnose common Homebrew configuration problems                 |
| `brew missing`      | List formulae with missing dependencies                         |

## Taps (third-party sources)

| Command                | Does                               |
| :--------------------- | :--------------------------------- |
| `brew tap`             | List currently tapped repositories |
| `brew tap USER/REPO`   | Add a third-party tap              |
| `brew untap USER/REPO` | Remove a tap                       |

## Services (background daemons)

`brew services` manages formulae that ship a launchd (macOS) service definition — databases, mail servers, and the like.

| Command                      | Does                                                          |
| :--------------------------- | :------------------------------------------------------------ |
| `brew services list`         | Show every known service and its running state                |
| `brew services start NAME`   | Start a service now and register it to launch at login        |
| `brew services stop NAME`    | Stop it and unregister                                        |
| `brew services restart NAME` | Stop then start                                               |
| `brew services run NAME`     | Start a service just for this session, without registering it |

## Brewfile (`brew bundle`)

A Brewfile declares the formulae, casks, and taps a machine needs, so a new Mac (or a teammate) can reproduce your setup in one command.

```ruby
brew "git"
brew "node"
cask "visual-studio-code"
mas "Xcode", id: 497799835
```

| Command                       | Does                                                                                |
|:------------------------------|:------------------------------------------------------------------------------------|
| `brew bundle dump`            | Write a `Brewfile` from what's currently installed                                  |
| `brew bundle install`         | Install everything listed in a `Brewfile` in the current directory                  |
| `brew bundle check`           | Report whether everything in the `Brewfile` is already satisfied                    |
| `brew bundle cleanup`         | List anything installed but *not* in the `Brewfile`, and ask before uninstalling it |
| `brew bundle cleanup --force` | Uninstall it without asking                                                         |

{collapse label="Example: brew bundle install output"}
```text
Using git
Installing node
Installing visual-studio-code
Installing Xcode
`brew bundle` complete. 4 Brewfile dependencies now installed.
```
{/collapse}

## Notes

- The separate `brew cask` subcommand from older tutorials was disabled in Homebrew 2.7.0 (December 2020); use `brew install --cask NAME` etc. instead.
- `brew services` needs a formula that actually ships a service definition (a `.plist`-backed `service` block in its formula) — running it against a plain CLI tool does nothing.
