# AS2Paths

Where an Audiosurf 2 mod puts its files.

| Member | Signature |
| --- | --- |
| `DataDir` | `static string DataDir { get; }` |
| `DataFile` | `static string DataFile(string fileName)` |
| `MigrateDataFile` | `static bool MigrateDataFile(string legacyPath, string fileName)` |
| `RemoveIfEmpty` | `static void RemoveIfEmpty(string directory)` |

## config\ against data\

```
BepInEx\config\ — plugin configuration, BepInEx's own, use ConfigEntry<T>
BepInEx\data\   — content data, this class
```

Config is the knobs that configure the mod itself, in BepInEx's `.cfg` format.

Data is what a mod keeps about game content:

- which palette the player picked for one skin
- a per-mode score history
- notes attached to a song

Keyed by content, not by the mod. Often not `.cfg` shaped. And a player clearing plugin config to
fix a misbehaving mod should not lose them.

BepInEx 5 defines nothing for the second one, so `BepInEx\data\` is the AS2 convention.

One shared folder, not a folder per mod. Keeps the game directory clean, and keeps everything worth
backing up in one place.

## Naming a data file

```csharp
string path = AS2Paths.DataFile("skin-settings.json");
```

- Name it after the mod, not the data — `skin-settings.json`, not `settings.json`. The folder is shared
- `DataDir` is made on first use, so write to whatever `DataFile` returns
- Key data by putting the key inside one file. Do not spell it into the file name

Keys come from [Targets and Keys](Targets-and-Keys).

## What a file name may not be

`DataFile` throws on anything but a plain file name. Deliberate, not defensive: the tempting way to
name a per-skin file is after its storage key, and a storage key is built from a Steam Workshop
folder name somebody else chose.

Refused:

- a separator, a drive qualifier, a stream qualifier — `Path.Combine` takes a rooted name whole and
  throws the data folder away
- the dot names, `.` and `..`
- anything in `Path.GetInvalidFileNameChars`
- a Windows device name — `CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`, `COM0`–`COM9`, `LPT0`–`LPT9`

The device test uses the part in front of the first dot, spaces stripped. So `nul.json`, `NUL`,
`nul.` and `nul .txt` are all refused. `console.json`, `com.json` and `com10.json` pass.

### Why the device names matter

Win32 opens the device instead of a file, and it fails silently in both directions.
`File.WriteAllText` on `BepInEx\data\nul.json` reports success, writes nothing, leaves no file. The
mod reads back nothing next launch, with no exception anywhere to explain it.

Every other rejection stops a write landing in the wrong place. This one stops a write landing
nowhere at all.

### How far the rule reaches depends on the build

| Behaviour of | `<dir>\nul` | `<dir>\nul.json` |
| --- | --- | --- |
| What Microsoft documents, and Windows 10 | device | device |
| Windows 11 build 26200 | device | ordinary file |

Checked through `cmd.exe` and `File.WriteAllText` together, so it is Windows and not one runtime.
.NET Framework refuses a bare `nul` itself with `NotSupportedException`. Mono 2017, which is what
the game runs, promises nothing of the kind.

The same file name keeps one player's settings and loses another's. That is the argument for
refusing by name instead of trying the write and reading the result.

## Moving data from an older location

```csharp
AS2Paths.MigrateDataFile(oldPath, "skin-settings.json");
```

- Moves a file a mod used to keep elsewhere into the shared folder, once
- Does nothing if the destination exists, so it cannot clobber newer data
- Never throws. A failed migration is a log line, not a broken mod
- Returns true only when a file actually moved

`RemoveIfEmpty` drops the old directory afterwards if nothing is left in it.

## Writing to it

`AS2Paths` says where. [AS2Store](AS2Store) says how to put it there without losing it.
