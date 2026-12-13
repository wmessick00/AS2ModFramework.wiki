# Features

Everything `AS2.ModApi` gives a mod, as of 0.4.0, with the page that covers each part.

## Events

- [AS2Events](AS2Events) — 5 events raised from Harmony postfixes on the game's own methods, plus
  the current selector and selection
- [AS2GameEvents](AS2GameEvents) — 26 events bridged off the game's own message bus: rides, songs,
  score, tricks, the player, traffic, Lua errors and the menus
- [RideResult and SongInfo](RideResult-and-SongInfo) — the two payload structs, plus `SelectorKind`

## UI

- [Mod Menu](Mod-Menu) — `AS2ModMenu`, one shared button in the game's settings dialog that every
  mod adds a row to
- [AS2Ui Controls](AS2Ui-Controls) — panels, rows, sliders, toggles, choices and buttons drawn in
  the game's own style, and `AS2UiGeometry` for the numbers behind them
- [Scrolling](Scrolling) — `AS2Ui.BeginScroll`, `EndScroll` and `Scrollbar`
- [Input Lock](Input-Lock) — `AS2Input.Lock`, so clicks on your panel do not also go to the game

## Storage

- [AS2Paths](AS2Paths) — `BepInEx\data\` for content data, and the rules for a data file name
- [AS2Store](AS2Store) — `Read`, `TryRead`, an atomic `WriteAtomic`, and `Quarantine` for a file
  that will not parse
- [Targets and Keys](Targets-and-Keys) — `TargetResolver`, to list skins and modes, give each one a
  stable key, and read a file out of its folder

## Game internals

- [The Loading Chain](The-Loading-Chain) — how the game gets from the doorstop to your plugin
- [Lua States](Lua-States) — `LuaSandbox.NewLua`, the states the game makes, and the sandbox
- [The Settings Dialog](The-Settings-Dialog) — the dialog the Mod Menu button sits in, and where
  the layout numbers came from
- [Adding a Hook](Adding-a-Hook) — when you need something the framework does not broadcast

## How the framework behaves

- Every Harmony patch it applies is a postfix. It does not change what the game does, it only
  reports it
- A subscriber that throws is caught and logged, and the other subscribers still run. The first
  exception from a handler is logged in full, and after that only a running count is logged, at 10,
  100, 1000 and so on
- If a patch update renames a game type, only the events that depend on that type stop working. The
  rest of the patches still apply, and the log names the one that failed
- `ModApiPlugin.Id` is `as2.modapi`. Use it in your `[BepInDependency]`
