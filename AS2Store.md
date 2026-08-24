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

Absent and unreadable are both null, on purpose. A mod's first run has no file, and a mod that has
to tell the two apart is a mod about to lose the player's data over a transient sharing violation.

**Treat null as "start empty", never as "the player has no data, so overwrite".**

## Writing

```csharp
if (!AS2Store.WriteAtomic(path, json))
    Logger.LogWarning("Could not save settings");
```

Returns false rather than throwing. A failed save is worth reporting and is not worth taking the mod
down for.

## What atomic means here

`File.Replace` does the swap where it can. It fails on a cross-volume move and on some network
shares, and the fallback is where the care goes.

The fallback used to be two unguarded calls — `File.Delete(path)` then `File.Move(temp, path)`. A
failure on the move after the delete had already succeeded, from an AV scanner, a transient sharing
violation or a full disk, left the outer catch deleting the temp file as cleanup with the previous
save already gone. Both copies lost, reported as an ordinary write failure.

The fallback now renames aside instead of deleting:

1. The previous save moves to a `.bak` name
2. The new content moves into place
3. Only then is the renamed-aside copy dropped, and it is restored if step 2 failed

Every step either leaves both files present under their own names, or leaves exactly the swap
`File.Replace` itself would have made. Nothing is deleted before its replacement is confirmed on
disk.

## Quarantine

```csharp
string moved = AS2Store.Quarantine(path);   // null when there was nothing to move
```

For a file that will not parse. It renames the file aside rather than deleting it, so the next
launch starts clean and the player's data is still recoverable by hand.

At most 5 quarantined copies of one file are kept. The oldest is dropped after that.

The timestamp in the quarantined name carries fractional seconds, which is not decoration. The trim
decides what to drop by sorting the names, so the names have to sort into the order they were made.
A whole-second stamp does not: several failures in one second collide, and disambiguating them with
a numeric suffix makes it worse, because `-` sorts before `.` and the un-suffixed name — the oldest
of the group — ends up last. The first version of this did exactly that and trimmed the newest copy
every time.

## Testing

This class touches no game type and no Unity type, so it is covered by the cold checks rather than
by launching the game. See [Deploying and Logs](Deploying-and-Logs).
