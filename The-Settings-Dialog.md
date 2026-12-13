# The Settings Dialog

The game's own settings dialog, which is where the [Mod Menu](Mod-Menu) button lives and what
[AS2Ui Controls](AS2Ui-Controls) are measured from.

## The dialog

```
Settings : Menu
  static bool dialogOpen          <- whether the dialog is up
  private void OnEnable()         <- AS2Events.SettingsDialogToggled(true)
  private void OnDisable()        <- AS2Events.SettingsDialogToggled(false)
  void buildOriginalSettings()    <- page 1
  void buildAS2InfoSettings()     <- page 2, added by the community patch
  void triggerChangePage()
  void Clicked_OK() / onBack()
  GameObject dialogRoot
```

`AS2Events.SettingsDialogToggled` fires on the change. `AS2Ui.SettingsDialogOpen` reads
`Settings.dialogOpen` directly, for when you need the current state.

## Why mods draw in IMGUI

The dialog is EZGUI. Its rows are built in code and passed to
`Menu.setContents(Item[] items, int num, float xOffset)`, and each row needs a prefab behind it, such
as `Menu.backButtonPrefab` or `Menu.defaultPrefab`. Adding a real EZGUI row means supplying a
prefab, which does not work well for settings that change from skin to skin.

So mods draw their panels in IMGUI with [AS2Ui Controls](AS2Ui-Controls), which copy the dialog's
look, and only while `Settings.dialogOpen` is true.

## Adding your mod to it

Register a row with the Mod Menu. Do not draw your own button in the dialog.

```csharp
AS2ModMenu.Register("My Mod", "Configure my mod.", OpenMyPanel);
```

The Mod Menu button sits at `AS2Ui.EntryButtonRect`: 320 x 60 design units, centered 666 left of the
dialog's center and 60 above its bottom edge. That is the one space the dialog leaves free.

## Where the measurements came from

`AS2Ui` uses measurements taken off the real dialog at 2560x1440. They are in that 1440p design
space, and `AS2Ui.Unit` scales them. EZGUI centers the dialog, so positions are offsets from the
center of the screen or of the dialog.

| Thing | Design units | In code |
| --- | --- | --- |
| Dialog | 1716 x 1216, centered on screen | `AS2Ui.DialogRect` |
| Label column right edge | 814 from the dialog's left edge | `AS2Ui.LabelColumnRight` |
| Control column | x 838, width 350 | `AS2Ui.ControlColumnX`, `ControlColumnWidth` |
| Value column | x 1206 | `AS2Ui.ValueColumnX` |
| Row pitch | 83 | `AS2Ui.RowPitch` |
| Free space for the Mod Menu button | 320 x 60, centered 666 left of the dialog's center, 60 above its bottom edge | `AS2Ui.EntryButtonRect` |
| Side margin | 70 | `AS2Ui.SideMargin`, `AS2Ui.ContentRect` |
| Title block | title 56 tall at y 44, dim subtitle 36 under it, 34 clear below | `AS2Ui.Header`, `AS2Ui.HeaderHeight` |
| Button row | 60 tall, its top 100 above the dialog's bottom edge | `AS2Ui.FooterButtonRect`, `AS2Ui.FooterHeight` |
| Scrollbar gutter and thumb | 44 wide, 28 square | `AS2Ui.ScrollGutter`, `AS2Ui.ScrollThumb` |

Use the helper methods where you can, see
[AS2Ui Controls](AS2Ui-Controls#design-space-constants).
