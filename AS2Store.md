# AS2Store

Reading and writing your mod's data file without losing the player's data.

[AS2Paths](AS2Paths) tells you where a file goes. This class puts it there.

| Member | Signature |
| --- | --- |
| `TryRead` | `static bool TryRead(string path, out string contents)` |
| `Read` | `static string Read(string path)` |
| `WriteAtomic` | `static bool WriteAtomic(string path, string contents)` |
| `Quarantine` | `static string Quarantine(string path)` |

It reads and writes text. The game ships Newtonsoft.Json and you are welcome to use it to turn that
text into objects. The framework does not pick a serializer for you, so you are not tied to its
version.

## Reading

Use `TryRead` for anything you will save back:

```csharp
string json;
if (!AS2Store.TryRead(path, out json))
{
    // The file is there but could not be read: a sharing violation, a permissions problem, an
    // antivirus scanner. Do NOT save over it this session.
    _readOnly = true;
    json = null;
}

if (json == null) json = "{}";   // no file yet, first run
```

| Result | Meaning |
| --- | --- |
| `true`, contents | The file was read |
| `true`, null | There is no file. Start empty |
| `false`, null | There is a file and it could not be read |

If you get `false`, the player's data is still on disk, so leave it alone. If you start empty and
then save, you overwrite it.

`Read` returns the contents, or null for both "no file" and "could not read". It is still there for
mods built against older versions. Generally only use it when you only display what you read and
never save it back.

Both methods also recover a save that was cut off partway, see below.

## Writing

```csharp
if (!AS2Store.WriteAtomic(path, json))
    Logger.LogWarning("Could not save settings");
```

It returns false instead of throwing, and the reason is in the log.

`WriteAtomic` writes to `<name>.tmp`, then swaps that into place. A crash, a power cut or an Alt-F4
at any point leaves either the old file or the new one, never a half-written file. The folder is
created if it does not exist.

After a save you will see `<name>.prev` next to your file. That is the previous version, kept by the
swap. It is replaced on every save.

If the game is killed in the middle of a swap, the old data can be left as `<name>.bak` with a
`<name>.tmp` beside it and no `<name>` at all. The next read or write puts the `.bak` back and logs a
warning. A `.bak` with no `.tmp` next to it is an old copy, and it is not restored. If a leftover
`.bak` is in the way of a save, it is moved aside as a `.bad` file instead of being deleted.

Two threads in the same game writing the same file take turns. Two copies of the game running from
the same folder are not protected against each other.

## Quarantine

```csharp
string moved = AS2Store.Quarantine(path);   // null when there was nothing to move
```

Use this when a file will not parse. It renames the file to `<name>.<timestamp>.bad`, so your mod can
start fresh and the player can still get their data back by hand. Do not delete a file just because
it will not parse, since one bad character often means the rest of it is fine.

It keeps the 5 newest `.bad` copies of each file and drops the older ones.

## Threading

Every method is safe to call from any thread. A method on one file waits for any other method on
that same file to finish.
