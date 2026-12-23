---
title: The mod manifest
description: Every field of a Tempest mod's manifest.toml, with dependencies, mods it does not work with, client and server mods, deprecation and the mod format.
---

# The mod manifest

Every `.tempest` mod has a `manifest.toml` at its root. [Tempest Studio](/studio/mod-cooker) and the
launcher's Mod Cooker write it for you; write it yourself when you pack a mod with
[the command line](/tempest/cli).

```toml
[mod]
id = "new-hud"
name = "New HUD"
version = "2.0.0"
authors = ["you"]
dependencies = ["tempest-scripting>=1.1.0"]
incompatible = ["old-hud", "some-lib<2.0.0"]
side = "client"
```

| Field            | Needed | What it is                                                                                                                                           |
| ---------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | yes    | The permanent id: 2 to 64 lowercase letters, digits, dots, dashes or underscores, starting with a letter or digit. Never change it after publishing. |
| `name`           | yes    | What players see.                                                                                                                                    |
| `version`        | yes    | [Semantic versioning](https://semver.org), without a `v`. Every upload needs a higher one.                                                           |
| `authors`        |        | Who made it.                                                                                                                                         |
| `icon`, `readme` |        | Paths of a square PNG up to 1 MB and a Markdown file in the mod folder.                                                                              |
| `dependencies`   |        | Mods it needs.                                                                                                                                       |
| `incompatible`   |        | Mods it does not work with.                                                                                                                          |
| `side`           |        | Who installs it: `client`, `server` or `both`.                                                                                                       |
| `deprecated`     |        | Players should stop using the mod.                                                                                                                   |

`side`, `incompatible` and `deprecated` are read by Tempest 1.7.0 and newer. Older versions ignore
them and install the mod as before.

## Dependencies

Each entry is a mod id, then optionally the versions that fit:

| Written as           | Versions that fit                 |
| -------------------- | --------------------------------- |
| `some-mod`           | any                               |
| `some-mod>=1.2.0`    | 1.2.0 and newer                   |
| `some-mod^2`         | 2.x                               |
| `some-mod~1.2`       | 1.2.x                             |
| `some-mod>=1.0 <2.0` | from 1.0 up to, but not with, 2.0 |

The launcher offers to install what is missing. The id `tempest` is the launcher itself:
`tempest>=1.7.0` stops older launchers from installing the mod. Lua mods depend on
`tempest-scripting`, which also loads a mod's dependencies before the mod.

## Mods it does not work with

`incompatible` is written the same way. The launcher does not let both mods be on at once: it asks
the player which one to keep. It is enough that one of the two names the other.

You do not need it for mods that change the same objects: the launcher finds
[those conflicts](/mods/deltas#conflicts) on its own.

## Who installs it

| `side`   | Who needs the mod                                                                                   |
| -------- | --------------------------------------------------------------------------------------------------- |
| `client` | Only the player's game, like most mods. This is what a mod without `side` is.                       |
| `server` | Only the game server. The launcher marks it **For servers**, and servers do not ask players for it. |
| `both`   | Both. The server runs it, and asks its players to install the same version when they join.          |

`side` is information for game servers and players, not a lock: the launcher installs and runs a mod
the same way whatever it says. Set it right anyway. A mod marked `server` by mistake is not asked of
players, and a server that only accepts certain mods can refuse players who have it on.

A server can ask its players for `client` and `both` mods. They download them from the repository, so
publish the mod before a server uses it. [Login servers and server mods](/tempest/servers) shows what
players see.

On a server, DLL and Lua mods only run when they are signed with a key Tempest trusts.

## Deprecation

Mark a mod as deprecated when players should stop using it, for example because you merged it into
another one:

```toml
[mod]
deprecated = { replacement = "new-hud", reason = "Merged into New HUD" }
```

Both keys are optional, and `deprecated = true` works too. The mod stays listed and can still be
installed, with a **Deprecated** badge. When there is a replacement, players get a **Switch to…**
button that installs it and removes the old mod.

You do not need a new version for this: the mod's owner can also set or undo it from the mod's page on
the website. What you set there counts more than the manifest.

## Mod format

`tempest mod pack` and the builders add a `[build]` table to the package. It says which tool made the
mod and how it ships the game files it changes. Do not write it yourself.

A mod with this table is **format 3**. Older ones, and mods from the launcher's old converter that
replace whole game files, are outdated:

- **The mod repository refuses them.** The website marks mods published before this rule with **Old
  format**.
- **The launcher still installs them** from your own files, whatever their format.

To check a mod, and to bring it up to date:

```text
tempest mod check my-mod.tempest --game "C:\Games\Tempest\8.1"
tempest mod upgrade my-mod.tempest --game "C:\Games\Tempest\8.1"
```

Or build it again with the latest Tempest Studio.
[Upgrading an existing mod](/mods/deltas#upgrading-an-existing-mod) explains what the upgrade does.
