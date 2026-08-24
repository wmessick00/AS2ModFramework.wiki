# Deploying and Logs

The game is the only test harness, and a human launches it. Each round costs a manual launch, so
batch everything into one.

## Where each file goes

```
build/AS2ModLoader/AS2.Bootstrap.dll  ->  <game>\AS2ModLoader\
build/plugins/AS2.ModApi.dll          ->  <game>\BepInEx\plugins\
build/plugins/AS2.Probe.dll           ->  <game>\BepInEx\plugins\   (dev only, remove when done)
your own mod DLL                      ->  <game>\BepInEx\plugins\
```

```bash
GAME="/c/Program Files (x86)/Steam/steamapps/common/Audiosurf 2"
cp build/plugins/AS2.ModApi.dll "$GAME/BepInEx/plugins/"
```

**Never copy BepInEx's own `winhttp.dll` or its `doorstop_config.ini` into the game.** They belong
to the community patch and to a different Doorstop generation — see
[The Loading Chain](The-Loading-Chain).

## Launch through Steam

Starting `Audiosurf2.exe` directly, outside Steam, can trigger a license popup. Launch from Steam.

Do not test on a copied game folder either. Audiosurf 2 needs `steam_api.dll` and CSteamworks, so a
copy outside the Steam library will not launch properly anyway.

## Say what to exercise

Whoever is driving cannot guess what your change touches. Name the actions.

| To exercise | Ask for |
| --- | --- |
| `SelectorOpened`, `SelectorClosed` | enter and leave the skin and mode screens |
| `SelectionChanged` | click through several entries |
| `LuaStateCreated`, injection | **play a song** — nothing else creates a Lua state |
| Persistence | change a value, quit, relaunch |
| Patch chain | just launch, then check `PatchUpdater.exe` ran |

## Where to look

| Log | Covers |
| --- | --- |
| `<game>\AS2ModLoader\bootstrap.log` | Pre-BepInEx: game root, patch chain, handoff. Truncated on every launch |
| `<game>\BepInEx\LogOutput.log` | Everything after the handoff: plugin loads, your `Logger` calls, Harmony warnings |
| `<game>\preloader_*.log` | **Only exists if BepInEx's preloader threw.** Its presence is itself the finding |
| `%LOCALAPPDATA%Low\Audiosurf, LLC\Audiosurf 2\output_log.txt` | Unity player log, including Lua `print` from skins |

```bash
GAME="/c/Program Files (x86)/Steam/steamapps/common/Audiosurf 2"
cat "$GAME/AS2ModLoader/bootstrap.log"
cat "$GAME/BepInEx/LogOutput.log"
ls "$GAME"/preloader_*.log 2>/dev/null && cat "$GAME"/preloader_*.log || echo "none (good)"
```

## What a healthy run looks like

`bootstrap.log` — three lines, in this order:

```
INFO  AS2.Bootstrap starting. Game root: C:\...\Audiosurf 2
INFO  Chained into the community patch preloader.
INFO  Handed off to BepInEx. See BepInEx\LogOutput.log from here on.
```

`LogOutput.log` — the header proves the environment, then the chainloader:

```
BepInEx 5.4.23.5 - Audiosurf2
Running under Unity v2017.4.40.7214086
CLR runtime version: 2.0.50727.1433
Supports SRE: True
System platform: Bits64, Windows
...
Chainloader started
2 plugins to load
Loading [Audiosurf 2 Mod API 0.1.0]
Loading [Audiosurf 2 Skin Settings 1.0.0]
Chainloader startup complete
```

## Noise that is not a problem

Do not chase these.

| Line | Why it is fine |
| --- | --- |
| `AccessTools.Property: Could not find property ... Application ... isBatchMode` | BepInEx probing for a Unity 2018+ API on a 2017 game |
| `error failed to parse songid from song` | Pre-existing game behaviour |
| `path error for: ...\tooltip_EN.txt` | Pre-existing, a skin missing an optional file |

## Prefer the cold checks

Two suites run with no game installed. Both should pass before anyone is asked for a launch.

```bash
dotnet run --project tests/AS2.ModApi.Tests       # path and key logic
dotnet run --project tests/AS2.Bootstrap.Tests    # doorstop_config.ini rewrite
```

Assembly shape can be confirmed without running the game either:

```powershell
$a = [System.Reflection.Assembly]::ReflectionOnlyLoadFrom("C:\...\AS2.Bootstrap.dll")
$a.ImageRuntimeVersion     # expect v2.0.50727
$a.GetTypes() | ForEach-Object { $_.FullName }
```

## Build failures

| Error | Cause and fix |
| --- | --- |
| `CS0305: Action<T> requires 1 type arguments` | `Action`, `Action<T1,T2>`, `Func<>` and `HashSet<T>` are in **System.Core**, not mscorlib. Add the reference |
| `CS0246: HashSet<> not found` | Same |
| `CS0117` on `string.IsNullOrWhiteSpace` | net35. It does not exist |
| `MSB3644: framework .NETFramework 3.5 not found` | No .NET 3.5 targeting pack is installed, and none is wanted. See the `_TargetFrameworkDirectories` workaround in `Directory.Build.props` |
| `MSB4025: XML comment cannot contain '--'` | A double hyphen inside a `.csproj` comment. Rephrase it |
