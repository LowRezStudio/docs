---
title: Your first mod
description: A walkthrough of Tempest Studio from a new mod project to an installed, signed .tempest mod.
---

# Your first mod

This walkthrough makes a small texture mod: it replaces one skin icon, builds the mod and installs
it to try it in game. The same steps work for any change the Studio can make.

## 1. Create the project

Click **New mod project** on the welcome screen (or in the menu at the top left). The wizard has
three steps:

1. **Your mod**: the name players see, your author name and the version. The mod id (the permanent,
   lowercase name of the mod, like `kasumi-icon`) is made from the name; you can change it later.
   The version uses [semantic versioning](https://semver.org): start at `1.0.0`.
2. **Game folder**: the `CookedPCConsole` folder of the Paladins instance you want to mod. The
   wizard checks that it really is one and lists the folders you used before.
3. **Project folder**: where the project lives. By default it is `Documents/Tempest Mods/<id>`.

**Create project** makes the folder and opens it:

```text
Tempest Mods/kasumi-icon/
├── kasumi-icon.twrk   the project file: your edits and where you were
├── mod-files/         extra files shipped with the mod (scripts, DLLs, anything else)
└── builds/            the .tempest files you build
```

The header now shows the project name with its save state. You never need to save by hand: the
project saves itself a moment after you change something and shows **saved** when it is done.

## 2. Find what to change

Press **Ctrl+Shift+F** (Cmd+Shift+F on macOS) to search every package of the game. The first search reads every
package's table of contents, which takes a few seconds; later searches are instant. Type part of an
object's path, for example `skinicon_kasumi`, and pick a result. The Studio opens the package and
selects the object.

You can also browse: the **Files** view (Ctrl+2) lists every package on the left, the selected package's
objects in the middle as a tree, and the selected object on the right. **Ctrl+P** jumps to a package
by name.

## 3. Make the change

With a texture selected, the **Preview** tab shows it. Click **Replace…** in the object's toolbar,
**Browse…** to a PNG or DDS file and confirm. The defaults keep the original's pixel format and mip
chain; a PNG is re-encoded to that format, and the new image is stored inside the package, so no
other file needs changing.

The package now has a dot next to its name in the list and on its tab: it has edits. In a project
those edits are kept in the project file, not written into the game folder. **Ctrl+Z** undoes the
change if you picked the wrong file.

Other things you might change: a sound (**Replace…** with an Ogg or WAV file, or **Edit** to trim
it), a mesh (glTF, FBX or OBJ), any property on the **Properties** tab, or rows of `assembly.dat` in
the **Assembly** view. See [Packages](/studio/packages) and [Assembly](/studio/assembly).

## 4. Build it and try it

Click **Build mod** in the header (or press **Ctrl+6**). The mod view has three tabs:

- **Files**: the game files you changed, with what changed in each. The **…** menu on a line can leave
  the file out of the mod, ship it whole, or discard your edits to it.
- **Details**: the name, version, author, icon and readme, prefilled from the wizard.
- **Publish**: what the repository shows, for when the mod is ready for others.

The column on the right shows how the mod will look in the launcher, and what is still missing
before you can build.

Mods that ship scripts or DLLs have to be signed. **Create my signing key**, in the **Publish** tab,
makes your personal key; it is reused for every mod after that. A texture mod does not need it, but
signing never hurts.

Click **Build & install** (Ctrl+Shift+B). The Studio builds the mod and installs it into the game
folder you are editing, through the launcher's own installer, so it behaves exactly like a mod
installed from the repository.

## 5. Play

Click **Play in Tempest Launcher**, start the game and check the change. **Install elsewhere…**, in the
**⋯** menu, installs into another game folder, and **Remove from game** takes the mod out again.

To change something, edit again and build again.

## 6. Come back later

Close the Studio or the project whenever you like: your edits stay in the project. To continue, open the project from the welcome screen's recent
list or with **Open project…** (Ctrl+Alt+O): the game folder, your edits, your open tabs and the mod
details come back as you left them.

## 7. Publish

When the mod is ready for others, open the **Publish** tab. Write a summary and pick the patches it
works with. Then build the smallest file with **⋯ → Build only…** and click **Publish…**. You need an
account and an API key on the website first: see [Publishing mods](/mods/publishing).
