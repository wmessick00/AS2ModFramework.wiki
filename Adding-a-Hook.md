# Adding a Hook

What to do when your mod needs to know about something the framework does not broadcast.

Before you write a patch, check [AS2Events](AS2Events) and [AS2GameEvents](AS2GameEvents) again,
and check whether the game's own `Messenger` bus already broadcasts it. Listening on the bus is
always safer than patching.

## 1. Find the real signature

Do not guess a method's signature. A Harmony patch against a method that does not exist either does
nothing or throws when it is applied, and the community patch rebuilds `Assembly-CSharp.dll` on
every update, so a signature can change under you.

Start with what is already known:

- `docs/reference/probe-dump.txt` in the [repository][repo] has the declared members of every type
  the framework already hooks
- The game ships two decompiled sources in `Audiosurf2_Data\Managed\`, `luacontroller.cs` and
  `scenemanager.cs`
- `classlist.txt` in the same folder lists every type, so you can confirm a type exists at all

```bash
GAME="/c/Program Files (x86)/Steam/steamapps/common/Audiosurf 2"
grep -i "YourType" "$GAME/Audiosurf2_Data/Managed/classlist.txt"
```

If the type is not in the dump, use the probe. Clone the [repository][repo], add the type name to
`TypesOfInterest` in `src/AS2.Probe/ProbePlugin.cs`, then build it:

```bash
dotnet build src/AS2.Probe/AS2.Probe.csproj -c Release
cp build/plugins/AS2.Probe.dll "$GAME/BepInEx/plugins/"
```

Start the game, then read `<game>\AS2ModLoader\probe-dump.txt`. The probe looks everything up by
name, so it builds even when a game type is internal.

Make sure you remove `AS2.Probe.dll` from `BepInEx\plugins\` when you are done. It is a tool, not
something to leave installed.

## 2. Write the patch in your own mod

Add a reference to `0Harmony`, see [Your First Plugin](Your-First-Plugin#other-references). Then
patch by name, the same way the framework does:

```csharp
private static void ApplyPatches(Harmony harmony, ManualLogSource log)
{
    Type t = AccessTools.TypeByName("SomeGameType");
    if (t == null) { log.LogWarning("SomeGameType not found; YourEvent unavailable."); return; }

    try
    {
        // Pass the parameter types if the method is overloaded, or the lookup throws
        MethodInfo target = AccessTools.DeclaredMethod(t, "SomeMethod", new[] { typeof(string) });
        if (target == null) { log.LogWarning("SomeGameType.SomeMethod not found."); return; }

        harmony.Patch(target, postfix: new HarmonyMethod(typeof(YourPatches), nameof(YourPostfix)));
    }
    catch (Exception e) { log.LogWarning("Could not patch SomeGameType.SomeMethod: " + e.Message); }
}

private static void YourPostfix(string __0)
{
    // react here
}
```

Things to follow so a patch update does not take your whole mod down:

- Look up types and methods with `AccessTools` by name, and patch each one in its own `try`. Do not
  use `[HarmonyPatch]` attributes with `PatchAll()`. If one member is renamed, `PatchAll()` fails
  the whole batch, and you lose every patch instead of one
- Use `AccessTools.DeclaredMethod`, not `AccessTools.Method`. `Method` also searches the base types,
  so if a patch update removes the method from the type you named, it silently patches the base
  type's method instead, and your postfix runs for every subclass
- Use `__0`, `__1` and so on for the arguments. Each one is type checked, and `__args` boxes every
  argument into an `object[]` on every call
- Declare `__result` as its exact type, never as `object`
- Make the postfix `static`, and name it with `nameof()` so a rename is a compile error

Generally use a postfix. Only use a prefix when you really need to stop the game's own code from
running, and keep in mind that skipping the original in HarmonyX does not combine with other mods'
prefixes the way upstream Harmony does.

## 3. If you raise your own event

If other code subscribes to what your patch reports, raise it the way the framework does:

```csharp
public static event Action<string> YourThing;

internal static void RaiseYourThing(string arg)
{
    Action<string> subscribers = YourThing;   // read the field once
    if (subscribers == null) return;
    foreach (Action<string> h in subscribers.GetInvocationList())
    {
        try { h(arg); }
        catch (Exception e) { Log.LogError("YourThing handler threw: " + e); }
    }
}
```

- Copy the event field into a local before you check it. Another thread can `-=` the last handler
  between two reads of the field, and `GetInvocationList` then throws on the game thread
- Put the `try` around each handler, not around the whole loop. One `try` around the loop means one
  handler that throws stops every handler after it

## 4. Check it fired

Log something from the postfix the first time it runs, then start the game and do the thing that
should trigger it. Check `BepInEx\LogOutput.log` for your line and for any Harmony warning. See
[Deploying and Logs](Deploying-and-Logs).

## Getting it into the framework

If the hook would be useful to other mods, open an issue on the [repository][repo] with the type, the
method and the signature from the probe dump. A new event is added in a minor version and does not
break any existing mod.

[repo]: https://github.com/wmessick00/AS2ModFramework
