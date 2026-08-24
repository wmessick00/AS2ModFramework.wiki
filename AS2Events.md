# AS2Events

Five events raised straight from a Harmony patch on the game's own methods, so they fire exactly
when the thing happens and cost nothing when it does not.

The game broadcasts almost nothing about its own state. Before this existed every mod polled
`FindObjectOfType` every few frames and reached into private fields by reflection to find out what
the player had selected.

## Subscribing

```csharp
AS2Events.SelectorOpened   += kind => Logger.LogInfo(kind + " selector opened");
AS2Events.SelectionChanged += (kind, key) => Logger.LogInfo("now on " + key);
```

Subscribe and unsubscribe from any thread. Handlers run on the thread that raised the event, which
is the game thread for all five.

An exception thrown by one handler is logged and swallowed, so a mod that throws breaks only
itself.

## The events

| Event | Signature |
| --- | --- |
| `SelectorOpened` | `Action<SelectorKind>` |
| `SelectorClosed` | `Action<SelectorKind>` |
| `SelectionChanged` | `Action<SelectorKind, string>` |
| `LuaStateCreated` | `Action<Lua, string>` |
| `SettingsDialogToggled` | `Action<bool>` |

### SelectorOpened, SelectorClosed

A skin or mode selector screen appeared or went away. `SelectorKind` is `Skin` or `Mode`.

### SelectionChanged

The player highlighted a different entry. The string is the storage key, already normalised by
`TargetResolver` — for example `skins/Rainbowdrive`. See [Targets and Keys](Targets-and-Keys).

### LuaStateCreated

A Lua state was created, before the game registered its own API into it and before the skin or
mode script ran. This is the moment to add globals of your own.

`kind` is the game's own label, verified at runtime to be `"Skin"` or `"Mod"`.

Every Lua state in the game comes through here. That is why this one event replaces both of the
game's `LuaSkinFunctionsRegistered` and `LuaModFunctionsRegistered` messages, and the reflection
into the private `LuaMods.lua` field that reading the mode state used to need.

```csharp
AS2Events.LuaStateCreated += (lua, kind) =>
    lua.RegisterFunction("MyGlobal", this, GetType().GetMethod("MyGlobal"));
```

**The code that will run in this state is not yours and is not trusted.** Skins and modes are
Steam Workshop downloads — a player subscribes, and someone else's Lua runs.

The game knows this. The state handed to you has already been sandboxed: `LuaSandbox.NewLua` calls
`SecureLuaFunctions`, `Sandboxify` and `LoadSafeTypes` before returning. Between them those nil out
`package`, `io`, `require`, `module`, `os.execute`, `os.exit`, `os.getenv`, `os.remove`,
`os.rename`, and the two that matter most, `luanet` and `load_assembly`, which are LuaInterface's
bridge to the CLR. Reachable types are then narrowed to a whitelist of about forty.

`RegisterFunction` does not consult that whitelist. Anything you register lands on the far side of
it, callable by every Workshop skin the player has ever subscribed to. So:

- Register nothing with file, network, process or reflection reach. A convenience wrapper over
  `File.ReadAllText` hands arbitrary file reads to untrusted content
- Treat every argument as hostile — wrong type, null, absurd length, a path that climbs. It is Lua,
  and the signature guarantees you nothing
- Keep what you expose to data your own mod owns, and keep it read-mostly

The `Lua` handed to you belongs to the game and is disposed on `LuaController.OnDisable`. Expect
several states per song, and make injection idempotent and cheap. Retaining the reference past the
event means holding a live interpreter, including — on a `"Mod"` state — the scoring functions the
game registers into it moments later.

### SettingsDialogToggled

The game's own settings dialog opened or closed. Use it to put a mod's entry point inside the
settings menu rather than floating it over the game. `AS2Ui.EntryButtonRect` is the spot the dialog
leaves free for one. See [The Settings Dialog](The-Settings-Dialog).

## Current state

Two properties, so a mod does not have to track selection itself.

```csharp
public static SelectorKind? ActiveSelector { get; }   // null if neither selector is on screen
public static string ActiveKey { get; }               // storage key of the current selection, or null
```

`CurrentKey(SelectorKind kind)` reads the game's own static selection state for one selector
directly. `AS2GameEvents.SkinChanged` and `ModeChanged` carry no payload, so this is how you read
the new value after one of those fires.

## Unsubscribing

Each event takes its handler list at the moment it starts raising. A `-=` that lands during a raise
can still see one more call.

Make a handler that unsubscribes itself tolerate that extra call rather than assume it cannot
happen.
