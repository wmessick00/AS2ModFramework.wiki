# Scrolling

A scroll view in the game's style that several mods can use without breaking each other.

| Method | Signature |
| --- | --- |
| `BeginScroll` | `static Rect BeginScroll(Rect body, ref Vector2 scroll, float contentHeight)` |
| `EndScroll` | `static void EndScroll(ref Vector2 scroll)` |
| `Scrollbar` | `static float Scrollbar(Rect track, float scrollY, float contentHeight)` |

## BeginScroll and EndScroll

`BeginScroll` returns the content rect. Draw inside it with y starting at 0, then close it with
`EndScroll`, which also draws the scrollbar.

```csharp
private Vector2 _scroll;

private void DrawPanel(Rect body)
{
    float rowH = AS2Ui.RowsHeight(1);
    Rect content = AS2Ui.BeginScroll(body, ref _scroll, _items.Length * rowH);

    for (int i = 0; i < _items.Length; i++)
    {
        Rect row = new Rect(0f, i * rowH, content.width, rowH);
        _items[i].On = AS2Ui.ToggleRow(row, _items[i].Name, _items[i].On);
    }

    AS2Ui.EndScroll(ref _scroll);
}
```

- The mouse wheel works anywhere over the list, and the distance scales with the panel
- The thumb size shows how much of the list is visible
- Dragging the thumb keeps it where you grabbed it, and clicking the track jumps to that point

Use `Scrollbar` when you want a standalone track. It also takes wheel input, but only over the
track itself.

Hold `AS2Input.Lock()` while your panel is open, see [Input Lock](Input-Lock). Even with the lock,
some of the game's lists read the mouse wheel directly in Unity's update loop, so they can still
scroll behind your panel when the player scrolls yours.

## Call EndScroll on every path out

There is one scroll view for every mod, because IMGUI keeps one clip stack for the whole game. If
your `OnGUI` returns between `BeginScroll` and `EndScroll`, the view stays open. You do not need an
exception for that to happen, an early `return` on one branch is enough.

```csharp
Rect content = AS2Ui.BeginScroll(body, ref _scroll, height);

if (_items.Length == 0)
{
    AS2Ui.EndScroll(ref _scroll);   // easy to forget on an early return
    return;
}
```

If you leave a view open, the next `BeginScroll` drops it and opens a new view, whether that call
comes from your mod or another one. So other mods still scroll. The log gets a warning that names
your assembly, which is generally how you find out.

## Rules for one view at a time

- A scroll turn lasts one `OnGUI` call. A later `OnGUI` call can open its own view, even from the
  same mod and inside the same Unity event
- Inside one `OnGUI` call, the views do not nest. A second `BeginScroll` from your mod is refused
  with a warning, and its `EndScroll` leaves your outer view open
- An `EndScroll` from another mod, or from a later `OnGUI` call, cannot close your view
