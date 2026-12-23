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

## Mods that do not work together

- **They change the same things.** Mods that change different parts of the same file combine on their
  own. When they change the same object, the launcher asks whether to replace the installed mod.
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
