---
title: FAQ
description: Answers to common Tempest launcher questions. Install and repair patches, import a Paladins install, use mods, play on a community server, read logs, and understand how Tempest handles cheating.
---

# FAQ

This page covers the current launcher. The older one is archived under
[Tempest Legacy](/tempest-legacy/introduction).

## Getting started

### What is Tempest?

Tempest is the community Paladins launcher. It downloads and launches any Paladins patch from 2016
to 2026, keeps each patch as its own instance, installs mods from the mod repository, and signs in to
community servers. It also includes a download manager, process logs, and the `tempest` command line tool. It is a community project, not
affiliated with Hi-Rez Studios.

### What is an instance?

An instance is one Paladins patch with its own game folder, mods, launch options and settings. Keep
as many side by side as you like; they all appear in the sidebar. Installing a mod or changing a
setting in one does not touch the others.

### What is Tempest Legacy?

Tempest Legacy is the previous launcher. Its documentation is archived under
[Tempest Legacy](/tempest-legacy/introduction). Use the current launcher for new installs; the
legacy pages are still there for the old console commands and manual launch arguments.

### How do I install Tempest?

Download the latest build from the
[Tempest releases page](https://github.com/LowRezStudio/Tempest/releases): an installer on Windows,
an AppImage, `.deb` or `.rpm` on Linux, and a `.dmg` on a Mac with Apple silicon.

Run it and follow onboarding: choose a language and username, import any Paladins installs it finds,
and optionally download a first patch.
If you already have Paladins, onboarding can import it and skip the download.

### Which platforms are supported?

The launcher runs on Windows, macOS (Apple silicon) and Linux. On macOS and Linux, Paladins runs through Wine; on Linux you can use Proton instead. Choose the runtime under **Settings → Wine**. Linux also supports
Gamescope and the Steam runtime.

### Do I need to own Paladins?

No. Tempest downloads archived patches itself. Only the live 8.1 patch uses a real account; choose
Steam, Epic Games or Hi-Rez when you add it. If you already have Paladins installed, import it
instead of downloading another copy.

### How do I download a patch?

In **Library**, choose **New Instance → Download a patch**, pick the patch, and press **Download**.
You can name the instance and choose an install folder; otherwise it goes to the default instance
folder from onboarding (**Settings → General**). Downloads run one at a time and appear in
**Downloads**, with progress, speed and any errors. If one fails, press **Retry** on its row.

If the normal download does not work, open the patch picker and expand **Download with
DepotDownloader instead**. It gives you a command that fetches the same files through your own Steam
account; import the folder when it finishes.

### How do I import my existing Paladins install?

Choose **New Instance → Import a folder**. Tempest scans Steam, Epic Games, Hi-Rez installs and your
drives, lists what it finds, and identifies each build. You can pick several folders at once, and the
files stay where they are. Tempest only imports builds it knows exactly; if a folder is
unrecognised, download that patch through Tempest instead.

### How do I launch the game and log in?

Open the instance and press **Play**. Archived patches use a local login: type any username and
password and choose **Log in**. The client can sit on "Logging in" for a moment before the menu
appears. Patch 8.1 is the live game, so sign in with the Steam, Epic Games or Hi-Rez account you
chose when adding it.

### How do I update or repair a patch?

**Verify** from the instance's **⋯** menu compares every file with the patch's download and fetches
anything missing or damaged; progress and the repaired file count appear in **Downloads**. If
Tempest's own setup files are the problem, choose **Run Setup** from the same menu; that reinstalls
the bundled mod and rebuilds the data Tempest needs to launch the instance. Verify needs an instance
whose patch Tempest recognises.

### How do I update the launcher?

Tempest checks for updates on its own. On Windows, and on Linux installs that can update themselves
(AppImage and `.deb`/`.rpm` packages with a supported package manager), it downloads and installs the
update. You can also check from **Settings → About → Check for Updates**.

On Windows, versions 1.6.7 and 1.6.8 cannot find updates. Download the current installer from the
releases page and run it once; updates work normally after that.

### What is Fast startup?

A setting that gets the 64-bit 8.1 client to the login screen sooner, by loading files ahead and
skipping fixed waits. It is on by default, changes nothing in the game itself, and leaves other
patches alone. If the game misbehaves, turn it off under **Settings → Launching → Fast startup**, or
turn off single fixes there.

### How do I play on a community server?

Add its address under **Settings → Login servers**, sign in, and pick the server in the instance's
settings. If the server needs mods, the launcher lists them when you press **Play** and installs them
for you. See [Login servers and server mods](/tempest/servers).

### How do I remove a patch?

Use **Delete Instance** in the instance's **⋯** menu. You can remove it from the library (the game
folder and mods stay on disk), remove it and uninstall its mods, or delete the whole game folder.

### Is there a command line?

Yes. The launcher installs a `tempest` command for managing mods, searching and publishing to the
repository, and the tooling used during instance setup. If the command is missing, install it from
**Settings → Terminal command**. See [Command line](/tempest/cli) for the full reference.

### How does Tempest deal with cheats?

**Tempest blocks cheats from loading through the launcher.**

Our admin team reviews every mod uploaded to the mod site and decides what the launcher is allowed to load. Code mods (Lua and DLL) are only approved after a moderator has checked them, and the launcher won’t load any code that hasn’t been signed and approved. If a mod is changed after install, or its approval is revoked, Tempest disables it automatically.

## Mods

### How do I install a mod?

Open the instance and switch to **Discover**, which only lists mods compatible with that patch. Open
a mod and choose **Install**; updates show an **Update** button. You can also drop a `.tempest`,
`.zip`, `.upk` or `.pck` file anywhere on the instance's **Mods** page, use **Install Mod…** in the
instance menu, or choose **Install in Tempest** on
[mods.lowrezstudio.com](https://mods.lowrezstudio.com).

If the game is running, most installs wait until you close it. A mod that only contains Lua scripts
can install immediately and reload in the running game. Installed mods can be disabled without
removing them.

### How do mod updates work?

Tempest checks for new versions when you return to the launcher and installs them automatically by
default. Turn that off with **Settings → General → Automatically install updates**. While the game is
open, updates download and wait; Lua-only mods get an **Install and reload** button so they can be
applied without restarting.

Mods that your login server asks for stay at the version it needs.

### Why does the launcher want to change my mods when I press Play?

The login server chosen for the instance needs certain mods, or does not allow some of yours. The
list shows what will change before anything happens. See
[Mods a server needs](/tempest/servers#mods-a-server-needs).

### What does "Deprecated" mean on a mod?

Its author no longer recommends it. When there is a replacement, **Switch to…** installs it and
removes the old mod. See [Deprecated mods](/mods/installing#deprecated-mods).

### Can I use two mods that change the same thing?

Yes, when they change different parts: the launcher combines them. When they really overlap, or one
says it does not work with the other, you choose which one to keep. See
[Mods that do not work together](/mods/installing#mods-that-do-not-work-together).

### Why can't I find a mod?

**Discover** hides mods for other patches by default and only shows versions that list the instance's
patch as compatible. Use **Show them** to include other patches, and check the mod's version list on
its page. If a mod is installed but not working, check that it is enabled and that any dependencies
are installed and enabled too.

### Windows Security blocked Tempest's mod files. What do I do?

Tempest loads mod code into the game, and antivirus heuristics sometimes treat that as malware. The launcher detects Windows Security blocks and offers to add the needed exclusions; accept
the administrator prompt. If you use another antivirus, add the same folders to its exclusion list.
You can also launch without mod DLLs to play unmodded.

### Are mods safe to install?

Mods that contain Lua scripts or DLLs run code on your machine, so they must be signed: trusted keys
install normally, unverified keys need you to accept a warning, and unsigned code is refused. The
installer also refuses paths outside the game and mod folder. At launch, installed mods are checked
against their signed checksums, and anything modified or revoked is disabled. Asset-only mods are not
reviewed.

The badge tells you what you are installing: **Official**, **Verified author**, **Reviewed**,
**Signed**, **Unsigned** or **Key revoked**. Read
[Trust and moderation](/mods/trust) before installing anything you are unsure about.

### Why was my mod disabled?

The launcher disables a mod when its files no longer match the signed checksums, or when its signing
key has been revoked. That usually means the mod was edited after it was installed. Reinstall the
mod from **Discover** instead of changing its files by hand.

### Do mods change my game files?

Not with V3, which new instances use: the game's files stay as they are, and the game reads the modded
ones when Tempest starts it. Instances on the older V2 loading do change them, but only inside that
instance: the launcher backs up each file first, and **Verify** can restore a clean copy. See
[How mods are loaded](/mods/installing#how-mods-are-loaded).

### Why don't my mods load when I start the game from Steam?

V3 mods only load when Tempest starts the game. Start it from Tempest, or use **Move back to V2 to play
from Steam** under the instance's mod list. See
[Playing from Steam](/mods/installing#playing-from-steam).

### Can I advertise my mod on Reddit?

Yes. On Reddit you can make one post a day.
The limit applies to Reddit posts, not to uploads on the mod repository. Reddit posts follow the same
[publishing rules](/mods/publishing#before-publishing) as mods on the repository.

## Troubleshooting

### Where are the logs?

It depends on which part is failing:

- **Launcher, downloads, setup or mod install:** open **Logs** in the sidebar. The tabs split the
  output by source: **Launch**, **Rigby** (downloads), **Rigby Queue**, **Mods** and
  **Setup**. The search box filters the visible lines, and **Copy All** copies what is currently
  shown.
- **Game launch or crash:** open `Documents\My Games\Paladins\ChaosGame\Logs`. `Launch.log` is the
  current session, or the latest one if the game is closed. A second game window can write
  `Launch_2.log`; `Launch-backup*.log` files are older sessions. Archived instances use their own
  home folder, so if that folder is empty, look for `ChaosGame\Logs` under the instance's home folder
  instead of `Paladins`.
- **MCTS:** `<Paladins install>\Binaries\Logs`.
- **Mods that change game files (V3):** `%TEMP%\tempest-modloader.log`.
- **Lua mods:** `%TEMP%\tempest-scripting.log`, plus the console window next to the game. On Linux
  and macOS these files are inside the game's Wine prefix.

When asking for help, include the launcher version from **Settings → About**, the patch you were
using, what you did just before the problem, and the matching log.

### The game won't start or keeps crashing.

Check the **Logs** tab first, then **Verify** the instance. If you added mods recently, disable them
and try again; the antivirus dialog can also launch without DLLs. On 10th to 12th generation Intel CPUs,
keep **OpenSSL ICAPIcap fix** enabled under **Settings → Launching**. If it still fails, ask in
Discord with the log.

### Tempest can't identify my Paladins folder.

Tempest only imports builds it can identify exactly, so a modified, merged or unknown build is
refused. Download that patch through Tempest instead, or point Tempest at an untouched install of a
known patch.

### Where can I get help?

Ask in the [community Discord](https://discord.gg/YPXJEaNPPe) or open an issue on
[GitHub](https://github.com/LowRezStudio/Tempest/issues). For a specific mod, open it in **Discover**
and choose **Get help**; that starts an anonymous report thread in Discord. Include your launcher
version, patch and log lines.
