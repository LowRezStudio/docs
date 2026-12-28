---
title: Command line
description: The Tempest CLI — install, remove and publish mods from the terminal with the tempest command that ships with the launcher.
---

# Command line

The launcher bundles the Tempest CLI and makes it available in your terminal as `tempest`.

## Installing the command

- **Windows and Linux**: set up automatically the first time the launcher runs. If the command
  is not found, reinstall it from **Settings → Terminal command** and open a new
  terminal.
- **macOS**: install it from **Settings → Terminal command**. It may ask for
  administrator permission to place the command in `/usr/local/bin`.

The command points at the copy bundled with the launcher, so it stays up to date with the app
and its `mod` commands always match what the launcher does.

Without the launcher, download `Tempest-CLI-<version>-<os>-<arch>.zip` from the
[Tempest releases](https://github.com/LowRezStudio/Tempest/releases) (Windows, Linux and macOS) and
keep its files together.

## Commands

```text
tempest mod list <game folder>          installed mods
tempest mod install <game folder> x     install a .tempest file or repository id
tempest mod remove <game folder> <name> remove a mod
tempest mod enable/disable ...          toggle a mod
tempest mod migrate <game folder>       load an instance's mods with V3 (--to v2 to go back)
tempest mod reorder <game folder> a,b   set which mods take priority, highest first (V3)
tempest mod v3-status <game folder>     tell whether an instance uses V2 or V3
tempest mod store-prune                 delete stored V3 mods no instance uses
tempest mod search <words>              search the repository
tempest mod login / publish ...         publish to the repository
tempest mod gen-key / sign / sign-text  package signing and key verification
tempest mod check <mod>                 tell whether a mod is in today's format
tempest mod upgrade <mod> --game <dir>  rewrite a mod with every game file as a delta
tempest mod verify <mod>                check a mod's signature
tempest launch <game folder>            start the game with its mods
tempest server strip / build-mods       prepare a dedicated-server folder, with mods
tempest marshal ...                     token/assembly tooling used by instance setup
```

Run `tempest --help` and `tempest mod --help` for the full reference.

`tempest mod install` takes `--loader v2` or `--loader v3` to choose
[how the mod is loaded](/mods/installing#how-mods-are-loaded), and `--priority above` or `--priority
below` to keep both mods when they change the same thing (V3).

`tempest launch` takes `--no-dlls` to start without DLL mods, which also leaves out V3 mods that change
game files, and `--no-fast-startup` to start without
the [startup fixes](/tempest/faq#what-is-fast-startup).

## Examples

Install a mod from a file, or the newest repository version compatible with the instance:

```text
tempest mod install "C:\Games\Tempest\0.57" my-mod.tempest
tempest mod install "C:\Games\Tempest\0.57" hud-plus --patch 0.57
```

Pack and publish a mod you are developing (see [publishing mods](/mods/publishing)
for the full publishing flow):

```text
tempest mod pack ./my-mod my-mod.tempest
tempest mod sign my-mod.tempest
tempest mod publish my-mod.tempest --from 0.56 --summary "What it does"
```

Make an older mod smaller, with every game file it changes as a delta of today's format (see
[upgrading an existing mod](/mods/deltas#upgrading-an-existing-mod)):

```text
tempest mod upgrade old-mod.tempest --game "C:\Games\Tempest\8.1" --key my.key
```
