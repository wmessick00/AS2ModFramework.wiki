# AS2Ui Controls

IMGUI drawing helpers that match the game's own settings dialog, so a mod panel looks like part of
the game.

Every method here draws into a `Rect` you pass in. None of it uses `GUILayout`, see the last section
for why that matters.

You need `UnityEngine.IMGUIModule` and `UnityEngine.TextRenderingModule` referenced, see
[Your First Plugin](Your-First-Plugin#other-references).

## Scale and frame

Everything scales off one unit, so a panel matches the game at any resolution.

| Member | Type | What it is |
| --- | --- | --- |
| `Unit` | `float` | The scale factor. Multiply every fixed size by it |
| `DialogRect` | `Rect` | Where the game's settings dialog sits |
| `EntryButtonRect` | `Rect` | The one free spot in the settings dialog. The [Mod Menu](Mod-Menu) button uses it |
| `FullScreen` | `Rect` | The whole screen, for a backdrop |
| `FooterHeight` | `float` | Height the footer row needs |
| `SettingsDialogOpen` | `bool` | Whether the game's own settings dialog is on screen |

## Layout

| Method | Signature |
| --- | --- |
| `ContentRect` | `static Rect ContentRect(Rect dialog, float y, float height)` |
| `HeaderHeight` | `static float HeaderHeight(bool subtitled)` |
| `Header` | `static float Header(Rect dialog, string title, string subtitle)` |
| `BodyRect` | `static Rect BodyRect(Rect dialog, float headerHeight, float footerHeight)` |
| `FooterButtonRect` | `static Rect FooterButtonRect(Rect dialog, float widthUnits, bool fromRight)` |
| `Row` | `static Rect Row(Rect area, int index)` |
| `RowRects` | `static void RowRects(Rect row, out Rect label, out Rect control, out Rect value)` |
| `RowsHeight` | `static float RowsHeight(int rows)` |

`Header` draws the title and returns the height it used, which is what `BodyRect` takes next.

```csharp
AS2Ui.EnsureStyles();

Rect dialog = AS2Ui.DialogRect;
AS2Ui.Fill(AS2Ui.FullScreen, AS2Ui.Backdrop);
AS2Ui.Panel(dialog);

float headerH = AS2Ui.Header(dialog, "My Mod", "3 settings");
Rect body = AS2Ui.BodyRect(dialog, headerH, AS2Ui.FooterHeight);

if (AS2Ui.Button(AS2Ui.FooterButtonRect(dialog, 200f, true), "Close"))
    Close();
```

## Controls

| Method | Signature | Returns |
| --- | --- | --- |
| `ToggleRow` | `static bool ToggleRow(Rect row, string label, bool value)` | The new value |
| `SliderRow` | `static float SliderRow(Rect row, string label, float value, float min, float max, string valueText)` | The new value |
| `ChoiceRow` | `static int ChoiceRow(Rect row, string label, int index, string[] options)` | The new index |
| `Button` | `static bool Button(Rect r, string label, bool enabled = true)` | True on click |
| `Toggle` | `static bool Toggle(Rect r, bool value)` | The new value |
| `Slider` | `static float Slider(Rect r, float value, float min, float max)` | The new value |

Generally you want the three `*Row` methods. Each one draws a full settings row the way the game
lays its own out: label on the left, control in the middle, value on the right.

`Toggle` and `Slider` are the bare controls, for when you place them yourself.

```csharp
for (int i = 0; i < settings.Length; i++)
{
    Rect row = AS2Ui.Row(body, i);
    settings[i].Enabled = AS2Ui.ToggleRow(row, settings[i].Name, settings[i].Enabled);
}
```

For a list longer than the panel, put the rows inside a scroll view, see [Scrolling](Scrolling).

### Picking the right control

Match what the game does in its own settings dialog, so your panel reads the same way:

- An on/off setting is a checkbox. Use `ToggleRow`, the same as the game's Autofind Music and Vsync
  rows. A slider that only has two positions reads as broken
- A number is a slider with the value as text on the right. Use `SliderRow`
- A setting with a fixed list of options, like the game's Graphics Level or Resolution, is also a
  slider with the option name as text. Use `ChoiceRow`. A row of buttons, one per option, makes a
  panel a lot taller than it needs to be, and every setting stays one row tall this way

The slider is white up to the handle and blue past it, the same as the game's, so a slider at its
maximum shows no blue.

## Drawing and text

| Method | Signature |
| --- | --- |
| `Fill` | `static void Fill(Rect r, Color c)` |
| `Panel` | `static void Panel(Rect r)` |
| `EnsureStyles` | `static void EnsureStyles()` |
| `LineHeight` | `static float LineHeight(GUIStyle style, float width)` |
| `TextHeight` | `static float TextHeight(GUIStyle style, string text, float width)` |
| `LineHeightOf` | `static float LineHeightOf(GUIStyle style, float fallback)` |

Call `EnsureStyles` at the top of every `OnGUI`, before you use a style. Unity only lets you build a
`GUIStyle` inside `OnGUI`, and the styles are rebuilt when the player changes resolution, so the
font size stays in step with everything else.

Size a block of text with `LineHeight` or `TextHeight` instead of a fixed number. A font size rounds
to whole pixels, so at some resolutions a fixed offset puts the description on top of the title.

`LineHeightOf` gives you a style's line height, or `fallback` when that style has not been built
yet. Use it when you measure a style outside of drawing with it.

## Styles

`Label`, `LabelRight`, `LabelCentre`, `Value`, `Title`, `Dim`, `DimWrap`. All of them are
`GUIStyle`, all read-only, and all valid after `EnsureStyles`.

## Colors

| Constant | Value |
| --- | --- |
| `Backdrop` | `0, 0, 0, 0.60` |
| `PanelBg` | `0.043, 0.043, 0.043, 1` |
| `PanelBorder` | `0.17, 0.17, 0.17, 1` |
| `TextColor` | white |
| `DimText` | `0.62, 0.62, 0.62, 1` |
| `SliderFilled` | white |
| `SliderRemainder` | `0.11, 0.44, 0.89, 1` |
| `ButtonBg` | `0.34, 0.34, 0.34, 1` |
| `ButtonBgHover` | `0.45, 0.45, 0.45, 1` |
| `ButtonBgDisabled` | `0.20, 0.20, 0.20, 1` |

These are the colors of the game's own dialog. Use them instead of your own, so every mod's panel
looks the same.

## Design-space constants

The numbers were measured off the real settings dialog at 2560x1440, and they are in that design
space. `Unit` scales them to the player's resolution. It is `min(width / 2560, height / 1440)`,
because the game's dialog scales with the screen width, so on a screen that is not 16:9 your panel
still lines up with it.

| Constant | Value | What it measures |
| --- | --- | --- |
| `DesignWidth` | 2560 | The space the numbers below are in |
| `DesignHeight` | 1440 | Same |
| `SideMargin` | 70 | Dialog edge to content |
| `HeaderTop` | 44 | Dialog top to the title |
| `TitleHeight` | 56 | Title line |
| `SubtitleHeight` | 36 | Dim subtitle under it |
| `HeaderGap` | 34 | Clear space below the header |
| `LabelColumnRight` | 814 | Right edge of the label column |
| `ControlColumnX` | 838 | Left edge of the control column |
| `ControlColumnWidth` | 350 | Control column |
| `ValueColumnX` | 1206 | Left edge of the value column |
| `RowPitch` | 83 | One settings row to the next |
| `FooterButtonHeight` | 60 | Footer button |
| `FooterButtonBaseline` | 100 | Dialog bottom to the footer button's top |
| `FooterGap` | 20 | Between footer buttons |
| `ScrollGutter` | 44 | Scrollbar gutter |
| `ScrollThumb` | 28 | Scrollbar thumb, square |
| `TrackThickness` | 12 | Slider track |
| `SliderHandleWidth` | 15 | Slider handle |
| `SliderHandleHeight` | 44 | Slider handle |

Use `RowRects`, `Header`, `BodyRect` and `FooterButtonRect` instead of these numbers where you can.
The constants are public for layouts the helpers do not cover.

`AS2UiGeometry` holds the same numbers and the arithmetic `AS2Ui` lays out from, with no Unity types
in it. You can call it from code that does not run inside the game, such as your own tests.

[The Settings Dialog](The-Settings-Dialog) has where the measurements came from.

## Change what you draw on Layout, not on click

IMGUI builds its layout on `EventType.Layout`, then replays that structure for the input and Repaint
events of the same frame. If you open or close a panel the moment a button reports a click, the
number of layout groups changes partway through the frame, and Unity throws
`GUILayout: Mismatched LayoutGroup`.

You can avoid that in two ways:

- Queue the change and apply it on the next Layout event
- Draw from explicit rects and do not use `GUILayout` at all

Everything on this page uses explicit rects, so if you stay with these helpers you do not need to
queue anything.
