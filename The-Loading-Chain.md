# The Loading Chain

How a mod gets from "DLL on disk" to "running in the game", and why it is shaped this way.

## The chain

```
Audiosurf2.exe
  └─ winhttp.dll                    UnityDoorstop 3.4.1, shipped by the community patch
       │                            resolves the method descriptor "*:Main"
       └─ AS2ModLoader\AS2.Bootstrap.dll        <- doorstop's single target slot
            ├─ 1. chain-load PatchUpdaterPreloader.dll   (patch auto-update survives)
            ├─ 2. re-assert doorstop_config.ini          (ini install only, skipped entirely
            │                                             when --doorstop-target was used)
            ├─ 3. repoint DOORSTOP_INVOKE_DLL_PATH       (BepInEx's layout depends on it)
            └─ 4. BepInEx\core\BepInEx.Preloader.dll :: Doorstop.Entrypoint.Start()
                   └─ BepInEx chainloader
                        ├─ BepInEx\plugins\AS2.ModApi.dll         (patches the game)
                        └─ BepInEx\plugins\AS2.SkinSettings.dll   (and any other mod)
```

## Why the bootstrap exists

Two independent reasons, either of which alone would be enough.

### 1. The entry-point conventions do not meet

| | Descriptor it calls or exposes |
| --- | --- |
| Doorstop 3.4.1, installed, from the patch | `*:Main` — a static `Main` in any class |
| Doorstop 4.5.0, in the BepInEx zip, not installed | `Doorstop.Entrypoint:Start` |
| `BepInEx.Preloader.dll` 5.4.23.5 | **only** `Doorstop.Entrypoint.Start()`. There is no `Main` |

Pointing the patch's doorstop straight at `BepInEx.Preloader.dll` therefore does nothing at all, and
does it silently.

Verified two ways: by reading `BepInEx.Preloader/Entrypoint.cs` on the `v5-lts` branch, and by
finding the literal `*:Main` inside the installed `winhttp.dll`.

### 2. Installing BepInEx normally is worse than a shim

BepInEx's installer writes `winhttp.dll` and `doorstop_config.ini` into the game root. Both are in
the community patch's update payload, so the next patch update reverts them.

BepInEx then stops loading entirely, and no code of ours is left running in-process to notice or
repair it. The failure is silent and permanent until someone reinstalls by hand.

The bootstrap leaves `winhttp.dll` completely alone. On the preferred launch-option install it does
not touch `doorstop_config.ini` either, so no file the community patch owns is modified at all. On
the fallback install it contests exactly one key.

## The environment variables

BepInEx's preloader reads exactly four, all of them already set by Doorstop 3.4.1.

| Variable | Used for | Overridden? |
| --- | --- | --- |
| `DOORSTOP_INVOKE_DLL_PATH` | **BepInEx's entire directory layout** | **Yes, this is the critical fix-up** |
| `DOORSTOP_PROCESS_PATH` | Game exe path | No, it describes the game |
| `DOORSTOP_MANAGED_FOLDER_DIR` | `Audiosurf2_Data\Managed` | No |
| `DOORSTOP_DLL_SEARCH_DIRS` | Extra probe paths | No |

The first one matters because of these two lines in BepInEx's entry point:

```csharp
preloaderPath = Path.GetDirectoryName(Path.GetFullPath(EnvVars.DOORSTOP_INVOKE_DLL_PATH));
string bepinPath = Utility.ParentDirectory(Path.GetFullPath(EnvVars.DOORSTOP_INVOKE_DLL_PATH), 2);
```

Doorstop sets that variable to whatever it invoked — the bootstrap, in `AS2ModLoader\`. Left alone,
BepInEx would conclude its root was `AS2ModLoader` and find no plugins, no config and no core
assemblies.

Setting it to `<game>\BepInEx\core\BepInEx.Preloader.dll` yields `preloaderPath = BepInEx\core` and
`bepinPath = BepInEx`, which matches a stock install exactly.

### Why there is no assembly-resolution problem

`Start()` touches only `EnvVars` and `Utility`, both defined *inside* `BepInEx.Preloader.dll`. It
installs its own `AssemblyResolve` handler and only then reflectively invokes `PreloaderPreMain`,
which is the first thing to need `BepInEx.dll`. BepInEx's own source comment says this ordering is
deliberate.

So `Assembly.LoadFrom` on the preloader is sufficient. The bootstrap does not need to pre-resolve
anything.

## Ordering inside the bootstrap

The community patch's preloader is chained **first**, before BepInEx. If BepInEx is broken, the patch
must still be able to update itself out of that state. Every step is independently try-caught for the
same reason.

The chain target is a **constant**, `Audiosurf2_Data\Updater\PatchUpdaterPreloader.dll`, and not
"whatever we displaced from the ini". Reading the displaced value back would happily resurrect a
competing mod loader — and the settings mod that held this slot before BepInEx re-asserted itself
into `doorstop_config.ini` three times per session, so it would have fought for the slot on every
launch.

## Rewriting doorstop_config.ini

Only on the ini install. The launch-option install returns long before reaching any of it.

The read and the write share one `FileStream` opened with `FileShare.None`, so a competing writer
gets a sharing violation instead of an interleave. Read, close, then write back would let whatever
the other writer put there be lost, or let the two land together and leave a file that is neither
version — and this is the file that decides whether any mod loads at all.

When the bootstrap is the one locked out, it retries **3 times, 50 ms apart**, then leaves the file
for the next launch and says so in `bootstrap.log`. The wait is short on purpose: this runs before
Unity starts, so it is time the player spends looking at nothing.

The new content is written down before the file is truncated, rather than after. Truncating first
leaves a moment where `doorstop_config.ini` is empty on disk, and a machine that loses power inside
that moment costs the player the mod loader and the patch's auto-updater together. The worst this
ordering can leave behind is a fragment of a longer old file, which doorstop reads as one unknown
key.

The bytes are unchanged for any file this touches: UTF-8 with no byte order mark, and
`Environment.NewLine` between the lines.

## If a future patch ships Doorstop 4

Doorstop 4 exposes `Doorstop.Entrypoint:Start` rather than `*:Main`, which is what BepInEx's preloader
already wants. The bootstrap would then be unnecessary for reason 1, though reason 2 still stands:
BepInEx's own installer would still overwrite files the patch owns.
