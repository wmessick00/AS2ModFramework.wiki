# Targets and Keys

A target is one skin or one mode. A key names it stably enough to store data against.

Keys are the currency of the whole API. They are what the game's relative paths normalise into, and
what a mod should use to store per-skin or per-mode data.

| Member | Signature |
| --- | --- |
| `Enumerate` | `static List<Target> Enumerate(string fileName)` |
| `HasFile` | `static bool HasFile(string key, string fileName)` |
| `KeyForFolder` | `static string KeyForFolder(string absoluteFolder)` |
| `Normalize` | `static string Normalize(string relativePath)` |
| `FolderForKey` | `static string FolderForKey(string key)` |
| `GameRoot` | `static string GameRoot { get; }` |
| `SkinsDir` | `static string SkinsDir { get; }` |
| `ModsDir` | `static string ModsDir { get; }` |
| `DefaultSchemaFileName` | `const string = "modsettings.lua"` |

## Enumerating

```csharp
foreach (Target t in TargetResolver.Enumerate(TargetResolver.DefaultSchemaFileName))
    Logger.LogInfo(t.Kind + " " + t.Key + " at " + t.FolderPath);
```

`Enumerate` walks `skins\` and `mods\` and returns every target that ships the named file. Pass
`DefaultSchemaFileName` for the usual case.

`HasFile(key, fileName)` answers the same question for one key.

## The Target type

```csharp
public sealed class Target
{
    public string Key;              // "skins/Rainbowdrive"
    public string FolderPath;       // absolute path on disk
    public string Name;             // display name
    public SelectorKind Kind;       // Skin or Mode
}
```

`ToString()` returns the key.

## The folder shapes that must key correctly

Taken from `RingDesignManager.FindSkins` and `ModeSelect.GetModFolders` in the decompiled game.

```
skins/<name>                 plain local skin
skins/<steamid>/<name>       Steam Workshop item (container folder name is all digits)
mods/<mode>/skins/<name>     skin dedicated to one mode
mods/<name>                  plain local mode
mods/<steamid>/<name>        Steam Workshop mode
```

## Steam Workshop folders

A Workshop container is told apart from a real target by an all-digits folder name **and** the
absence of the schema file.

The digits test alone was not enough. A plain local skin named with digits — `skins/2024`, `mods/7`
— matched it, so the code only looked *inside* the folder and never considered the folder itself. It
was silently skipped, with no warning.

A real Workshop container never carries the schema file directly; only the items inside it do. So a
digit-named folder that ships the file itself is treated as a target.

## Key casing is not stable

The game reports the same skin as `skins/rainbowdrive` or `skins/Rainbowdrive` depending on how you
got there. Browsing the selector yields one spelling, and the same skin reports the other once a song
is set up.

It only *looks* harmless, because Windows paths are case-insensitive and the one dictionary that
matters happens to use `OrdinalIgnoreCase`.

Keys reach mods' saved JSON, so two spellings of one skin is a bug waiting to strand somebody's
settings. **Build every key through `Normalize`**, which resolves the real on-disk casing.

## What Normalize refuses

- A path with `.` or `..` segments, rejected rather than collapsed. A key names a folder inside the
  install, so anything that climbs is either the game behaving in a way nobody has seen or somebody
  feeding the API a path it should not follow
- An absolute path, for the same reason

`FolderForKey` applies the same check in the other direction, on the way back in. The two guards are
deliberately symmetric: `Normalize` is the method documented as *producing* a key, and a key does not
stay here. It is handed to mods, written into their saved JSON, and combined with paths by code this
API never sees.

Every caller already treats null as "no target".

## A junction is refused, not followed

Containment is settled by comparing the resolved path against the game root **as a string**, and that
test cannot see a reparse point. `<game>\skins\Foo` reads as inside the install whether the folder is
really there or is a junction to `D:\anything`, and `Directory.GetDirectories` and `File.Exists`
follow it out either way. Creating a junction on Windows needs no elevation, so this is not an exotic
case.

Every path component *below* the game root therefore also goes through a reparse point check, and a
linked one is refused with a warning naming it.

It is a reject rather than a resolve-and-re-check because resolving a reparse point to its target
needs .NET 6 or P/Invoke, and this assembly is net35 with neither.

The consequences are the trade-off, not oversights:

- **Junctioning `<game>\skins` onto another drive stops working here.** People really do this for
  disk space. Those skins keep loading, because the game does not care, but this framework will not
  list them and will not store settings for them. The log says which folder and why
- **The game root itself is never judged**, only components below it. BepInEx resolves the root from
  the running process, and a Steam library reached through a junction is an ordinary setup
- **A linked *file* inside a real folder is allowed.** A symlinked `modsettings.lua` yields no key
  claiming to be install content. It only means the bytes came from elsewhere, chosen by somebody who
  could already write into the game folder
- **Attributes that cannot be read count as linked.** A guard that cannot answer has to refuse, or a
  failed attribute call quietly switches the check off

## GameRoot

```csharp
public static string GameRoot { get; }   // absolute path of the Audiosurf 2 install
```

BepInEx has already resolved this from the process path by the time any plugin loads, so there is
nothing to derive. Mods used to walk up from their own assembly location and fall back to the working
directory, because they ran before Unity could be asked. That is no longer necessary.
