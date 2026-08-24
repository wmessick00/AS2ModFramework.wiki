# Mod Menu

A shared hub inside the game's settings dialog. Every mod registers one entry, and the player opens
them all from one place.

The settings dialog has room for exactly one extra button. If every mod added its own, the row would
overflow after the second, and the ordering would follow plugin load order. So the framework owns
the button and mods register an entry against it.

Entries are listed alphabetically, so the menu does not reshuffle when load order changes.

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

Registering the same title twice replaces the first, so a plugin that reloads does not end up listed
twice.

The `open` callback runs when the player clicks the row. The hub closes itself first, then calls it.
A callback that throws is logged and does not take the hub down with it.

## Removing a row

```csharp
AS2ModMenu.Unregister("Skin and Mode Settings");
```

By title, matching what was registered.

## Threading

`Register` and `Unregister` are safe from any thread. A plugin may call them from the callback of a
web request or a file read, and that is an ordinary thing to do.

**`Open` and `Close` belong on the main thread.** `Open` takes the game's input lock, and the
drawing state it sets is read by `OnGUI`.

That distinction is real, and it is not a general claim about the class. The reason `Register` is
safe is specific: it changes the list while holding a lock and then publishes an immutable array,
and the drawing code reads that array without taking a lock at all.

Before that, `OnGUI` walked a `List` that another thread could add to mid-draw, which threw
`InvalidOperationException: Collection was modified`. `ModApiPlugin.OnGUI` catches that and closes
the menu — so one mod's registration timing shut the shared hub on every other mod for that frame.

## Drawing your own panel

The hub is the framework's own panel, and it is the working example a mod is entitled to copy. Every
rect in it comes from [AS2Ui Controls](AS2Ui-Controls) rather than from numbers of its own. Anything
it had to measure for itself would be a number the next mod has to measure again, which is the whole
reason those helpers exist.

If you add drawing code that reads the entry list, read the snapshot **once** at the top. IMGUI
replays one structure for the input and Repaint events of the same frame, so a header count from one
snapshot and rows from another produces `GUILayout: Mismatched LayoutGroup` — the same bug wearing a
different hat.
