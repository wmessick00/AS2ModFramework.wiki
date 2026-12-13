# Mod Menu

One shared "Mod Menu" button inside the game's settings dialog. Each mod registers a row, and the
player opens every mod's settings from the same place.

The settings dialog only has room for one extra button. If every mod drew its own, the second one
would already run off the row, and their order would change with plugin load order. So the
framework owns the button, and the rows are listed alphabetically by title.

The button only shows up once at least one mod has registered a row.

## Registering a row

```csharp
private void Awake()
{
    AS2ModMenu.Register("Skin and Mode Settings", "Configure skins and modes.", OpenMyPanel);
}
```

| Member | Signature |
| --- | --- |
| `Register` | `static void Register(string title, string description, Action open)` |
| `Unregister` | `static void Unregister(string title)` |
| `Open` | `static void Open()` |
| `Close` | `static void Close()` |
| `IsOpen` | `static bool IsOpen { get; }` |

- When the player clicks your row, the hub closes itself first, then calls your `open` callback
- If your callback throws, the error is logged and the hub is not affected
- A blank title or a null callback is ignored, with a warning in the log

## Two mods with the same title

The framework tells mods apart by the assembly that called `Register`.

- If your mod registers the same title twice, the second call replaces the first. A plugin that
  reloads is not listed twice
- If a different mod already has that title, yours is listed as `Title (YourAssembly)`, and the log
  says so. Neither mod loses its row
- If that name is also taken, your row is not added, and the log says why

Generally you should pick a title that names your mod, so this never comes up.

## Removing a row

```csharp
AS2ModMenu.Unregister("Skin and Mode Settings");
```

Pass the title you registered with, even if the menu shows it as `Title (YourAssembly)`. It only
removes your own mod's row, never another mod's row with the same title.

## Threading

- `Register` and `Unregister` are safe to call from any thread, for example from the callback of a
  file read or a web request
- `Open` and `Close` are main thread only. `Open` takes the game's input lock, and the state it sets
  is read from `OnGUI`

## Drawing your own panel

Your `open` callback generally shows your own panel. Draw it with [AS2Ui Controls](AS2Ui-Controls)
so it lines up with the game's settings dialog, and take an [input lock](Input-Lock) while it is on
screen. The hub releases its own lock when it closes, before it calls your callback.

The hub closes itself if the settings dialog closes. If your panel should do the same, check
`AS2Ui.SettingsDialogOpen` at the top of your `OnGUI`.
