# AS2ModFramework

A BepInEx and Harmony modding foundation for Audiosurf 2. It turns the game's internals into
events, and it lets more than one code mod be installed at a time.

Audiosurf 2's community patch owns the game's single UnityDoorstop slot. A code mod used to have
to take that slot for itself, which meant exactly one mod at a time and a patch auto-updater that
no longer ran. This bridges the two instead: the patch keeps updating itself, BepInEx starts
normally, and any number of plugins load side by side.

## Install

Download `AS2ModFramework-<version>.zip` from the [latest release][rel], extract it into the game
folder, and add one Steam launch option. BepInEx 5.4.23.5 `win_x64` is bundled, so it is not a
separate download.

The [Audiosurf 2 Community Patch][patch] is required in practice. It ships the `winhttp.dll`
UnityDoorstop that this framework attaches to, so without it there is no doorstop to bridge.

Full steps, including the SHA256 check and how to uninstall: [Installing](Installing).

## Start here

- [Installing](Installing) — the release zip, the launch option, uninstalling
- [Your First Plugin](Your-First-Plugin) — csproj, references, the smallest plugin that loads
- [Deploying and Logs](Deploying-and-Logs) — where each file goes, how to read the log
- [Features](Features) — everything the framework exposes, in one list

## What it does not touch

Installed as documented, the framework adds two folders and modifies no game file. There is
nothing for a patch update to revert, and nothing of the community patch's that has been edited.

[rel]: https://github.com/wmessick00/AS2ModFramework/releases/latest
[patch]: https://www.moddb.com/mods/audiosurf-2-community-patch
