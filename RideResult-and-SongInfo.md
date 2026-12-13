# RideResult and SongInfo

The two payload structs carried by [AS2GameEvents](AS2GameEvents), plus the `SelectorKind` enum
that [AS2Events](AS2Events) uses.

Both are structs with get-only properties, so the payload itself is never null and there is nothing
to set. Some of the string properties can be null, as the tables say. They are
copies of what the game holds, so nothing you do with them changes the game, and a patch update that
renames a game field does not break your mod at compile time.

## RideResult

Carried by `AS2GameEvents.RideScored`.

| Property | Type | Meaning |
| --- | --- | --- |
| `Song` | `SongInfo` | The song that was played |
| `Score` | `int` | Final score, as the game sent it to the leaderboard |
| `GreysHit` | `int` | Grey blocks hit, or -1 when the game did not report it |
| `ColorsHit` | `int` | Colored blocks collected, or -1 when the game did not report it |
| `NumJumps` | `int` | Jumps taken, or -1 when the game did not report it |
| `TotalTrickPoints` | `int` | Points from tricks, or -1 when the game did not report it |
| `SongSeconds` | `float` | Ride length in seconds, or 0 when the game did not report it |
| `ScoredByMode` | `bool` | True when a mode script set the final score itself |

0 is a real value for the four `int` counts, which is why a missing one is -1. Make sure you check
for -1 before you record or average them.

`ScoredByMode` matters when you compare rides. Custom modes can score themselves through Lua's
`SetLocalScore` and `SetGlobalScore`, so a ride on one of those modes should not be compared against
a normally scored ride.

## When the score exists

`Game.OnSongEnded` does four things, in this order:

| Step | What happens | Score exists? |
| --- | --- | --- |
| 1 | broadcast `RequestFinalScoring` | No |
| 2 | `ScorecardFinal.FinalizeScore` | From here on |
| 3 | broadcast `EndCleanup` | Yes. This is `RideEnded`, and it carries no result |
| 4 | broadcast `SendingRideScore` | Yes. This is `RideScored`, and it carries the score |

If you read the scorecard yourself at step 1, the numbers are not final yet. Use `RideScored`.

## SongInfo

Carried by `AS2GameEvents.SongChanged` and `SongAboutToChange`, and held by `RideResult.Song`.

| Property | Type | Meaning |
| --- | --- | --- |
| `Title` | `string` | Song title |
| `Artist` | `string` | Artist |
| `Path` | `string` | File path, or a `youtube:<id>` pseudo-path for a stream. May be null |
| `Identifier` | `string` | The game's own song id, or null |
| `DurationSeconds` | `float` | Length in seconds, or 0 when the game has not worked it out yet |
| `IsYouTube` | `bool` | True for a YouTube stream, false for a local file |
| `Key` | `string` | What to store per-song records against. See below |
| `Display` | `string` | `"Artist - Title"`, or whichever half exists, or the path |

The game works `Identifier` out from the audio file's content, an MD5 of the bytes. It stays the
same when the file is renamed or moved, and two copies of one file share it. It is null when the
path is neither a YouTube pseudo-path nor a file that still exists.

### Key

Use `Key` for per-song records. It is the first one of these that exists:

1. `Identifier`
2. The last identifier the game reported for this local path
3. `Path`

The framework remembers the last identifier for each local path in
`BepInEx\data\as2-song-identifiers.tsv`. So if a known song's file goes missing, its key still
matches the records you wrote under its identifier. If different audio replaces the file at the same
path, the new identifier wins.

A local song the framework has never seen with an identifier uses its path until the game reports
one. If you need to join those early records to the later ones, store the path next to the key.
YouTube streams use their identifier, or their pseudo-path.

When `Key` is null, do not record the ride.

```csharp
AS2GameEvents.RideScored += result =>
{
    if (result.Song.Key == null) return;          // nothing to key the record on
    if (result.ScoredByMode)     return;          // not comparable with a normal ride
    Record(result.Song.Key, result.Score);
};
```

## SelectorKind

A public enum with two members, used by three events on [AS2Events](AS2Events) and by
`Target.Kind` on [Targets and Keys](Targets-and-Keys).

```csharp
public enum SelectorKind
{
    Skin,
    Mode
}
```
