---
title: Installing mods
description: Install Tempest mods from the launcher, the mods.lowrezstudio.com website or the tempest command line, and keep them up to date.
---

# Installing mods

## From the launcher

Open an instance and switch to the **Discover** tab, which only lists mods compatible with that
instance's patch. When an installed mod has a newer version it shows an **Update** button, and
opening the instance brings up a popup with every available update. A mod's details page has its
readme and the full version list, so you can downgrade if you need to.

The launcher uses mods.lowrezstudio.com by default. You can point it at another repository under
**Settings → Mod development**.

## From the website

Every mod page has an **Install in Tempest** button that opens the launcher through a
`tempest://install` link. **Download** gives you the package file instead.

## From the command line

The launcher bundles the Tempest CLI as `tempest`. [Command line](/tempest/cli) covers setup and
the full command reference. To install the newest version compatible with an instance:

```text
tempest mod install <game folder> <mod id>
```

Add `--patch 0.57` to target a specific patch, or write `<id>@1.2.0` to pin an exact version.
`tempest mod search <words>` searches the repository.

## From a file

Drop a `.tempest`, `.zip`, `.upk` or `.pck` file on the instance's **Mods** tab. Mods you install from
your own files install whatever their [format](/mods/manifest#mod-format); only the repository asks
for the current one.

## Mods that need other mods

When a mod needs others, the launcher offers to install them with it. A mod in your list that lacks
one shows **Needs…** or **Turn on…**: click it to install the missing mod or turn it on.

## How mods are loaded

Tempest can load mods in two ways. An instance uses one of them for all its mods.

|                                | V3                                                       | V2 (legacy loading)                 |
| ------------------------------ | -------------------------------------------------------- | ----------------------------------- |
| The game's own files           | Stay as they are                                         | Are replaced, with a backup of each |
| Mods load when you start from  | Tempest only                                             | Anywhere, such as Steam             |
| Disk space                     | A mod is stored once, however many instances use it      | Every instance has its own copy     |
| Two mods that change one thing | Both stay installed, and you choose which takes priority | The new mod replaces the other      |

An instance without mods uses V3. One that already has V2 mods stays on V2 until you press **Migrate
to V3** above its mod list. That puts the game's original files back and keeps your mods.

Close the game before you switch.

V3 needs Tempest 1.8.0 or newer. Older launchers do not know V3 mods, so move back to V2 before you
install one.

### Mod order

With V3, mods higher in the list take priority where two of them change the same thing. Drag a mod, or
use its arrows, to move it. The order cannot change while the game is running.

### Playing from Steam

V3 mods only load when Tempest starts the game. To start an instance from Steam with its mods, use
**Move back to V2 to play from Steam** under the mod list. The launcher refuses, and changes nothing,
when your mods need V3: two mods that change the same thing, or a mod with a JSON patch. You can
migrate to V3 again later.

### "Mods that change game files won't load"

V3 needs Tempest's mod loader file. When it is missing, often because an antivirus removed it, the game
starts without those mods and the launcher says so. Reinstall Tempest to get them back. The same
happens when you start the game without mod DLLs.

## Mods that do not work together

- **They change the same things.** Mods that change different parts of the same file combine on their
  own. When they change the same object, the launcher asks: with V3 which mod takes priority, with V2
  whether to replace the installed mod.
- **An author says so.** A mod can name [mods it does not work with](/mods/manifest#mods-it-does-not-work-with).
  The launcher asks which of the two to keep before you install or turn on the second.

## Deprecated mods

A **Deprecated** badge means the author no longer recommends the mod; hover it for the reason. When
the author named a replacement, **Switch to…** installs that one and removes the old mod. If the
replacement cannot be installed, your old mod stays as it was. The switch does not happen while
another installed mod still needs the old one.

## Mods for servers

A mod with the **For servers** badge is made to run on game servers, so you normally do not need it.
Nothing stops you from installing it. When a
server needs a mod on your side too, the launcher
[installs it when you press Play](/tempest/servers#mods-a-server-needs).

## Signed mods

Mods that contain code are signed by their publisher. [Trust and moderation](/mods/trust) explains
the signer labels the launcher shows.
