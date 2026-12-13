# Deploying and Logs

How to get your mod into the game, and how to tell from the logs whether it loaded.

## Where your DLL goes

Copy your built DLL into `<game>\BepInEx\plugins\`, next to `AS2.ModApi.dll`. Nothing else needs to
move.

```bash
GAME="/c/Program Files (x86)/Steam/steamapps/common/Audiosurf 2"
cp bin/Release/net35/YourMod.dll "$GAME/BepInEx/plugins/"
```

Do NOT copy BepInEx's own `winhttp.dll` or `doorstop_config.ini` into the game folder from a BepInEx
download. Those names belong to the community patch, see [The Loading Chain](The-Loading-Chain).

## The logs

| Log | What it covers |
| --- | --- |
| `<game>\AS2ModLoader\bootstrap.log` | Everything before BepInEx starts. Rewritten on every launch |
| `<game>\BepInEx\LogOutput.log` | Everything after: plugin loads, your `Logger` calls, Harmony warnings |
| `<game>\preloader_*.log` | Only exists if BepInEx's preloader threw. If you see one, that is the problem |
| `%USERPROFILE%\AppData\LocalLow\Audiosurf, LLC\Audiosurf 2\output_log.txt` | The Unity player log, including Lua `print` output from skins |

There is also an `output_log.txt` under `Audiosurf2_Data\`. That copy is old, so read the one under
`LocalLow`.

```bash
GAME="/c/Program Files (x86)/Steam/steamapps/common/Audiosurf 2"
cat "$GAME/AS2ModLoader/bootstrap.log"
cat "$GAME/BepInEx/LogOutput.log"
ls "$GAME"/preloader_*.log 2>/dev/null && cat "$GAME"/preloader_*.log || echo "none (good)"
```

## What a good run looks like

`bootstrap.log`, with the launch option install:

```
INFO  AS2.Bootstrap starting. Game root: C:\...\Audiosurf 2
INFO  Chained into the community patch preloader.
INFO  Doorstop was targeted on the command line; leaving doorstop_config.ini untouched.
INFO  Handed off to BepInEx. See BepInEx\LogOutput.log from here on.
```

`LogOutput.log` starts with a header describing the environment, then the chainloader:

```
BepInEx 5.4.23.5 - Audiosurf2
Running under Unity v2017.4.40.7214086
CLR runtime version: 2.0.50727.1433
Supports SRE: True
System platform: Bits64, Windows
...
Chainloader started
2 plugins to load
Loading [Audiosurf 2 Mod API 0.4.0]
Loading [Your Mod 1.0.0]
Chainloader startup complete
```

If your plugin is not in the `Loading` list, BepInEx did not find it. Check that the DLL is directly
in `BepInEx\plugins\` and that it targets `net35`.

## Lines you can ignore

These show up on a working install and do not mean anything is wrong.

| Line | Why it is there |
| --- | --- |
| `AccessTools.Property: Could not find property ... Application ... isBatchMode` | BepInEx checks for a Unity 2018 API that a 2017 game does not have |
| `error failed to parse songid from song` | The game logs this on its own, mods or not |
| `path error for: ...\tooltip_EN.txt` | A skin that does not ship an optional file |

## Build errors

| Error | Cause and fix |
| --- | --- |
| `CS0305: Action<T> requires 1 type arguments` | `Action`, `Action<T1,T2>`, `Func<>` and `HashSet<T>` are in System.Core. Add the reference |
| `CS0246: HashSet<> not found` | Same as above |
| `CS0117` on `string.IsNullOrWhiteSpace` | It does not exist in net35. Use `string.IsNullOrEmpty` and check for whitespace yourself |
| `MSB3644: framework .NETFramework 3.5 not found` | No .NET 3.5 targeting pack is installed. Either install one, or copy the `_TargetFrameworkDirectories` workaround from `Directory.Build.props` in the AS2ModFramework repository |
| `MSB4025: XML comment cannot contain '--'` | A double hyphen inside a comment in your `.csproj`. Reword it |
