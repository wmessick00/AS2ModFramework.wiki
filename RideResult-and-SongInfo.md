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
| `Score` | `int` | Final score, as the game sent it to the leaderboard |
| `GreysHit` | `int` | Grey blocks hit, or **-1** when the game did not report it |
| `ColorsHit` | `int` | Coloured blocks collected, or **-1** when the game did not report it |
| `NumJumps` | `int` | Jumps taken, or **-1** when the game did not report it |
| `TotalTrickPoints` | `int` | Points from tricks, or **-1** when the game did not report it |
| `SongSeconds` | `float` | Ride length in seconds, or **0** when the game did not report it |
| `ScoredByMode` | `bool` | True when a mode script finalised the score itself |

Five of those carry a sentinel rather than a zero, because 0 is a legitimate value for every one of
them. Check for `-1` before you record or average them.

## When the score exists

`Game.OnSongEnded` does four things, in this order:

| Step | What | Score exists? |
| --- | --- | --- |
| 1 | broadcast `RequestFinalScoring` | No |
| 2 | `ScorecardFinal.FinalizeScore` | From here |
| 3 | broadcast `EndCleanup` | Yes — this is `RideEnded`, and it carries no result |
| 4 | broadcast `SendingRideScore` | Yes — this is `RideScored`, and it carries the score |

That is why `RideScored` is the only event with a `RideResult` on it. A mod that reads a scorecard at
step 1 reads a stale one.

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
