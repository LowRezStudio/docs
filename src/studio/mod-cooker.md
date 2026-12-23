---
title: Building mods
description: The Tempest Studio mod view - choosing what goes in a mod, details, mods for servers, deprecation, signing, building, installing and publishing.
---

# Building mods

The mod view (**Build mod** in the header, or Ctrl+6) turns your edits into a `.tempest` package the
launcher installs. A mod is the list of game files it changes, plus any extra files such as Lua
scripts or DLLs.

It has three tabs: **Files**, **Details** and **Publish**. The column on the right stays next to all of
them: a preview of the mod as the launcher's list shows it, what is still missing before you can build,
with a way to each fix, and the last build with its log.

The buttons at the top:

- **Build & install** (Ctrl+Shift+B) builds the mod and installs it into the game folder you are
  editing.
- **Play in Tempest Launcher** appears once the mod is installed.
- **⋯** has **Build only…**, **Install elsewhere…**, **Save a copy…**, **Remove from game**,
  **Publish…** and **Upgrade another mod to deltas…**.

## Files

### Game files you changed

Each changed game file is one line: its name, what changed in it, and where the changes come from.
**What changed** lists the objects or rows. Files whose edits were undone, so they no longer differ
from the original, are left out. Untick a file to leave it out of the mod without losing your edits.

The **⋯** menu on each line:

| Action                                                       | What it does                                                                                                      |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **Show the changes**                                         | Lists the objects or rows the mod changes, adds or removes.                                                       |
| **Leave it out of the mod** / **Put it in the mod**          | The same as the tick box.                                                                                         |
| **Ship the whole file** / **Ship only the changes**          | Switches between a whole-file copy and a delta (below).                                                           |
| **Discard my edits…**                                        | Throws the edits away and reloads the game's file, after asking.                                                  |
| **Remove it from the project** / **Remove it from the list** | The file is no longer part of the mod. Nothing is deleted; a file saved in place comes back if you save it again. |
| **Forget the copy …**                                        | Removes an exported copy from the list. The file stays where it is.                                               |

### Where the changes come from

A game file can have changes from several places:

- **Unsaved edits** in the Studio (in a project, all your edits are these).
- **Saved in place**: the game folder's file, saved by the Studio since it recorded the original.
- **An exported copy**: a file written with **Export a copy…**, or a modified `.upk`, `.dat` or `.pck` you
  added with **Add files…**. Added files are matched to the game file of the same name.

When there are several, the line lets you pick which one to ship. The default is the unsaved edits, then
the newest copy, then the in-place save.

### Deltas or whole files

By default every game file ships as a [delta](/mods/deltas): only the objects, rows or sounds you
changed. Deltas combine with other mods that edit the same file, so keep them unless you have a
reason not to.
**Ship the whole file** replaces the game's file entirely; it conflicts with any other mod that
changes that file.

Large objects you changed the same way in several files, such as a mesh cooked into more than one
package, are stored once in the mod and shared by every delta that needs them. The build log says
how much that saved. See [Shared objects](/mods/deltas#shared-objects).

A delta is made by comparing your version with the original. The cooker takes the original from, in
order: the record the Studio made before the file was first saved in place, the launcher's backup of
the file (made when a mod first touched it), or the game folder's own file. That last one is the
normal case: the game folder is assumed to hold the original files. If you edited the game folder by
other means, restore it (**Verify** the instance in the launcher) before building.

### Other files

- **Add files…** adds Lua scripts (placed under `scripts/`), DLLs (under `dlls/64/`) or any other
  file. Each line shows where the file goes inside the mod, and you can change it. A `.upk`, `.dat` or
  `.pck` you edited in another tool is compared with the game's file, and ships only the differences.
- You can also add a whole folder.
- In a project, everything in `mod-files/` ships as laid out. Put `scripts/main.lua` there for a
  [Lua](/lua/introduction) mod, `dlls/64/` and `dlls/32/` for native code, `files/ChaosGame/…` for any
  game file to ship whole.

## Details

| Field       | Notes                                                                                                                                                                         |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**    | What players see.                                                                                                                                                             |
| **Version** | [Semantic versioning](https://semver.org): `1.0.0`, `1.2.0-beta.1`. Something like `v1.2` is flagged with a one-click fix. Every upload needs a higher version than the last. |
| **Author**  | Who made the mod, with an optional link. Add more authors on the website after the first upload.                                                                              |
| **Icon**    | A square PNG, up to 1 MB, shown in the launcher and on the website.                                                                                                           |
| **Readme**  | Markdown, shown on the mod's page and in the launcher: what it does, what it needs, known issues.                                                                             |

The details are kept in the project (or per game folder without a project).

### Advanced

- **Id**: the permanent id on the repository and in other mods' dependencies. Made from the name unless
  you type one. Never change it after publishing.
- **Mods it needs**: one per line, a mod id and optionally the versions that fit (`some-mod>=1.0.0`,
  `^2`, `~1.2`). `tempest` is the launcher (`tempest>=1.7.0`). When the mod has Lua scripts,
  `tempest-scripting>=1.0.0` (the Lua runtime) is added for you.
- **Mods it does not work with**: written the same way. The launcher asks players which of the two to
  keep.
- **Installed by**: who needs the mod.
    - **Players**: only the player's game, like most mods.
    - **Servers**: only the game server; players are not asked for it.
    - **Both**: the server runs it and asks its players to install it too, when they
      [press Play](/tempest/servers#mods-a-server-needs).
- **Status**: **Current**, or **Deprecated** when players should stop using the mod. **Use instead** takes
  the id of the mod that replaces it, and players can switch to it in one click. **Reason** is shown to
  them. Both are optional.
- **Compression**: used by **Build only…** (below).

These end up in the mod's manifest: [The mod manifest](/mods/manifest) explains each one.

::: tip
**Mods it does not work with**, **Installed by** and **Status** need Studio 1.0.0-alpha.22 or newer, and
players on Tempest 1.7.0 or newer.
:::

## Build

**Build & install** is for testing. It always builds fast, then installs the mod with the launcher's
installer, replacing an older version of it. If the game folder holds in-place edits of files the mod
changes, the Studio builds but does not install, because you could not tell whether the mod works;
**Install here anyway** in the **⋯** menu installs it all the same.

**⋯ → Build only…** is for sharing and publishing. It uses the **Compression** chosen under **Details →
Advanced**:

| Choice                      | What it does                                                                         | Cassie Bow (5 packages) |
| --------------------------- | ------------------------------------------------------------------------------------ | ----------------------- |
| **Smallest file** (default) | LZMA: the smallest download, slower to build. Best for publishing.                   | 61 MB in 22 s           |
| **Faster build**            | zstd: builds several times faster, the mod is about 30 % bigger. Good while testing. | 79 MB in 9 s            |

Both install the same way and give the same result in game. Files that did not change since the last
build in this session are reused, so building again after a small change is quick.

In a project the result goes to `builds/<id>-<version>.tempest`, and the Studio asks before replacing a
version you already built. **Save a copy…** writes the built package somewhere else.

The Studio also records which version built the mod. The launcher and the repository use it to tell
[current mods from outdated ones](/mods/manifest#mod-format), so build an old mod again with an
up-to-date Studio before uploading it.

**Signing**: mods with Lua scripts or DLLs must be signed, and the launcher refuses unsigned ones. The
Studio tells you when such a mod has no key yet; see [Signing and publishing](#signing-and-publishing).

## Publish

The **Publish** tab holds what the mod repository shows:

- **Summary**: one line, up to 140 characters, needed for a new mod.
- **Tags**: separated by commas, 8 at most, for example `skin, maeve`.
- **Source link**: an optional link to where the mod's source lives.
- **Game patches it works with**: **Every patch**, **A range** (from one patch to another, or to every
  newer one), or **Specific** patches.
- **What changed in this version**.

Then build the mod and click **Publish…**. Without an API key, or with one the repository refuses, the
Studio asks for one. A mod with code is reviewed before it is listed; your dashboard on the website
shows the outcome.

The banner, screenshots, more authors and who can see the mod are set on its page on the website, after
the first upload.

## Signing and publishing

**Signing and account**, at the bottom of the **Publish** tab, holds what publishing needs. Both are
stored on this computer and shared with the launcher, so setting them up in one sets up the other.

- **Signing key**: shows your key, or **Create my signing key**. **Prove it is my key…** signs the text the
  website gives you under **Settings → Signing keys**; paste the signature back there. Keep a copy of the
  key: a new key is a new identity. See [Trust and moderation](/mods/trust).
- **Mod repository**: your API key (masked) with **Replace** and **Forget**, or a field to **Log in** with
  one.

See [Publishing mods](/mods/publishing).
