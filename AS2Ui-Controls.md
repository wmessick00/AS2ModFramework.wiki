# AS2Ui Controls

IMGUI drawing helpers in the game's own style, so a mod panel does not look bolted on.

Every method here draws from an explicit `Rect`. None of it uses `GUILayout`, which sidesteps a
whole class of IMGUI bug — see the last section.

Needs `UnityEngine.IMGUIModule` and `UnityEngine.TextRenderingModule` referenced. See
[Your First Plugin](Your-First-Plugin).

## Scale and frame

Everything scales off one unit so a panel matches the game at any resolution.

| Member | Type | What it is |
| --- | --- | --- |
| `Unit` | `float` | The scale factor. Multiply every fixed size by it |
| `DialogRect` | `Rect` | Where the game's settings dialog sits |
| `EntryButtonRect` | `Rect` | The one spot the settings dialog leaves free for a mod button |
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

`Header` draws the title and returns the height it used, which is what `BodyRect` wants next.

```csharp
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

The three `*Row` methods are the ones to reach for. Each draws a full settings row — label on the
left, control in the middle, value on the right — laid out the way the game lays its own out.

`Toggle` and `Slider` are the bare controls, for when you are placing them yourself.

```csharp
for (int i = 0; i < settings.Length; i++)
{
    Rect row = AS2Ui.Row(content, i);
    settings[i].Enabled = AS2Ui.ToggleRow(row, settings[i].Name, settings[i].Enabled);
}
```

## Drawing and text

| Method | Signature |
| --- | --- |
| `Fill` | `static void Fill(Rect r, Color c)` |
| `Panel` | `static void Panel(Rect r)` |
| `EnsureStyles` | `static void EnsureStyles()` |
| `LineHeight` | `static float LineHeight(GUIStyle style, float width)` |
| `TextHeight` | `static float TextHeight(GUIStyle style, string text, float width)` |

Call `EnsureStyles` once at the top of `OnGUI` before you touch a style. The styles are built from
the game's own font and cannot exist before Unity is up.

Size a text block from `LineHeight` or `TextHeight` rather than from a fixed offset. A font size
rounded to whole pixels will not scale exactly with the row at some resolution, and a description
lands on top of a title when it does not.

## Styles

`Label`, `LabelRight`, `LabelCentre`, `Value`, `Title`, `Dim`, `DimWrap`. All `GUIStyle`, all
read-only, all valid after `EnsureStyles`.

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

These are the game's own dialog chrome. Use them rather than picking your own, so two mods' panels
do not disagree about what the game looks like.

## Design-space constants

The numbers were measured off the real settings dialog at 2560x1440, and they are expressed in that
design space. `Unit` scales them to whatever the player is actually running.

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

**Use `RowRects`, `Header`, `BodyRect` and `FooterButtonRect` rather than these numbers directly.**

They were prose in a document before they were code, and every mod that wanted a vanilla-looking row
copied them out of that table into its own drifting set of constants. They are public so that a mod
doing something unusual is not stuck, not because reaching for them is the normal path.

Where the measurements came from: [The Settings Dialog](The-Settings-Dialog).

## Apply a change on Layout, never on click

IMGUI builds its layout on `EventType.Layout` and replays that structure for the input and Repaint
events of the same frame.

Opening or closing a panel the instant a button reports a click changes how many layout groups
exist. Repaint then replays a structure that no longer matches, and Unity throws
`GUILayout: Mismatched LayoutGroup`.

Two ways out:

- Queue the change and apply it on the next Layout event
- Draw from explicit rects and do not use `GUILayout` at all

Everything on this page takes the second route. You need explicit rects anyway to line your columns
up with the game's, and it removes the need to queue anything.
