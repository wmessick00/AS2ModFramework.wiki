# Targets and Keys

A target is one skin or one mode. A key is the name you store data against for it, for example
`skins/Rainbowdrive`.

Every key in the API comes through `TargetResolver`, including the ones on
`AS2Events.SelectionChanged` and `CurrentKey`. Use these keys for any per-skin or per-mode data.

| Member | Signature |
| --- | --- |
| `Enumerate` | `static List<Target> Enumerate(string fileName)` |
| `HasFile` | `static bool HasFile(string key, string fileName)` |
| `ReadFile` | `static string ReadFile(string key, string fileName)` |
| `OpenFile` | `static Stream OpenFile(string key, string fileName)` |
| `KeyForFolder` | `static string KeyForFolder(string absoluteFolder)` |
| `Normalize` | `static string Normalize(string relativePath)` |
| `FolderForKey` | `static string FolderForKey(string key)` |
| `GameRoot` | `static string GameRoot { get; }` |
| `SkinsDir` | `static string SkinsDir { get; }` |
| `ModsDir` | `static string ModsDir { get; }` |
| `DefaultSchemaFileName` | `const string = "modsettings.lua"` |

## Listing targets

```csharp
foreach (Target t in TargetResolver.Enumerate(TargetResolver.DefaultSchemaFileName))
    Logger.LogInfo(t.Kind + " " + t.Key + " at " + t.FolderPath);
```

`Enumerate` looks through `skins\`, `mods\`, and each mode's own `skins\` folder, and returns every
target that has the file you name. Skins come first, then modes, each sorted by name. Pass
`DefaultSchemaFileName` unless your mod looks for a file of its own.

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

## Reading a file from a target's folder

```csharp
string schema = TargetResolver.ReadFile(key, "modsettings.lua");
if (schema == null) return;   // no such file, or refused
```

`ReadFile` returns the whole text of the file, or null. `OpenFile` gives you the stream instead, and
you dispose it. Both return null when the key or the file name is refused, when the file is not
there, or when the file turns out to be outside the target's folder.

Use these instead of `FolderForKey` plus `File.ReadAllText`. They open the file first and then check
where it really is, on the open handle, so the folder cannot be swapped for a link in between. Keep
`FolderForKey` for when you need the folder itself, to list it or to write into it.

`fileName` follows the same rules as a data file name, see [AS2Paths](AS2Paths#what-a-file-name-cannot-be).

## The folder layouts

These are the layouts the game itself loads from, and each one gets a key:

```
skins/<name>                 plain local skin
skins/<steamid>/<name>       Steam Workshop skin (the container folder name is all digits)
mods/<mode>/skins/<name>     skin that belongs to one mode
mods/<name>                  plain local mode
mods/<steamid>/<name>        Steam Workshop mode
```

A folder is treated as a Workshop container when its name is all digits and it does not have the
schema file directly inside it. So a local skin you named `2024` still counts as a skin, as long as
it ships `modsettings.lua`.

## Key casing

The game spells the same skin two ways depending on where you get it from. Browsing the selector
gives `skins/rainbowdrive`, and once a song is set up it gives `skins/Rainbowdrive`. `Normalize`
resolves every key to the casing of the real folder on disk, so you always get one spelling.

Make sure you build every key through `Normalize`, `KeyForFolder`, or the events. Do not build one
from a string yourself.

Under Proton on Linux, the file system is case-sensitive, so `skins/Test` and `skins/test` can be
two real folders with two keys. If a key matches more than one folder apart from case, and none of
them is spelled exactly that way, the key is refused and the log asks the player to rename one.

## What Normalize refuses

- A path with `.` or `..` segments. It is refused, not collapsed
- An absolute path

`FolderForKey` applies the same checks to a key on the way back in. Every method returns null for a
refused key, so treat null as "no target".

## Linked folders are refused

If any folder below the game root is a junction or a symbolic link, the framework refuses it and logs
a warning that names it. A link can point outside the game folder while its path still looks like it
is inside.

This has a few effects you should know about:

- If you moved `<game>\skins` to another drive with a junction, the game still loads those skins, but
  the framework does not list them and does not store settings for them
- The game folder itself is never checked, only folders below it. A Steam library reached through a
  junction is fine
- A linked file inside a real folder is allowed, for example a symlinked `modsettings.lua`
- A folder whose attributes cannot be read is treated as linked

## GameRoot

`GameRoot` is the absolute path of the Audiosurf 2 install, as BepInEx resolved it from the running
game. You do not need to work it out from your own assembly's location.
