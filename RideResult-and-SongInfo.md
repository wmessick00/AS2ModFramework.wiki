# RideResult and SongInfo

The two payload structs carried by [AS2GameEvents](AS2GameEvents), plus the `SelectorKind` enum
that [AS2Events](AS2Events) uses.

Both are structs with get-only properties rather than classes. There is no null to check and no
setter to write, and an absent value is a default whose `Key` is null.

## Why they are copies

They keep the game events read-only in fact rather than by convention. The game's own song type is
a reference type whose every member is a public mutable field, so handing one to a subscriber would
hand it a writeable view of the game's state. A copy cannot be written back through.

They also keep a community patch update from breaking the event. The framework resolves game
members by name and tolerates one going missing. A game type in a public signature would instead
cost a compile break in every downstream mod.

## RideResult

Carried by `AS2GameEvents.RideScored`.

| Property | Type | Meaning |
| --- | --- | --- |
| `Song` | `SongInfo` | The song that was played |
| `Score` | `int` | Final score |
| `GreysHit` | `int` | Grey blocks hit |
| `ColorsHit` | `int` | Coloured blocks hit |
| `NumJumps` | `int` | Jumps taken |
| `TotalTrickPoints` | `int` | Points from tricks |
| `SongSeconds` | `float` | Song length in seconds |
| `ScoredByMode` | `bool` | True when a mode script finalised the score itself |

`ScoredByMode` matters when you compare rides. Custom modes scoring themselves is a designed game
feature — the game gives Lua `SetLocalScore` and `SetGlobalScore` and keeps a
`ScoreManager.modInChargeOfScoring` flag. A mod that compares scores across rides should not compare
one of these against a normally scored ride.

## SongInfo

Carried by `AS2GameEvents.SongChanged` and `SongAboutToChange`, and held by `RideResult.Song`.

| Property | Type | Meaning |
| --- | --- | --- |
| `Title` | `string` | Song title |
| `Artist` | `string` | Artist |
| `Path` | `string` | File path, or a `youtube:<id>` pseudo-path for a stream. May be null |
| `Identifier` | `string` | The game's own stable song id, or null |
| `DurationSeconds` | `float` | Length in seconds, or 0 when the game has not worked it out yet |
| `IsYouTube` | `bool` | True for a YouTube stream rather than a local file |
| `Key` | `string` | `Identifier`, else `Path`, else null |
| `Display` | `string` | `"Artist - Title"`, or whichever half exists, or the path |

`Identifier` is derived by the game from the audio file's content — an MD5 of the bytes — so it
survives a rename or a move, and two copies of one file share it. It is null when the path is
neither a YouTube pseudo-path nor a file that still exists.

`Key` is what to store a per-song record against. It falls back to `Path` so a song whose file has
gone missing still groups with itself. It is null only when the framework knows nothing about the
song at all, which a caller should treat as "do not record this ride".

```csharp
AS2GameEvents.RideScored += result =>
{
    if (result.Song.Key == null) return;          // nothing to key the record on
    if (result.ScoredByMode)     return;          // not comparable with a normal ride
    Record(result.Song.Key, result.Score);
};
```

## SelectorKind

A public enum with two members, used by three events on [AS2Events](AS2Events).

```csharp
public enum SelectorKind
{
    Skin,
    Mode
}
```
