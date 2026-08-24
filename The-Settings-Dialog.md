# The Settings Dialog

The game's own settings dialog, and how a mod puts an entry point inside it rather than floating one
over the game.

## The dialog

```
Settings : Menu
  static bool dialogOpen          <- authoritative "is the dialog up"
  private void OnEnable()         <- AS2Events.SettingsDialogToggled(true)
  private void OnDisable()        <- ...(false)
  void buildOriginalSettings()    <- page 1
  void buildAS2InfoSettings()     <- page 2, added by the community patch
  void triggerChangePage()
  void Clicked_OK() / onBack()
  GameObject dialogRoot
```

The event is `AS2Events.SettingsDialogToggled`, an `Action<bool>`.

`AS2Ui.SettingsDialogOpen` reads `Settings.dialogOpen` directly, for code that needs the current
state rather than the transition.

## It is EZGUI, not IMGUI

Rows are built programmatically and handed to `Menu.setContents(Item[] items, int num, float
xOffset)`, with prefabs behind them — `Menu.backButtonPrefab`, `Menu.defaultPrefab`.

Appending a native row therefore means supplying a prefab, which for content that changes per skin is
not practical. That is why [AS2Ui Controls](AS2Ui-Controls) reproduces the look in IMGUI instead.

`Settings.dialogOpen` is what makes that safe: a mod draws only while the dialog is genuinely up.

## Adding a row

The framework owns the one free button and mods register against it. See [Mod Menu](Mod-Menu).

```csharp
AS2ModMenu.Register("My Mod", "Configure my mod.", OpenMyPanel);
```

`AS2Ui.EntryButtonRect` is where that button sits: 320 x 60 in design units, centred 666 left of the
dialog's centre and 60 above its bottom edge. It is the space the dialog actually leaves free.

## Where the measurements came from

`AS2Ui` holds measurements taken off the real dialog at 2560x1440, expressed in a 1440p design space
and scaled by `AS2Ui.Unit`. Positions are offsets from the centre of the screen or of the dialog,
because EZGUI centres it.

| Thing | Design units | In code |
| --- | --- | --- |
| Dialog | 1716 x 1216, screen centred | `AS2Ui.DialogRect` |
| Label column right edge | 814 from the dialog's left edge | `AS2Ui.LabelColumnRight` |
| Control column | x 838, width 350 | `AS2Ui.ControlColumnX`, `ControlColumnWidth` |
| Value column | x 1206 | `AS2Ui.ValueColumnX` |
| Row pitch | 83 | `AS2Ui.RowPitch` |
| Free space for a mod's button | 320 x 60, centred 666 left of the dialog's centre, 60 above its bottom edge | `AS2Ui.EntryButtonRect` |
| Side margin | 70 | `AS2Ui.SideMargin`, `AS2Ui.ContentRect` |
| Title block | title 56 tall at y 44, dim subtitle 36 under it, 34 clear below | `AS2Ui.Header`, `AS2Ui.HeaderHeight` |
| Button row | 60 tall, its top 100 above the dialog's bottom edge | `AS2Ui.FooterButtonRect`, `AS2Ui.FooterHeight` |
| Scrollbar gutter and thumb | 44 wide, 28 square | `AS2Ui.ScrollGutter`, `AS2Ui.ScrollThumb` |

Use the helpers rather than the numbers. See
[AS2Ui Controls](AS2Ui-Controls#design-space-constants).

## Proving the injection worked

The strongest signal is the skin reporting its own values back, because it proves the whole chain —
schema parsed, value stored, `Setting()` injected, and the script read it.

Playing a song is the only thing that creates a Lua state, so a settings change that is never read
back proves nothing on its own. Change a value, then play a song, then read the log. See
[Deploying and Logs](Deploying-and-Logs).
