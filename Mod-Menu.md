# Mod Menu

A shared hub inside the game's settings dialog. Every mod registers one entry, and the player opens
them all from one place.

The settings dialog has room for exactly one extra button.

- Every mod adding its own overflows the row after the second
- Ordering would then follow plugin load order

So the framework owns the button and mods register an entry against it. Entries are listed
alphabetically, so the menu does not reshuffle when load order changes.

## Register a row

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

- Registering the same title twice replaces the first, so a plugin that reloads is not listed twice
- The `open` callback runs when the player clicks the row. The hub closes itself first, then calls it
- A callback that throws is logged and does not take the hub down with it

## Removing a row

```csharp
AS2ModMenu.Unregister("Skin and Mode Settings");
```

By title, matching what was registered.

## Threading

- `Register`, `Unregister` — safe from any thread. A plugin calling them from the callback of a web
  request or a file read is doing something ordinary
- `Open`, `Close` — main thread only. `Open` takes the game's input lock, and the drawing state it
  sets is read by `OnGUI`

The distinction is real, and it is not a general claim about the class. `Register` is safe for a
specific reason: it changes the list holding a lock, then publishes an immutable array, and the
drawing code reads that array without taking a lock at all.

Before that:

- `OnGUI` walked a `List` another thread could add to mid-draw
- That threw `InvalidOperationException: Collection was modified`
- `ModApiPlugin.OnGUI` catches it and closes the menu
- One mod's registration timing shut the shared hub on every other mod for that frame

## Drawing your own panel

The hub is the framework's own panel, and the working example a mod is entitled to copy. Every rect
in it comes from [AS2Ui Controls](AS2Ui-Controls), not from numbers of its own. Anything it measured
for itself is a number the next mod has to measure again.

Adding drawing code that reads the entry list? Read the snapshot once, at the top. IMGUI replays one
structure for the input and Repaint events of the same frame, so a header count from one snapshot
and rows from another gives `GUILayout: Mismatched LayoutGroup` — the same bug wearing a different
hat.
