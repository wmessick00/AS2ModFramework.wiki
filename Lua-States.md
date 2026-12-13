# Lua States

Every Lua state in the game comes from one factory method, so one hook covers all of them. The
framework exposes it as `AS2Events.LuaStateCreated`, see [AS2Events](AS2Events#luastatecreated).

## LuaSandbox.NewLua

```csharp
static public Lua NewLua(string name)
static public void LoadSafeTypes(Lua lua)
```

The game only ever calls it with `"Skin"` or `"Mod"`, which is the `kind` you get on the event. The
event fires after `NewLua` returns, before the game registers its own API into the state and before
the script runs. That is the point to add your own globals.

## Expect several per song

Expect several `Skin` and `Mod` pairs for one song. One play was seen to make 3 pairs. `LuaController.OnDisable` disposes the state
and `Awake` makes a new one, so the state being rebuilt during one song is normal. Make your
registration cheap, and safe to run more than once.

## The sandbox

`NewLua` does more than create the state:

```csharp
lua = new Lua(true);
if (fullSecuritySandbox) { lua.SecureLuaFunctions(); LuaSandbox.Sandboxify(lua); }
LuaSandbox.LoadSafeTypes(lua);
return lua;
```

`Sandboxify` checks that all of these are gone, and fails the state if any of them are still there:

```lua
assert(nil == package)    assert(nil == io)         assert(nil == require)
assert(nil == module)     assert(nil == os.execute) assert(nil == os.exit)
assert(nil == os.getenv)  assert(nil == os.remove)  assert(nil == os.rename)
assert(nil == luanet)     assert(nil == load_assembly)
```

`luanet` and `load_assembly` are LuaInterface's way into the CLR, so those two matter most.
`LoadSafeTypes` then limits the types a script can reach to a list of about 40.

The game does this because skin and mode scripts come from the Steam Workshop. A player subscribes
to a skin, and someone else's Lua runs on their machine.

So the state you get on `LuaStateCreated` is already sandboxed. What you register into it is not.
`RegisterFunction` never checks the type list, and anything you register can be called by every
Workshop skin the player has. Do not register anything that can reach files, the network, processes
or reflection, and treat every argument as hostile.

## The player can turn the sandbox off

`fullSecuritySandbox` is true by default. The only thing that turns it off is the
`+disablemodsecuritysandbox` launch argument. If a player uses it, every state is unsandboxed,
including the ones your handler sees.

## Where the states live

```
LuaController.lua           static public Lua      <- skin state, public
LuaController.Awake()                              <- calls LuaSandbox.NewLua("Skin")
LuaController.Start()                              <- registers the skin API, then DoCode
LuaController.DoCode(string code, string path)     <- runs the script

LuaMods.instance            static public LuaMods
LuaMods.lua                 private Lua            <- mode state. Use LuaStateCreated instead of reflecting for it
LuaMods.BeforeBuildHighway()                       <- private
```

## Older ways to get at a state

You may see these in older mods. `LuaStateCreated` replaces all three:

| Old approach | Problem |
| --- | --- |
| `Messenger.AddListener("LuaSkinFunctionsRegistered", ...)` | Skin states only |
| `Messenger.AddListener("LuaModFunctionsRegistered", ...)` | Mode states only |
| `typeof(LuaMods).GetField("lua", NonPublic \| Instance)` | Breaks with no error if a patch renames the field |

The game's `Messenger` bus is still fine to use for anything it does broadcast, see
[AS2GameEvents](AS2GameEvents).
