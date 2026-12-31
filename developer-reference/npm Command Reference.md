---
theme: default
version: 1.0
tags: [npm, node, javascript, package-managers, cli, reference]
plugins: [com.thoughtasylum.callout]
---

# npm Command Reference

Everyday commands for Node.js packages.

- **Manifest:** `package.json`
- **Lockfile:** `package-lock.json`

## Install & remove

| Command              | Does                                |
| :------------------- | :---------------------------------- |
| `npm install PKG`    | Add a package to the project        |
| `npm install -D PKG` | Add a dev-only dependency           |
| `npm install -g PKG` | Install globally                    |
| `npm install`        | Install everything in the manifest  |
| `npm ci`             | Clean install, exactly per lockfile |
| `npm uninstall PKG`  | Remove a package                    |

## Update

| Command          | Does                       |
| :--------------- | :------------------------- |
| `npm outdated`   | List outdated packages     |
| `npm update PKG` | Update one package         |
| `npm update`     | Update all direct packages |

{callout type="note"}
`npm update` stays within the version ranges in `package.json`. To go past them, use `npm install PKG@latest`.
{/callout}

## Find & inspect

| Command           | Does                       |
| :---------------- | :------------------------- |
| `npm list`        | List top-level packages    |
| `npm list --all`  | Show the full tree         |
| `npm search TERM` | Search the registry        |
| `npm view PKG`    | Show registry package info |

## Project

| Command          | Does                           |
| :--------------- | :----------------------------- |
| `npm init`       | Create a `package.json`        |
| `npm run SCRIPT` | Run a script from the manifest |
| `npm run`        | List the available scripts     |
