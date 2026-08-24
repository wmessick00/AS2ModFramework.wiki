# Features

Everything AS2.ModApi exposes to a mod, with the page that covers it.

## Events

- [AS2Events](AS2Events) — 5 events raised straight from a Harmony patch on the game's own methods
- [AS2GameEvents](AS2GameEvents) — 28 events bridged off the game's own message bus
- [RideResult and SongInfo](RideResult-and-SongInfo) — the two payload structs, plus `SelectorKind`

## UI

- [Mod Menu](Mod-Menu) — `AS2ModMenu.Register`, a shared hub every mod adds one row to
- [AS2Ui Controls](AS2Ui-Controls) — rows, sliders, toggles, buttons and panels in the game's own style
- [Scrolling](Scrolling) — `AS2Ui.BeginScroll`, `EndScroll` and `Scrollbar`
- [Input Lock](Input-Lock) — `AS2Input.Lock`, so typing in a mod UI does not also drive the game

## Storage

- [AS2Paths](AS2Paths) — `BepInEx\data\` for content data, and what a file name is allowed to be
- [AS2Store](AS2Store) — a read and an atomic write that survive a failed swap
- [Targets and Keys](Targets-and-Keys) — enumerate skins and modes, and key them stably

## Game internals

- [The Loading Chain](The-Loading-Chain) — doorstop to bootstrap to BepInEx to plugins
- [Lua States](Lua-States) — `LuaSandbox.NewLua`, and the states the game makes
- [The Settings Dialog](The-Settings-Dialog) — adding a row to the game's own settings dialog

## Contributing

- [Adding a Hook](Adding-a-Hook) — probe the signature, write the patch, expose it as an event
- [Distributing a Mod](Distributing-a-Mod) — the package split, and what may be redistributed

## Smaller things that get no page of their own

- `AS2Paths.MigrateDataFile` moves a file a mod used to keep elsewhere into `BepInEx\data\`, once.
  It never throws and it will not clobber a newer file
- `AS2Store.Quarantine` renames a file that failed to parse, so the next launch starts clean
  instead of failing the same way
- `TargetResolver.DefaultSchemaFileName` is `modsettings.lua`, the file that marks a folder as a
  real target rather than a Steam Workshop container
- A Harmony patch that throws is not recorded, and the patches after it still apply. One missing
  game type costs only its own hook

## Not callable from a mod

These are `internal` to AS2.ModApi. They are listed so a reader stops looking for them.

- `PathGuard` — the file name rules. What it refuses is documented on [AS2Paths](AS2Paths) and
  [Targets and Keys](Targets-and-Keys)
- `MessengerBridge` — the bridge behind AS2GameEvents. Documented on [AS2GameEvents](AS2GameEvents)
- `ScorecardReader`, `MessageTable`, `ScrollTurns`, `Patches`, `Str`, `ModMenuRegistry`
