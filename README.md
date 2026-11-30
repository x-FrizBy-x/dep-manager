# UniManage

[![CI](https://github.com/x-FrizBy-x/dep-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/x-FrizBy-x/dep-manager/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/x-FrizBy-x/dep-manager?include_prereleases&label=release)](https://github.com/x-FrizBy-x/dep-manager/releases)

**A safety-first desktop front end for the package managers already on your Linux system.**

UniManage shows what is installed through APT, Snap, Flatpak, npm, pnpm, pipx, uv and mise in one place, tells you what can be updated, and lets you install, update or remove packages. It does not replace any of those tools. It calls them directly and changes nothing until you have seen a preview and confirmed it.

> **Status: pre-release (v0.1.x).** The features below work and have tests, but releases are marked as pre-releases. See [Limitations](#limitations) before you rely on it.

## Contents

- [Why UniManage](#why-unimanage)
- [Features](#features)
- [Supported package managers](#supported-package-managers)
- [Install](#install)
- [How privileged operations work](#how-privileged-operations-work)
- [Your data](#your-data)
- [Limitations](#limitations)
- [Building from source](#building-from-source)
- [Contributing](#contributing)

## Why UniManage

A typical Linux machine has software from several package managers, and each has its own commands and output. UniManage gives you one inventory without hiding which manager owns what, and it is cautious about changing anything:

- **Preview, then confirm.** Every install, update or removal shows exactly what will run. APT previews include a simulated dry run of what would be installed or removed.
- **One operation at a time.** Nothing runs during a scan, and operations are never batched behind your back. There is no "update all" button.
- **No shell, no sudo, no passwords.** Commands run as argument lists, never through a shell, and every package name is validated. Root access goes only through the system's own polkit dialog. UniManage never sees your password.
- **Nothing removed automatically.** Dependencies are never auto-removed, and APT removals never purge or autoremove. Core system packages such as `apt`, `systemd`, `libc6`, `sudo` and `snapd` cannot be removed from the app.
- **Honest data.** When a manager doesn't report something, UniManage leaves the field blank instead of guessing. Packages from different managers are never merged just because they have the same name.
- **Everything is logged.** Every operation and its full output is kept in a history you can review.

## Features

| Page | What it does |
|---|---|
| **Overview** | Counts per manager, packages that need attention, recently seen packages and recent operations. |
| **Installed** | Searchable, filterable and sortable list of every installed package, with a detail panel. The detail panel notes when another manager has a package with the same name. APT packages can be filtered by why they were installed (manual or automatic). |
| **Updates** | Available updates from each manager's own update check. Select several to review them together in one dialog; they then run one at a time. |
| **Explorer** | Search the npm, APT, Snap and Flatpak catalogues, view package details and install. |
| **Dependencies** | Dependencies and reverse dependencies of installed npm and APT packages (read-only). |
| **Projects** | Read-only view of the dependencies a project folder declares in `package.json`, `requirements.txt`, `pyproject.toml` (PEP 621/735, Poetry) and `Cargo.toml`, matched against lock files where present. Workspaces and overrides are noted. Nothing in the project is ever run. Kept separate from the system inventory. |
| **Backup** | Save a snapshot of your installed packages, export it as JSON or YAML, import it on another machine and compare it against the current system. Restore installs what is missing through the normal preview and confirmation. Nothing is ever removed to "match" a snapshot. |
| **History** | Every operation with its full output and result. Can be cleared after confirmation. |
| **Settings** | Light, dark or system theme. Optional background rescan (every 15 minutes to once a day), off by default and read-only. |

A running operation shows its output live. Unprivileged operations can be cancelled, which stops the whole process tree.

## Supported package managers

| Manager | Inventory | Update check | Search | Install / update / remove |
|---|:-:|:-:|:-:|:-:|
| APT | ✅ | ✅ | ✅ | ✅ (via polkit) |
| Snap | ✅ | ✅ | ✅ | ✅ (via polkit) |
| Flatpak | ✅ | ✅ | ✅ | ✅ (per-user installs only) |
| npm (global) | ✅ | ✅ | ✅ | ✅ |
| pipx | ✅ | — | — | ✅ |
| pnpm (global) | ✅ | ✅ | — | — |
| mise | ✅ | ✅ | — | — |
| uv tools | ✅ | — | — | — |

"—" means not supported yet. pipx and uv have no native update check, so their update status shows as *unknown*. Managers that aren't installed are skipped, and if one manager fails the rest of the scan still completes.

## Install

Linux x86_64 builds are on the [Releases page](https://github.com/x-FrizBy-x/dep-manager/releases).

**Debian / Ubuntu (.deb)**

```sh
sudo apt install ./UniManage_<version>_amd64.deb
```

The package depends on `pkexec` (or `policykit-1` on older releases), which APT and Snap operations need.

**Any distribution (AppImage)**

```sh
chmod +x UniManage_<version>_amd64.AppImage
./UniManage_<version>_amd64.AppImage
```

**Verify the download**

Each release includes `SHA256SUMS.txt`:

```sh
sha256sum --ignore-missing -c SHA256SUMS.txt
```

### Requirements

- A desktop session with a **polkit authentication agent**. Every major desktop (GNOME, KDE, Xfce, Cinnamon, MATE, LXQt) ships one. Without an agent, APT and Snap operations cannot ask for your password.
- The package managers you want to manage, already installed. UniManage does not install them.

## How privileged operations work

UniManage always runs as your normal user. APT and Snap changes need administrator rights, which work like this:

1. UniManage shows the preview (for APT, an unprivileged `apt-get -s` dry run) and waits for you to confirm.
2. It runs `/usr/bin/pkexec apt-get …` (or `snap …`) as your user. The absolute path means a modified `PATH` can't swap in another program.
3. polkit, the system's own permission service, asks your desktop's authentication agent to show a password dialog.
4. You enter your password **in the system dialog**. UniManage never sees, asks for or stores it.
5. If polkit approves, that one command runs as root. If you cancel or the password is wrong, nothing runs.

Elevated operations cannot be cancelled from UniManage, because a root process can't be stopped safely from an unprivileged one. UniManage never uses `sudo`.

Flatpak is limited to per-user installs, so it never needs elevation. System-wide Flatpak installs are refused. npm, pipx and Flatpak operations run without elevation.

## Your data

- Everything stays on your machine in an SQLite database at `~/.local/share/dev.unimanage.app/unimanage.sqlite`: scan results, operation history and logs, backups and settings.
- UniManage has no telemetry and no accounts. Network traffic comes only from the package managers it runs (for example, update checks and catalogue searches).
- Scans and background rescans are read-only.

## Limitations

- **Linux only.** On other systems the app starts but only finds the managers that exist there (for example, npm).
- **Not every manager supports changes yet.** uv, mise and pnpm are read-only.
- **Restoring a backup is not an exact copy.** It installs packages that are missing. Versions are pinned only where the manager supports it. Flatpak installs a branch, not a specific version. Nothing is downgraded or removed.
- **No install dates.** Most managers don't record when a package was installed, so the field stays blank for all of them.
- The project is in pre-release. Most real-system testing has been on Ubuntu. Please [report problems](https://github.com/x-FrizBy-x/dep-manager/issues) on other distributions.

## Building from source

Prerequisites: Node.js 24+, a stable Rust toolchain, and the [Tauri 2 Linux dependencies](https://v2.tauri.app/start/prerequisites/). On Debian/Ubuntu:

```sh
sudo apt install build-essential pkg-config libwebkit2gtk-4.1-dev libssl-dev \
  libxdo-dev libayatana-appindicator3-dev librsvg2-dev
```

Then:

```sh
npm install
npm run tauri dev      # run the app in development mode
npm run tauri build    # build .deb and AppImage into src-tauri/target/release/bundle
```

### Tests

```sh
npm test               # frontend unit tests (Vitest)
npm run test:e2e       # UI tests in a browser with a fake backend (Playwright;
                       # run `npx playwright install chromium` once first)
npm run test:rust      # Rust tests: parsers, scanner, database, operations, process runner
npm run typecheck
npm run lint
```

No test changes your system. Optional tests against the real system are skipped by default:

```sh
# Read-only: run the real adapters against the managers installed on this machine
cargo test --manifest-path src-tauri/Cargo.toml --test real_system -- --ignored --nocapture

# Installs and removes a throwaway pipx and per-user Flatpak package
cargo test --manifest-path src-tauri/Cargo.toml --test real_ops -- --ignored --nocapture --test-threads=1
```

### Project layout

```
src/                 React 19 + TypeScript + Tailwind 4 UI
  pages/             one component per page
  lib/               API bindings, types, operation helpers
src-tauri/src/
  adapters/          one adapter per package manager
  scanner.rs         parallel scan with per-manager failure isolation
  ops.rs             plan, validate and run operations (including polkit elevation)
  exec.rs            streaming process runner, process-tree cancel
  project.rs         read-only project manifest parsing
  manifest.rs        backup snapshots and diffs
  db.rs              SQLite schema and migrations
e2e/                 Playwright tests and the fake Tauri backend
```

## Contributing

Bug reports and pull requests are welcome. Please keep to the project's safety rules:

- No shell. Pass arguments as arrays and validate every user-supplied value.
- Nothing changes the system without a preview and explicit confirmation, one operation at a time.
- The only privilege escalation is `/usr/bin/pkexec`. Never handle passwords or use `sudo`.
- Never invent data. If a manager doesn't report a value, leave it empty.
- New adapters and write support need tests against real command output.

CI runs the frontend build, Rust tests, the Playwright suite and a full Linux bundle on every push. Releases are built from `vX.Y.Z` tags. The version must match in `tauri.conf.json`, `Cargo.toml`/`Cargo.lock` and `package.json`/`package-lock.json`.
