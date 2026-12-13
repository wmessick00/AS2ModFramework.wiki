# AS2GameEvents

Twenty-six events for what the game is doing during a ride and in the menus. The game already
broadcasts these on its own message bus, `Messenger`, so the framework listens and passes them on.
There is no Harmony patch behind any of them.

## Subscribing

```csharp
AS2GameEvents.RideScored += result =>
    Logger.LogInfo(result.Song.Display + " scored " + result.Score);

AS2GameEvents.LuaSkinError += message => Logger.LogWarning("skin error: " + message);
```

Subscribe from `Awake`, on the main thread. The first `+=` on an event is what attaches the
framework to that message, so nothing is listening until a mod subscribes.

A few things apply to every event on this page:

- The list is fixed. There is no method that takes a message name. If you need a message that is
  not here, see the end of this page
- Everything is read-only. The payloads are `SongInfo` and `RideResult`, which are copies of what
  the game holds. You can read a score, and you cannot change it
- Handlers run on the game thread, in the middle of the game's own broadcast. Keep them cheap
- A handler that throws is caught, and the other handlers still run. The first exception is logged
  in full and the repeats are counted, the same as on [AS2Events](AS2Events)

## Ride

| Event | Signature | Fires when |
| --- | --- | --- |
| `GameplayStarted` | `Action` | A ride began. The highway is built and the player is about to surf |
| `RideEnded` | `Action` | A ride finished by any route: the song ended, or the player chose End Song or Restart |
| `RideScored` | `Action<RideResult>` | A ride was scored |
| `Paused` | `Action` | The pause menu came up |
| `Resumed` | `Action` | The player left the pause menu and the ride continues |

Use `RideScored` to record a ride. It is the one point where the whole scorecard is valid, and it
does not fire when the player quits a song early. `RideEnded` fires just before it and carries no
score. [RideResult and SongInfo](RideResult-and-SongInfo#when-the-score-exists) has the exact order.

## Song

| Event | Signature | Fires when |
| --- | --- | --- |
| `SongChanged` | `Action<SongInfo>` | The current song changed. Fires in the menus, well before a ride starts |
| `SongAboutToChange` | `Action<SongInfo>` | The player picked a song and the game is about to load it |
| `SongStarted` | `Action` | The audio began to play |
| `SongEnded` | `Action` | The audio ran out |

If you want to know that the ride is over, use `RideEnded`. `SongEnded` only covers the audio
running out.

## Score and tricks

| Event | Signature | Fires when |
| --- | --- | --- |
| `ScoreUpdated` | `Action<float>` | The running score changed. The argument is the new total |
| `ScoreChanged` | `Action<float, int>` | One of the inputs to scoring changed |
| `TrickStarted` | `Action<int>` | A trick began. The argument is the game's trick id |
| `TrickDone` | `Action<int, int>` | A trick completed: the trick id, then the points it earned |

For the score, use `ScoreUpdated`. It comes from `ScoreManager.AddPoints`, so it matches the number
on screen. It only fires while a ride is in progress.

`ScoreChanged` is generally not what you want. The first argument is a change, not a total, and the
game adds points from block pickups without going through it, so adding these up comes out well
below the real score. The second argument is the player number, starting at 1. Use it when you want
to know that a trick or a floater just scored.

## Player

| Event | Signature | Fires when |
| --- | --- | --- |
| `PlayerJumped` | `Action<float>` | The player jumped. The argument is the jump height |
| `PlayerLanded` | `Action` | The player landed cleanly |
| `PlayerCrashLanded` | `Action` | The player landed badly |
| `PlayerLandedWithPoints` | `Action<int, int>` | A jump finished and scored: the points, then the jump number |

## Traffic

| Event | Signature | Fires when |
| --- | --- | --- |
| `TrafficCollected` | `Action<int, int, Vector3>` | A block was collected: its type, its lane, then its world position |
| `TrafficMissed` | `Action<int, int, Vector3>` | A block went by uncollected, with the same three arguments |

These fire once per block, which is a lot. Keep the handler cheap and make sure it does not allocate.

## Lua diagnostics

| Event | Signature | Fires when |
| --- | --- | --- |
| `LuaSkinError` | `Action<string>` | A skin script failed |
| `LuaModError` | `Action<string>` | A mode script failed |
| `LuaScriptPrint` | `Action<string>` | A skin or mode script printed text |

The game raises `LuaSkinError` from `LuaController.LateUpdate`, so a skin that throws in its own
`Update` gives you one error every frame. Collapse the repeats instead of recording each one. The
same goes for `LuaModError`.

## Menus

| Event | Signature | Fires when |
| --- | --- | --- |
| `SkinChanged` | `Action` | The game switched to a different skin |
| `ModeChanged` | `Action` | The game switched to a different mode |
| `MusicBrowserOpened` | `Action` | The player went to the browse music screen |
| `GameShuttingDown` | `Action` | The game is closing normally |

`SkinChanged` fires when the game actually switches skins, including from outside the selector.
`AS2Events.SelectionChanged` fires every time the player moves the highlight in the selector.
Neither `SkinChanged` nor `ModeChanged` carries the new value, so read it with
`AS2Events.CurrentKey`.

`MusicBrowserOpened` fires before the list is built, so you can refresh anything the browse screen
reads from disk.

`GameShuttingDown` is a good place to save, but do not rely on it alone. `OnApplicationQuit` and
`OnDestroy` are the ones that always run.

## When you need a message that is not here

The bridge behind these events is internal, so you cannot add a message to it from your mod. You
have two options:

- Call `Messenger.AddListener` yourself. The game's class is public
- Open an issue or a pull request on the [GitHub repository][repo] to add it to the framework. See
  [Adding a Hook](Adding-a-Hook)

Unsubscribing does not detach the framework from the game's message. That is expected. With no
subscribers left, the framework hears the message and passes it to nobody.

[repo]: https://github.com/wmessick00/AS2ModFramework
