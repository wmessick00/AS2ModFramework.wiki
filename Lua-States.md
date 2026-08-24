# Lua States

Every Lua state in the game is created by one factory, so one hook gives you all of them.

## LuaSandbox.NewLua

```csharp
static public Lua NewLua(string name)
static public void LoadSafeTypes(Lua lua)
```

Verified at runtime to be called with exactly two values: `"Skin"` and `"Mod"`.

A single postfix gives you every state, before the game registers its own API into it and before the
script runs. That is the right moment to add globals.

Exposed as `AS2Events.LuaStateCreated`, an `Action<Lua, string>`. See [AS2Events](AS2Events).

## What this one hook replaced

| Old approach | Problem |
| --- | --- |
| `Messenger.AddListener("LuaSkinFunctionsRegistered", ...)` | Skin states only |
| `Messenger.AddListener("LuaModFunctionsRegistered", ...)` | Mode states only |
| `typeof(LuaMods).GetField("lua", NonPublic \| Instance)` | Silently breaks if the patch renames the field |

## Expect several per song

Roughly three `Skin` and `Mod` pairs were observed for one play. `LuaController.OnDisable` disposes
the state and `Awake` makes a new one, so per-song recreation is normal.

Make injection idempotent and cheap.

## The state is sandboxed, and what you register is not

`NewLua` is not just a factory. Its whole body, read off the shipped `Assembly-CSharp` with Cecil:

```csharp
lua = new Lua(true);
if (fullSecuritySandbox) { lua.SecureLuaFunctions(); LuaSandbox.Sandboxify(lua); }
LuaSandbox.LoadSafeTypes(lua);
return lua;
```

`Sandboxify` runs this against the new state, so any of these still being present is a hard failure:

```lua
assert(nil == package)    assert(nil == io)         assert(nil == require)
assert(nil == module)     assert(nil == os.execute) assert(nil == os.exit)
assert(nil == os.getenv)  assert(nil == os.remove)  assert(nil == os.rename)
assert(nil == luanet)     assert(nil == load_assembly)
```

`luanet` and `load_assembly` are LuaInterface's bridge to the CLR. `LoadSafeTypes` then narrows
reachable types to a whitelist of about forty.

This is deliberate and it is not decoration. **Skin and mode scripts are Steam Workshop downloads.**
A player subscribes to a skin, and someone else's Lua runs on their machine.

Because the postfix runs *after* `NewLua` returns, the state `LuaStateCreated` hands you is already
sandboxed. What it does not do is sandbox **you**. `RegisterFunction` never consults the whitelist,
so anything a mod registers is reachable by every Workshop skin the player has.

Register nothing with file, network, process or reflection reach, and treat every argument as
hostile — it arrives from Lua, so the signature guarantees nothing about it.

## The sandbox can be switched off by the player

`fullSecuritySandbox` defaults to true in the static constructor, and exactly one thing clears it:
the `+disablemodsecuritysandbox` launch argument.

A player who passes it gets an unsandboxed state, and so does anything subscribed to this event.

## The states themselves

```
LuaController.lua           static public Lua      <- skin state, public, no reflection needed
LuaController.Awake()                              <- calls LuaSandbox.NewLua("Skin")
LuaController.Start()                              <- registers the skin API, then DoCode
LuaController.DoCode(string code, string path)     <- runs the script

LuaMods.instance            static public LuaMods
LuaMods.lua                 private Lua            <- mode state, do not reflect for this any more
LuaMods.BeforeBuildHighway()                       <- private, broadcast point for the old message
```

## The game's own bus

`Messenger` is still a legitimate extension point where it broadcasts what you need. An intended hook
beats a patch. It just does not broadcast much — see [AS2GameEvents](AS2GameEvents) for what it does
carry.
