# The Loading Chain

How the game gets from starting up to running your plugin, and why the framework needs a bootstrap
in the middle. Read this if mods are not loading and the logs on [Deploying and Logs](Deploying-and-Logs)
do not make it clear which step failed.

## The chain

```
Audiosurf2.exe
  └─ winhttp.dll                    UnityDoorstop 3.4.1, shipped by the community patch
       └─ AS2ModLoader\AS2.Bootstrap.dll        <- the doorstop's one target
            ├─ 1. chain-load PatchUpdaterPreloader.dll   (the patch keeps auto-updating)
            ├─ 2. re-assert doorstop_config.ini          (ini install only)
            ├─ 3. point DOORSTOP_INVOKE_DLL_PATH at BepInEx
            └─ 4. BepInEx\core\BepInEx.Preloader.dll :: Doorstop.Entrypoint.Start()
                   └─ BepInEx chainloader
                        ├─ BepInEx\plugins\AS2.ModApi.dll
                        └─ BepInEx\plugins\YourMod.dll   (and any other mod)
```

Each step in the bootstrap is caught on its own. If one fails, `bootstrap.log` says which one, and
the steps after it still run.

The community patch's preloader goes first on purpose. If BepInEx is broken, the patch can still
update itself.

## Why there is a bootstrap at all

### The entry points do not match

| | What it calls or exposes |
| --- | --- |
| Doorstop 3.4.1, from the community patch | Calls `*:Main`, a static `Main` in any class |
| Doorstop 4.5.0, in the BepInEx zip | Calls `Doorstop.Entrypoint:Start` |
| `BepInEx.Preloader.dll` 5.4.23.5 | Only exposes `Doorstop.Entrypoint.Start()`. There is no `Main` |

If you point the patch's doorstop straight at `BepInEx.Preloader.dll`, nothing happens and nothing
is logged. The bootstrap has the `Main` that Doorstop 3 looks for, and it calls `Start()` for you.

### A normal BepInEx install breaks the patch

BepInEx's installer writes its own `winhttp.dll` and `doorstop_config.ini` into the game folder.
The community patch ships both of those files and puts them back on its next update. At that point
BepInEx stops loading, and nothing is left running to fix it.

The bootstrap leaves `winhttp.dll` alone. With the launch option install it does not touch
`doorstop_config.ini` either, so no file the patch owns is changed.

## Why other BepInEx games do not need a launch option

On most games, you extract BepInEx into the game folder and start the game. Windows loads
`winhttp.dll` from the game folder before the system one, and Doorstop reads its target from
`doorstop_config.ini`.

Audiosurf 2 cannot do that, because the community patch already owns both files. So the framework
uses Doorstop's command-line override, `--doorstop-target`, to point the patch's existing doorstop
at the bootstrap. Doorstop 3.4.1 accepts that flag, and a value on the command line wins over the
ini file. The Vortex extension's launcher passes the same flag.

## The environment variable that matters

BepInEx works out where its own folders are from `DOORSTOP_INVOKE_DLL_PATH`. Doorstop sets that to
the DLL it called, which is the bootstrap in `AS2ModLoader\`. Left as it is, BepInEx would decide its
root is `AS2ModLoader\` and find no plugins, no config and no core assemblies.

The bootstrap sets it to `<game>\BepInEx\core\BepInEx.Preloader.dll` before it calls `Start()`.
BepInEx then works out `BepInEx\core` and `BepInEx\`, the same as a stock install.

The other three Doorstop variables, `DOORSTOP_PROCESS_PATH`, `DOORSTOP_MANAGED_FOLDER_DIR` and
`DOORSTOP_DLL_SEARCH_DIRS`, describe the game and are left as Doorstop set them.

## The ini install

With the ini install, Doorstop finds the bootstrap through `targetAssembly` in
`doorstop_config.ini`. A community patch update can reset that key, so the bootstrap writes it back
on every launch and logs `Repaired doorstop_config.ini` when it had to.

If another program has the file open, the bootstrap tries 3 times, 50 ms apart, then leaves it for
the next launch and logs a warning. When the game was started with `--doorstop-target`, the
bootstrap does not open the file at all.

The patch chain always points at `Audiosurf2_Data\Updater\PatchUpdaterPreloader.dll`. The bootstrap
does not read the old value out of the ini, because that value can be another mod loader's target.

## If a future patch ships Doorstop 4

Doorstop 4 calls `Doorstop.Entrypoint:Start`, which is what BepInEx already exposes, so the entry
point problem goes away. The file ownership problem does not. BepInEx's installer would still
overwrite files the patch owns, so you would still install through the bootstrap.
