# AS2ModFramework

A BepInEx and Harmony modding framework for Audiosurf 2. It turns what the game is doing into events
a mod can subscribe to, and it lets you have more than one code mod installed at the same time.

The Audiosurf 2 Community Patch already uses the game's one UnityDoorstop slot. Before this, a code
mod had to take that slot over, which meant one mod at a time and a patch auto-updater that stopped
running. The framework starts BepInEx from the patch's own doorstop instead, so the patch keeps
updating itself and any number of plugins load side by side.

## Getting it

There are two ways to install it:

- [Vortex](Installing#installing-with-vortex) — install the Audiosurf 2 extension, and Vortex
  offers to download the framework for you. Generally the easier route
- [By hand](Installing#installing-by-hand) — download the zip from [Nexus Mods][nexus] or the
  [GitHub releases][rel], extract it into the game folder, and add one Steam launch option

Either way you need the [Audiosurf 2 Community Patch][patch] installed first. The framework attaches
to the `winhttp.dll` that the patch ships, so without the patch there is nothing for it to attach to.

## Writing a mod

- [Your First Plugin](Your-First-Plugin) — the csproj, the references, and the smallest plugin that
  loads
- [Deploying and Logs](Deploying-and-Logs) — where your DLL goes, and how to tell it loaded
- [Features](Features) — everything the framework gives a mod, with the page for each one
- [Distributing a Mod](Distributing-a-Mod) — packaging your mod for Nexus Mods and Vortex

## What it changes in the game folder

Installed with the launch option, the framework adds two folders, `AS2ModLoader\` and `BepInEx\`,
and does not modify any game file. A patch update has nothing to revert.

If something does not work and the [Installing](Installing) page does not cover it, open an issue on
the [GitHub repository][repo] with your `AS2ModLoader\bootstrap.log` and `BepInEx\LogOutput.log`
attached.

[nexus]: https://www.nexusmods.com/audiosurf2/mods/1
[rel]: https://github.com/wmessick00/AS2ModFramework/releases/latest
[patch]: https://audiosurf2.info/download/windows
[repo]: https://github.com/wmessick00/AS2ModFramework/issues
