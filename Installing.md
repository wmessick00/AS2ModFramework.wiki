# Installing

You can install the framework through Vortex or by hand. Both end with the same files in the game
folder.

## Requirements

- Audiosurf 2 on Steam
- The [Audiosurf 2 Community Patch][patch], installed first. It ships the `winhttp.dll`
  UnityDoorstop the framework attaches to. It is not on Nexus, so Vortex cannot get it for you

BepInEx 5.4.23.5 `win_x64` comes inside the framework's archive, so you do not download it
separately. Do NOT install BepInEx on its own over the top. Its installer replaces the community
patch's `winhttp.dll` and `doorstop_config.ini`, which breaks the patch and the framework at the same
time. BepInEx 6 has a different plugin API and will not work either.

## Installing with Vortex

1. Install the Audiosurf 2 extension for Vortex from [its Nexus page][vortex-ext]. If Vortex has not
   listed it yet, download the zip from the Files tab and drag it onto Vortex's Extensions page,
   then restart Vortex.
2. Let Vortex manage Audiosurf 2. It finds the game through Steam.
3. When Vortex sets the game up and the mod loader is missing, it offers to download and install
   AS2ModFramework from [Nexus][nexus]. Accept it.
4. Launch the game with Vortex's Play button. The extension adds an "Audiosurf 2 (modded)" launcher
   that passes the doorstop argument for you. Steam has to be running.

If you start the game from Steam instead of Vortex, mods do not load unless you also add the launch
option from step 3 of *Installing by hand*. The extension shows you the exact string to paste.

## Installing by hand

### 1. Download and check the archive

Download `AS2ModFramework-<version>.zip` from [Nexus][nexus] or the [GitHub releases][rel]. The
GitHub release also has a `.sha256` file for each zip. If you got it from GitHub, check the hash:

```powershell
Get-FileHash .\AS2ModFramework-<version>.zip -Algorithm SHA256
```

The result should match the hash in the `.sha256` file.

### 2. Extract into the game folder

Extract it so `AS2ModLoader\` and `BepInEx\` sit next to `Audiosurf2.exe`. To find the game folder
in Steam, right-click Audiosurf 2 and pick Manage, Browse local files.

### 3. Add the Steam launch option

Right-click Audiosurf 2 and pick Properties, General, Launch Options. Paste:

```
--doorstop-target "C:\Program Files (x86)\Steam\steamapps\common\Audiosurf 2\AS2ModLoader\AS2.Bootstrap.dll"
```

Change the folder to your own game folder if it is somewhere else. Make sure the path is the full
absolute path and stays in quotes. A wrong path gives no error, the game just starts with no mods.

## Checking it worked

Start the game, then look at two files in the game folder:

- `AS2ModLoader\bootstrap.log` ends with `Handed off to BepInEx`
- `BepInEx\LogOutput.log` ends with `Chainloader startup complete`

If a `preloader_*.log` file shows up in the game folder, BepInEx hit an error while it started. See
[Deploying and Logs](Deploying-and-Logs) for how to read these. If you still cannot tell what went
wrong, open an issue on [GitHub][issues] with all three logs attached.

## The ini install

If you cannot use a launch option, set this in the game folder's `doorstop_config.ini`:

```ini
targetAssembly=AS2ModLoader\AS2.Bootstrap.dll
```

The bootstrap writes that key back every time the game starts, so a patch update that resets the
file costs you one launch, not a manual repair. Generally use the launch option instead, because this
edits a file the community patch owns.

## The split packages

The GitHub release also has the same files split into two smaller zips. Nexus only carries the
combined one, and that is the one to use with Vortex.

| Package | What is in it |
| --- | --- |
| `AS2ModLoader-<version>.zip` | BepInEx and the bootstrap. This is what the launch option points at |
| `AS2ModApi-<version>.zip` | Only `BepInEx\plugins\AS2.ModApi.dll` |

The files are identical either way. The split exists so you can update `AS2ModApi` on its own,
since it changes a lot more often than the loader does. If you are installing for the first time,
take the combined zip.

## Uninstalling

1. Remove the launch option, or in Vortex, remove the mods and stop using the modded launcher.
2. Delete `AS2ModLoader\` and `BepInEx\` from the game folder.
3. If you used the ini install, set the key back to the community patch's own value:

   ```ini
   targetAssembly=Audiosurf2_Data\Updater\PatchUpdaterPreloader.dll
   ```

Type that value in yourself. Do not restore a `doorstop_config.ini.*-backup` file. If the folder has
had more than one mod loader in it, a backup can hold the old loader's target, and restoring it puts
that loader back.

[patch]: https://audiosurf2.info/download/windows
[nexus]: https://www.nexusmods.com/audiosurf2/mods/1
[vortex-ext]: https://www.nexusmods.com/site/mods/2315
[rel]: https://github.com/wmessick00/AS2ModFramework/releases/latest
[issues]: https://github.com/wmessick00/AS2ModFramework/issues
