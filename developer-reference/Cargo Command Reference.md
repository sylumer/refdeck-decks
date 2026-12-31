---
theme: default
version: 1.0
tags: [cargo, rust, package-managers, cli, reference]
plugins: [com.thoughtasylum.callout]
---

# Cargo Command Reference

Everyday commands for Rust's package manager and build tool.

- **Manifest:** `Cargo.toml`
- **Lockfile:** `Cargo.lock`

## Install & remove

| Command               | Does                               |
| :-------------------- | :--------------------------------- |
| `cargo add PKG`       | Add a dependency to the project    |
| `cargo add --dev PKG` | Add a dev-only dependency          |
| `cargo remove PKG`    | Remove a dependency                |
| `cargo install PKG`   | Install a binary crate globally    |
| `cargo uninstall PKG` | Remove a globally installed binary |

## Update

| Command            | Does                               |
| :----------------- | :--------------------------------- |
| `cargo update PKG` | Update one package in the lockfile |
| `cargo update`     | Update the whole lockfile          |
| `cargo update -n`  | Dry run: show what would change    |
| `cargo outdated`   | List outdated dependencies         |

{callout type="note"}
`cargo update` stays within the version ranges in `Cargo.toml`. `cargo outdated` is an add-on: run `cargo install cargo-outdated` first.
{/callout}

## Find & inspect

| Command                | Does                             |
| :--------------------- | :------------------------------- |
| `cargo tree`           | Show the dependency tree         |
| `cargo tree --depth 1` | Direct dependencies only         |
| `cargo install --list` | List globally installed binaries |
| `cargo search TERM`    | Search crates.io                 |
| `cargo info PKG`       | Show crate info                  |

## Project

| Command          | Does                             |
| :--------------- | :------------------------------- |
| `cargo new NAME` | Create a project in a new folder |
| `cargo init`     | Create a project in this folder  |
| `cargo build`    | Fetch dependencies and compile   |
| `cargo run`      | Build, then run the binary       |
| `cargo test`     | Build, then run the tests        |
