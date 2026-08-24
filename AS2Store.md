# AS2Store

Reading and writing a mod's own data file without losing it.

[AS2Paths](AS2Paths) says where a file goes. This says how to put it there.

| Member | Signature |
| --- | --- |
| `Read` | `static string Read(string path)` |
| `WriteAtomic` | `static bool WriteAtomic(string path, string contents)` |
| `Quarantine` | `static string Quarantine(string path)` |

## Text, not JSON, and deliberately so

The game ships Newtonsoft.Json and a mod is welcome to use it. This framework does not, because a
serialiser in the shared API means every mod inherits its version and its settings.

What is actually hard here is not turning an object into a string. It is the two file operations
below, which are easy to write and easy to write wrongly.

## Reading

```csharp
string json = AS2Store.Read(AS2Paths.DataFile("skin-settings.json"));
if (json == null) json = "{}";      // first run, or unreadable
```

Absent and unreadable are both null, on purpose.

- A mod's first run has no file
- A mod that has to tell the two apart is a mod about to lose the player's data over a transient
  sharing violation

Treat null as "start empty". Never as "the player has no data, so overwrite".

## Writing

```csharp
if (!AS2Store.WriteAtomic(path, json))
    Logger.LogWarning("Could not save settings");
```

Returns false rather than throwing. A failed save is worth reporting. It is not worth taking the
mod down for.

## What atomic means here

`File.Replace` does the swap where it can. It fails on a cross-volume move and on some network
shares. The fallback is where the care goes.

The old fallback was two unguarded calls — `File.Delete(path)`, then `File.Move(temp, path)`.

- The move fails after the delete already succeeded (an AV scanner, a transient sharing violation,
  a full disk)
- The outer catch deletes the temp file as cleanup
- The previous save is already gone
- Both copies lost, reported as an ordinary write failure

The fallback renames aside instead of deleting:

1. Previous save moves to a `.bak` name
2. New content moves into place
3. Renamed-aside copy is dropped, and restored if step 2 failed

Every step leaves both files present under their own names, or leaves exactly the swap
`File.Replace` would have made. Nothing is deleted before its replacement is confirmed on disk.

## Quarantine

```csharp
string moved = AS2Store.Quarantine(path);   // null when there was nothing to move
```

For a file that will not parse. Renames it aside rather than deleting it, so the next launch starts
clean and the player's data is still recoverable by hand.

Keeps 5 copies of one file. Oldest dropped after that.

The timestamp carries fractional seconds, which is not decoration:

- The trim decides what to drop by sorting the names, so the names have to sort into the order they
  were made
- A whole-second stamp does not — several failures in one second collide
- A numeric suffix to disambiguate makes it worse, because `-` sorts before `.`, so the un-suffixed
  name (the oldest of the group) ends up last

The first version did exactly that and trimmed the newest copy every time.

## Testing

No game type, no Unity type. Covered by the cold checks rather than by launching the game — see
[Deploying and Logs](Deploying-and-Logs).
