# Installing

No .NET SDK, no build step, no PowerShell. Download, extract, add one launch option.

## Requirements

- Audiosurf 2 on Steam
- The [Audiosurf 2 Community Patch][patch]. Required in practice — it ships the `winhttp.dll`
  UnityDoorstop that this framework attaches to, so without it there is no doorstop to bridge

BepInEx 5.4.23.5 `win_x64` is bundled in the release archive, so it is not a separate download.
Do not install BepInEx over the top yourself. Its installer replaces the community patch's
doorstop and breaks both projects at once. BepInEx 6 is a different plugin API and will not work.

## 1. Download and verify

Get `AS2ModFramework-<version>.zip` and its `.sha256` from the [latest release][rel], then check
the archive is the one that was published:

```powershell
Get-FileHash .\AS2ModFramework-<version>.zip -Algorithm SHA256
```

Compare that against the hash in the `.sha256` file and against the release notes. This is worth
doing: the archive drops a DLL into a folder the game loads code from, so it should be the file
the maintainer actually built.

## 2. Extract into the game folder

Extract so `AS2ModLoader\` and `BepInEx\` sit next to `Audiosurf2.exe`. In Steam: right-click
Audiosurf 2, Manage, Browse local files.

## 3. Add a Steam launch option

Right-click Audiosurf 2, Properties, General, Launch Options:

```
--doorstop-target "C:\Program Files (x86)\Steam\steamapps\common\Audiosurf 2\AS2ModLoader\AS2.Bootstrap.dll"
```

Swap in your own folder from step 2. It must be the full absolute path and it must stay quoted.
A wrong path here reports nothing — the game just starts unmodded.

Doorstop 3.4.1 accepts that flag, and a command-line value wins over the ini file. Installed this
way the framework adds two folders and modifies no game file, so there is nothing for a patch
update to revert.

## Confirming it worked

Launch from Steam, then check two files:

- `AS2ModLoader\bootstrap.log` ends with `Handed off to BepInEx`
- `BepInEx\LogOutput.log` ends with `Chainloader startup complete`

If a `preloader_*.log` appeared in the game folder, something threw. Its presence is the finding —
see [Deploying and Logs](Deploying-and-Logs).

## The ini fallback

Set `targetAssembly=AS2ModLoader\AS2.Bootstrap.dll` in `doorstop_config.ini`. The bootstrap then
re-asserts that key on every launch, so a patch update costs one run rather than a manual repair.

This is the fallback and not the recommendation, because it modifies a file the community patch
owns.

## The split packages

The release carries the same files as two smaller archives, for anyone who wants the pieces
separately:

| Package | What it is |
| --- | --- |
| `AS2ModLoader-<version>.zip` | BepInEx and the bootstrap. Required by every mod, and what the Steam launch option points at |
| `AS2ModApi-<version>.zip` | The shared mod API alone — one DLL into `BepInEx\plugins\` |

Same files either way, so installing the combined archive and later updating `AS2ModApi` on its
own works fine. That is the point of the split: the API changes when events are added, the loader
changes almost never, and nobody should re-download BepInEx for an event signature.

**Installing by hand, take the combined archive.** Two downloads buy you nothing.

## Uninstalling

Drop the launch option and delete `AS2ModLoader\` and `BepInEx\`. If you used the ini install, set
the key back to the community patch's own target:

```ini
targetAssembly=Audiosurf2_Data\Updater\PatchUpdaterPreloader.dll
```

Set that value explicitly rather than restoring a `doorstop_config.ini.*-backup` file. A game
folder that has held more than one loader accumulates several, and they are named for when they
were taken, not for what they hold. A backup called "pre-bepinex" may well carry a previous mod
loader's target rather than the patch's, and restoring it puts that loader back in the slot.

[rel]: https://github.com/wmessick00/AS2ModFramework/releases/latest
[patch]: https://www.moddb.com/mods/audiosurf-2-community-patch
