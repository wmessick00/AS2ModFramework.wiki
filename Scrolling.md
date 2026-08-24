# Scrolling

A scroll view that several mods can use without breaking each other.

| Method | Signature |
| --- | --- |
| `BeginScroll` | `static Rect BeginScroll(Rect body, ref Vector2 scroll, float contentHeight)` |
| `EndScroll` | `static void EndScroll(ref Vector2 scroll)` |
| `Scrollbar` | `static float Scrollbar(Rect track, float scrollY, float contentHeight)` |

## The pair

`BeginScroll` returns the content rect. Draw inside it with y running from 0, then close with
`EndScroll`.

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

`Scrollbar` draws the game's own scrollbar on a track you supply, for when you are not using
`BeginScroll` and want the same look.

## Every path out needs the EndScroll

IMGUI keeps one clip stack for the whole process, so `AS2Ui` can hold only one scroll view open
however many mods draw. Each mod draws from its own `OnGUI`, and Unity calls those in a fixed order
inside one frame.

A mod whose `OnGUI` returns between `BeginScroll` and `EndScroll` leaves a view open that nothing
closes. It needs no exception to do it — an early `return` on some branch is enough.

```csharp
Rect content = AS2Ui.BeginScroll(body, ref _scroll, height);

if (_items.Length == 0)
{
    AS2Ui.EndScroll(ref _scroll);   // this one is easy to forget
    return;
}
```

## The view has one owner

That used to cost every other mod its scrolling. The bookkeeping was one global depth counter, and a
`BeginScroll` arriving while the counter stood was read as nesting and refused a scroll view of its
own. The self-heal only ran when the frame number moved on, so a mod that leaked at the top of every
frame re-leaked before anybody else could heal it.

The view now has an owner: the calling assembly, which `BeginScroll` reads with
`Assembly.GetCallingAssembly()`.

- A `BeginScroll` from a different assembly can only mean the owner never closed its view. The
  owner's turn is dropped, a warning names the owner, and the new caller gets a real scroll view
- An `EndScroll` from a mod that does not hold the view is ignored

A mod can now break only its own scrolling. The warning naming the owner is how you find out which
mod is leaking, including when it is not yours.
