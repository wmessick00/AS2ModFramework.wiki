# AS2Events

Five events raised from Harmony postfixes on the game's own methods, for the selector screens, Lua
states and the settings dialog. They fire when the thing happens, so you do not have to poll
`FindObjectOfType` or read private fields to find out what the player has selected.

## Subscribing

```csharp
AS2Events.SelectorOpened   += kind => Logger.LogInfo(kind + " selector opened");
AS2Events.SelectionChanged += (kind, key) => Logger.LogInfo("now on " + key);
```

- You can subscribe and unsubscribe from any thread
- Handlers run on the thread that raised the event, which is the game thread for all five
- A handler that throws is caught, and the other handlers still run. The first exception from your
  handler is logged in full. After that the log only gives a count, at 10, 100, 1000 and so on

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

The player highlighted a different entry in the selector. The string is the storage key, already
normalized by `TargetResolver`, for example `skins/Rainbowdrive`. See
[Targets and Keys](Targets-and-Keys).

### LuaStateCreated

A Lua state was created. It fires before the game registers its own API into the state and before
the script runs, so it is the place to add globals of your own.

`kind` is the game's own label, `"Skin"` or `"Mod"`.

```csharp
AS2Events.LuaStateCreated += (lua, kind) =>
    lua.RegisterFunction("MyGlobal", this, GetType().GetMethod("MyGlobal"));
```

The script that runs in this state is generally someone else's. Skins and modes come from the Steam
Workshop, and the game sandboxes the state for that reason. Anything you register skips that
sandbox, so:

- Do not register anything that can reach files, the network, processes or reflection
- Treat every argument as hostile. It comes from Lua, and the C# signature does not guarantee its
  type, its length or that it is not null
- Keep what you expose to your own mod's data, and keep it read-only where you can

The game disposes the `Lua` in `LuaController.OnDisable`, and you can expect several states for one
song. Make your registration cheap and safe to run more than once, and do not keep the reference
after the handler returns. [Lua States](Lua-States) has the details.

### SettingsDialogToggled

The game's own settings dialog opened (`true`) or closed (`false`). Generally you do not need this
for a settings panel, since the [Mod Menu](Mod-Menu) already puts a button in the dialog for you.

## Current state

```csharp
public static SelectorKind? ActiveSelector { get; }   // null if neither selector is on screen
public static string ActiveKey { get; }               // storage key of the current selection, or null
public static string CurrentKey(SelectorKind kind)    // the game's current skin or mode, as a key
```

`ActiveSelector` and `ActiveKey` follow the selector screens. `CurrentKey` reads the game's own
selection for one kind, whether a selector is open or not. Use it after
`AS2GameEvents.SkinChanged` or `ModeChanged`, which do not carry the new value.

## Unsubscribing

Each event takes its list of handlers when it starts raising. If you `-=` while a raise is already
running, your handler can still get one more call. If your handler unsubscribes itself, make sure an
extra call does no harm.
