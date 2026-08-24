# Adding a Hook

Never guess a signature. Dump the real one first.

A Harmony patch against a method that does not exist fails silently, or throws at patch time. And
the community patch rewrites `Assembly-CSharp.dll` on every update.

Get the real signature, then write the patch so a future rename degrades gracefully.

## 1. Check what is already known

`docs/reference/probe-dump.txt` in the repo has the full declared members of the nine types this API
already hooks. [Lua States](Lua-States) and [The Settings Dialog](The-Settings-Dialog) are the
annotated versions of the parts that matter most.

The game ships two decompiled sources: `Audiosurf2_Data\Managed\luacontroller.cs` and
`scenemanager.cs`. Grep `classlist.txt` in the same folder to confirm a type exists at all.

```bash
GAME="/c/Program Files (x86)/Steam/steamapps/common/Audiosurf 2"
grep -i "YourType" "$GAME/Audiosurf2_Data/Managed/classlist.txt"
```

## 2. If it is not in the dump, extend the probe

Add the type name to `TypesOfInterest` in `src/AS2.Probe/ProbePlugin.cs`, then build and deploy it.

```bash
dotnet build src/AS2.Probe/AS2.Probe.csproj -c Release
cp build/plugins/AS2.Probe.dll "$GAME/BepInEx/plugins/"
```

Launch the game, then read `<game>\AS2ModLoader\probe-dump.txt`. Copy the refreshed dump back into
`docs/reference/` if it changed.

**Remove `AS2.Probe.dll` from `BepInEx\plugins\` afterwards.** It is a dev tool, not a shipped
component.

The probe resolves everything by name through `AccessTools`, so it never fails to build because a
game type is internal.

## 3. Write the patch

In `src/AS2.ModApi/Patches.cs`, following the existing shape.

```csharp
private static void WireYourThing(Harmony harmony)
{
    Type t = AccessTools.TypeByName("SomeGameType");
    if (t == null) { ModApiPlugin.Log.LogWarning("SomeGameType not found; YourEvent unavailable."); return; }

    Patch(harmony, t, "SomeMethod", null, nameof(YourPostfix));
}

private static void YourPostfix(string __0)
{
    AS2Events.RaiseYourThing(__0);
}
```

Call it from `ApplyAll`. The non-negotiables:

- **`AccessTools` by name, never a `[HarmonyPatch]` attribute.** Attribute patching plus `PatchAll()`
  fails as a batch, so one renamed member kills every other patch. The `Patch` helper try-catches and
  logs the specific member instead
- **`__0`, `__1` for arguments, not `__args`.** House style, not a version limit — HarmonyX added
  `__args` in 2.8.0 and BepInEx 5 ships 2.9.0. `__0` names one parameter and gets a compile-time
  type check, and `__args` boxes every argument into an `object[]` on every call
- **Declare `__result` as its exact type**, never as `object`
- **Postfixes must be `static`**, and referenced through `nameof()` so a rename is a compile error

Prefer a postfix. Use a prefix only to genuinely suppress behaviour, and remember that HarmonyX
prefix cancellation does not compose the way upstream Harmony's does.

## 4. Expose it as an event

In `src/AS2.ModApi/AS2Events.cs`.

```csharp
public static event Action<string> YourThing;

internal static void RaiseYourThing(string arg)
{
    Action<string> subscribers = YourThing;
    if (subscribers == null) return;
    foreach (Action<string> h in subscribers.GetInvocationList())
        Safe("YourThing", delegate { h(arg); });
}
```

Two rules. Both have cost real bugs.

**Copy the event field to a local before you look at it.** A multicast event field goes null on the
last `-=`, and a mod may call `-=` from a worker thread:

- Read the field twice — once to null-check, once for `GetInvocationList`
- The removal lands between the two reads
- `GetInvocationList` throws `NullReferenceException`
- `Safe` does not cover it. `Safe` wraps the subscriber call, and this throws while building the
  list of subscribers to call
- What is left is an uncaught exception in a Harmony postfix, on the game thread

Document the consequence on the event: a handler removed mid-raise can still get one more call.

**Wrap each subscriber in `Safe`, not the whole multicast.** One try-catch around the loop lets one
mod's exception silently stop every later subscriber.

Document in the XML comment when it fires relative to game state — "before the script runs", "after
the screen is enabled". That timing is the part callers cannot work out for themselves.

## 5. Verify

One launch, batched. Log something from the postfix the first time so you can see it fire before you
trust it. See [Deploying and Logs](Deploying-and-Logs) for what to ask for and which logs to read.

The cold checks cover the patch table itself:

```bash
dotnet run --project tests/AS2.ModApi.Tests
```

`PatchChecks` asserts the exact set of patches applied, that a missing type takes only its own hooks
with it, and that a patch which throws does not stop the ones after it.

## 6. Downstream

`AS2-SkinSettings` is a separate repository, checked out beside this one at `..\AS2-SkinSettings`, and
it consumes these events.

Adding an event is backward compatible. Changing a signature is not — update that repository in the
same change, and build `AS2.ModApi` first, since it references the built DLL.
