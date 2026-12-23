---
title: Login servers and server mods
description: Add a community login server to the Tempest launcher, sign in with a Rift account, and get the mods a server asks for when you press Play.
---

# Login servers and server mods

An instance signs in to Hi-Rez unless you choose another login server for it. Community servers that
run Rift can use their own accounts, and can ask for mods. The launcher takes care of both when you
press **Play**.

## Add a login server

1. Open **Settings → Login servers** and choose **Add server**.
2. Paste the address you got from whoever runs the server. Tempest finds the game servers it points
   to.
3. Open the instance's settings and pick the server under **Login server**. Pick **Hi-Rez** to go
   back to the official servers.

Each instance keeps its own choice, so one can play on a community server while another stays on
Hi-Rez.

## Sign in

Rift servers use an account of their own. Choose **Sign in** next to the server in **Settings → Login
servers**. Depending on the server, you sign in through your browser, with a code, or with a
username and password; the launcher does not save the password. You can add several accounts and
choose which one is the default.

If you press **Play** without being signed in, the launcher asks you to sign in first.

If the account is banned, the launcher shows the reason and when the ban ends, or that it is
permanent.

## Mods a server needs

A server can require mods. When you press **Play**, the launcher compares them with the instance's
mods and lists what has to change:

| In the list            | What happens                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Will be installed**  | You do not have the mod. It is downloaded from the mod repository.                                           |
| **Will be turned on**  | You have the right version, but it is disabled.                                                              |
| **Will be updated**    | You have an older version than the server.                                                                   |
| **Will go back**       | You have a newer version than the server.                                                                    |
| **Replaces your copy** | You have the same version from another build.                                                                |
| **Will be turned off** | The mod does not [work together](/mods/installing#mods-that-do-not-work-together) with one the server needs. |

**Install and play** (or **Change and play** when there is nothing to download) makes the changes and
starts the game. **Cancel** leaves your mods as they are and does not start it. Mods cannot change
while the game runs, so close it first.

[Automatic updates](/tempest/faq#how-do-mod-updates-work) leave these mods at the version the server
asks for, as long as the instance uses that server.

## Mods a server does not allow

Some servers only accept certain mods. If you have others turned on, the launcher lists them with a
choice for each: **Turn off**, which keeps the mod installed, or **Delete**. **Change and play**
applies your choices and starts the game.

A mod you turned off stays off in that instance. If you want your own mods on Hi-Rez or another
patch, keep a separate instance for the server.

## Which launcher version you need

Mods asked for by servers need Tempest **1.7.0** or newer. An older launcher cannot sign in to a server
that requires mods.

## Make a mod for servers

A mod says who has to install it with `side` in its manifest, or with **Installed by** in Tempest
Studio. See [The mod manifest](/mods/manifest#who-installs-it).
