---
theme: default
version: 1.0
tags: [gem, rubygems, bundler, ruby, package-managers, cli, reference]
plugins: [com.thoughtasylum.callout]
---

# RubyGems & Bundler Command Reference

Everyday commands for Ruby packages.

- **Manifest:** `Gemfile`
- **Lockfile:** `Gemfile.lock`

{callout type="note"}
- `gem` manages gems for the whole Ruby installation.  
- `bundle` manages the gems one project needs.
{/callout}

## Ruby-wide: `gem`

| Command             | Does                          |
| :------------------ | :---------------------------- |
| `gem install PKG`   | Install a gem                 |
| `gem uninstall PKG` | Remove a gem                  |
| `gem update PKG`    | Update one gem                |
| `gem update`        | Update every installed gem    |
| `gem outdated`      | List outdated gems            |
| `gem list`          | List installed gems           |
| `gem info PKG`      | Show info on an installed gem |
| `gem info -r PKG`   | Show info from the registry   |
| `gem search TERM`   | Search the registry           |

## Project: `bundle`

| Command                              | Does                                |
| :----------------------------------- | :---------------------------------- |
| `bundle init`                        | Create a `Gemfile`                  |
| `bundle add PKG`                     | Add a gem to the project            |
| `bundle add PKG --group development` | Add a dev-only gem                  |
| `bundle remove PKG`                  | Remove a gem from the `Gemfile`     |
| `bundle install`                     | Install everything in the `Gemfile` |
| `bundle update PKG`                  | Update one gem                      |
| `bundle update --all`                | Update every gem                    |
| `bundle outdated`                    | List outdated gems                  |
| `bundle list`                        | List the project's gems             |
| `bundle exec rake TASK`              | Run a Rake task                     |

`rake` (Ruby Make) is a separate tool, and the usual way to run project scripts in Ruby.
