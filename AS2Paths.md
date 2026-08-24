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
BepInEx\config\   plugin configuration   (BepInEx's own, use ConfigEntry<T>)
BepInEx\data\     content data           (this class)
```

BepInEx gives every plugin `BepInEx\config\` for its **own** settings — the knobs that configure the
mod itself, in BepInEx's `.cfg` format.

That is not the same thing as data a mod keeps *about game content*: which palette the player picked
for one skin, a per-mode score history, notes attached to a song. Those are keyed by content rather
than by the mod, they are often not `.cfg` shaped, and a player clearing plugin config to fix a
misbehaving mod should not lose them.

BepInEx 5 defines no location for that, so `BepInEx\data\` is the convention for Audiosurf 2.

One shared folder rather than a folder for each mod keeps the game directory clean, and keeps
everything a player might want to back up or copy between installs in one place.

## Naming a data file

```csharp
string path = AS2Paths.DataFile("skin-settings.json");
```

Name it after **the mod, not the data** — `skin-settings.json`, not `settings.json` — because the
folder is shared.

`DataDir` is created on first use, so a caller can simply write to whatever `DataFile` returns.

Key your data by putting the key *inside* one file. Do not spell it into the file's name. See
[Targets and Keys](Targets-and-Keys).

## What a file name may not be

`DataFile` throws on anything but a plain file name, and that is deliberate rather than defensive.
The tempting way to name a per-skin file is after its storage key, and a storage key is built from a
Steam Workshop folder name that somebody else chose.

Refused:

- A separator, a drive qualifier or a stream qualifier. `Path.Combine` takes a rooted name whole and
  throws the data folder away entirely
- The dot names, `.` and `..`
- Anything in `Path.GetInvalidFileNameChars`
- A Windows device name: `CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`, `COM0`–`COM9`,
  `LPT0`–`LPT9`

The device comparison uses the part of the name in front of the first dot, with the spaces around it
removed. So `nul.json`, `NUL`, `nul.` and `nul .txt` are all refused, while `console.json`,
`com.json` and `com10.json` are ordinary names and pass.

### Why a device name matters

Win32 opens the device instead of a file for these, and the failure is silent in both directions.
`File.WriteAllText` on `BepInEx\data\nul.json` reports success, writes nothing, and leaves no file
behind. The mod reads back nothing the next launch, with no exception anywhere to explain it.

Every other rejection here stops a write landing in the wrong place. This one stops a write landing
nowhere at all.

### How far the rule reaches depends on the Windows build

| Behaviour of | `<dir>\nul` | `<dir>\nul.json` |
| --- | --- | --- |
| What Microsoft documents, and Windows 10 | device | device |
| Windows 11 build 26200 | device | ordinary file |

The 26200 row was checked through `cmd.exe` and `File.WriteAllText` together, so it is Windows and
not one runtime. .NET Framework refuses a bare `nul` itself with `NotSupportedException`; Mono 2017,
which is what the game runs, promises nothing of the kind.

The same file name therefore keeps one player's settings and loses another player's. That is the
argument for refusing by name rather than attempting the write and reading the result.

## Moving data from an older location

```csharp
AS2Paths.MigrateDataFile(oldPath, "skin-settings.json");
```

Moves a file a mod used to keep somewhere else into the shared data folder, once.

It does nothing if the destination already exists, so it cannot clobber newer data, and it never
throws — failing to migrate is worth a log line, not a broken mod. It returns true only when a file
was actually moved.

`RemoveIfEmpty` deletes the old directory afterwards if nothing is left in it.

## Writing to it

`AS2Paths` says where a file goes. [AS2Store](AS2Store) says how to put it there without losing it.
