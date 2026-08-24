# AS2GameEvents

Twenty-six events bridged off the game's own message bus. What the game is doing, rather than
what the menus are.

There is no Harmony patch behind any of it. The game already broadcasts these, so the framework
only listens.

## Subscribing

```csharp
AS2GameEvents.RideScored += result =>
    Logger.LogInfo(result.Song.Display + " scored " + result.Score);

AS2GameEvents.LuaSkinError += message => Logger.LogWarning("skin error: " + message);
```

Subscribe from `Awake`, on the main thread. The first `+=` is what attaches the framework to the
underlying broadcast — each event wires its own bus listener on first subscription and not before.

## Three things to know first

- **The set is closed.** These 26 are the whole supported surface. There is no API anywhere that
  takes a message name, so adding one is a change to the framework itself. See
  [Adding a Hook](Adding-a-Hook)
- **It is read-only.** A handler is given `SongInfo` and `RideResult`, which are immutable copies
  of what the game holds, never the game's own objects. A score can be read and cannot be set
- **Handlers run on the game thread**, in the middle of the game's own broadcast. Keep them cheap

## Ride

| Event | Signature | Fires when |
| --- | --- | --- |
| `GameplayStarted` | `Action` | A ride began. The highway is built and the player is about to surf |
| `RideEnded` | `Action` | A ride finished by any route — the song ended, or the player chose End Song or Restart |
| `RideScored` | `Action<RideResult>` | A ride was scored |
| `Paused` | `Action` | The pause menu came up |
| `Resumed` | `Action` | The player left the pause menu and the ride continues |

`RideEnded` carries no score on purpose. It maps to the game's `EndCleanup` broadcast, which fires
after the scorecard is finalised but before the score is sent. A mod that wants the number uses
`RideScored` rather than reaching for it here.

`RideScored` is the one moment the whole scorecard is valid, so it is the moment to record a ride.
It does not fire when the player quits a song early.

## Song

| Event | Signature | Fires when |
| --- | --- | --- |
| `SongChanged` | `Action<SongInfo>` | The current song changed. Fires in the menus, well before a ride starts |
| `SongAboutToChange` | `Action<SongInfo>` | The player picked a song and the game is about to load it |
| `SongStarted` | `Action` | The audio began to play |
| `SongEnded` | `Action` | The audio ran out |

Prefer `RideEnded` over `SongEnded` when you want "the ride is over" rather than "the audio ran
out".

## Score and tricks

| Event | Signature | Fires when |
| --- | --- | --- |
| `ScoreUpdated` | `Action<float>` | The running score changed. **This is the one to use** |
| `ScoreChanged` | `Action<float, int>` | One of the inputs to scoring changed |
| `TrickStarted` | `Action<int>` | A trick began. The argument is the game's trick id |
| `TrickDone` | `Action<int, int>` | A trick completed — the trick id, then the points it earned |

`ScoreUpdated` comes from `ScoreManager.AddPoints`, which computes the new total and broadcasts it,
so it matches the number on screen. It fires only while a ride is in progress.

`ScoreChanged` is almost certainly not what you want. The first argument is a change, not a total,
and it is a *partial* feed: Flyups and TrickHUD broadcast it, `ScoreManager` listens to it, and
`ScoreManager` also adds points from `OnTrafficCollected` and `OnAddPoints` without ever passing
through here. Adding these up produces a number well below the real score. It is exposed because it
says something the total does not — that a trick or a floater just scored — and not because it can
be accumulated. The second argument is the player number, 1-based.

## Player

| Event | Signature | Fires when |
| --- | --- | --- |
| `PlayerJumped` | `Action<float>` | The player jumped. The argument is the jump height |
| `PlayerLanded` | `Action` | The player landed cleanly |
| `PlayerCrashLanded` | `Action` | The player landed badly |
| `PlayerLandedWithPoints` | `Action<int, int>` | A jump finished and scored — the points, then the jump number |

## Traffic

| Event | Signature | Fires when |
| --- | --- | --- |
| `TrafficCollected` | `Action<int, int, Vector3>` | A block was collected — its type, its lane, then its world position |
| `TrafficMissed` | `Action<int, int, Vector3>` | A block went by uncollected, same three arguments |

`TrafficCollected` fires once per collected block, which is often. Keep the handler cheap and
allocate nothing in it.

The `Vector3` is the one Unity type in any payload here, and it is present because it is a value
type. A subscriber gets a copy of the position and can write nothing back through it, so it does
not weaken the read-only rule the way a game object would.

## Lua diagnostics

| Event | Signature | Fires when |
| --- | --- | --- |
| `LuaSkinError` | `Action<string>` | A skin script failed |
| `LuaModError` | `Action<string>` | A mode script failed |
| `LuaScriptPrint` | `Action<string>` | A skin or mode script printed text |

The game raises `LuaSkinError` from `LuaController.LateUpdate`, so a skin that throws inside its own
`Update` produces one of these per frame. Collapse repeats rather than recording each one. The same
applies to `LuaModError`.

## Shell

| Event | Signature | Fires when |
| --- | --- | --- |
| `SkinChanged` | `Action` | The game adopted a different skin |
| `ModeChanged` | `Action` | The game adopted a different mode |
| `MusicBrowserOpened` | `Action` | The player went to the browse music screen |
| `GameShuttingDown` | `Action` | The game is closing down gracefully |

`SkinChanged` is not the same as `AS2Events.SelectionChanged`. That one fires as the player moves
the highlight in the selector; this one fires when the game actually adopts a skin, including when
something other than the selector sets it. Neither `SkinChanged` nor `ModeChanged` carries a
payload — read the new value with `AS2Events.CurrentKey`.

`MusicBrowserOpened` fires before the list is built, which makes it the moment to refresh anything
the browse screen reads off disk.

`GameShuttingDown` is a last chance to flush. Do not rely on it alone: `OnApplicationQuit` and
`OnDestroy` are the ones that always run.

## Where these come from

`MessengerBridge` listens on the game's own `Messenger` and re-raises what it hears as the events
above. It is `internal`, so a mod cannot reach it.

Two consequences follow.

The bridge attaches lazily. Each event's `add` accessor calls its own `Ensure...` method, so no bus
listener is registered until a mod subscribes. A game with no mods pays nothing.

The bridge cannot be extended from outside. No public API in the game takes a message name, so a mod
cannot register a new message through the bridge. A mod that needs a message the framework does not
carry can call `Messenger.AddListener` itself — the game's class is public — or add the event here,
which is what [Adding a Hook](Adding-a-Hook) covers.
