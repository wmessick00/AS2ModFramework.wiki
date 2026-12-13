# AS2Paths

Where an Audiosurf 2 mod keeps its data files.

| Member | Signature |
| --- | --- |
| `DataDir` | `static string DataDir { get; }` |
| `DataFile` | `static string DataFile(string fileName)` |
| `MigrateDataFile` | `static bool MigrateDataFile(string legacyPath, string fileName)` |
| `RemoveIfEmpty` | `static void RemoveIfEmpty(string directory)` |

## config against data

```
BepInEx\config\ — your mod's own settings, in BepInEx's .cfg format. Use ConfigEntry<T>
BepInEx\data\   — what your mod keeps about game content. Use this class
```

Data is things like the palette the player picked for one skin, a per-mode score history, or notes
on a song. It is keyed by content instead of by your mod, and it is often not `.cfg` shaped. A player
who clears plugin config to fix a misbehaving mod should not lose it.

BepInEx 5 has no folder for that, so `BepInEx\data\` is the Audiosurf 2 convention. It is one folder
shared by every mod, so everything worth backing up is in one place.

## Naming a data file

```csharp
string path = AS2Paths.DataFile("skin-settings.json");
```

- Name the file after your mod, not after the data. `skin-settings.json`, not `settings.json`,
  because the folder is shared
- `DataDir` is created the first time you use it, so you can write straight to whatever `DataFile`
  returns
- Keep per-skin or per-song data inside one file, keyed by the [key](Targets-and-Keys). Do not put
  the key in the file name

## What a file name cannot be

`DataFile` throws on anything that is not a plain file name. It refuses:

- A directory separator, a drive letter, or a `:` stream qualifier
- `.` and `..`
- Control characters, wildcards, and anything else in `Path.GetInvalidFileNameChars`
- A name that ends in a dot or a space
- A Windows device name: `CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`, `COM0` to `COM9`, and
  `LPT0` to `LPT9`

The device check looks at the part before the first dot, with spaces ignored. So `nul.json`, `NUL`
and `nul .txt` are refused, and `console.json`, `com.json` and `com10.json` are fine.

These rules exist because the name is often built from something you do not control, like a
Steam Workshop folder name. On some Windows builds, a write to `nul.json` reports success and goes
nowhere, so the player's data just disappears with no error. A name ending in a dot or a space opens
a different file on Windows than it does under Proton.

## Moving data from an older location

If your mod used to keep its data somewhere else, move it once on startup:

```csharp
AS2Paths.MigrateDataFile(oldPath, "skin-settings.json");
AS2Paths.RemoveIfEmpty(Path.GetDirectoryName(oldPath));
```

- `MigrateDataFile` does nothing if the destination already exists, so it cannot overwrite newer
  data
- It never throws. A failed move is a line in the log
- It returns true only when a file actually moved

`RemoveIfEmpty` deletes the old folder if nothing is left in it, and does nothing otherwise.

## Writing the file

`AS2Paths` tells you where the file goes. [AS2Store](AS2Store) reads and writes it without losing the
player's data.
