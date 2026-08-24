# Input Lock

Hold this while a mod panel is on screen, so clicks do not fall through to the game underneath.

```csharp
public static IDisposable Lock()
```

## Why it is needed

The selector screens are EZGUI and read `UnityEngine.Input` directly. A mod drawing an overlay has
to call `UIManager.LockInput()` or clicks go straight through to the list underneath. Consuming
IMGUI events does not help.

## Using it

```csharp
private IDisposable _lock;

private void Open()
{
    _lock = AS2Input.Lock();
}

private void Close()
{
    if (_lock != null) { _lock.Dispose(); _lock = null; }
}
```

`Lock` never returns null and never throws. If the UI manager is missing, the handle is simply
inert. `Dispose` is safe to call twice.

## It belongs to a UIManager instance

`UIManager.LockInput()` and `UnlockInput()` are a counter, so several mods holding the lock at once
already compose correctly — provided each one releases exactly the manager it locked.

That proviso is the whole reason `AS2Input` exists. The counter lives on the `UIManager` **instance**,
not on a static. If the scene changes while a panel is open, the old manager and its count are gone,
and unlocking the *new* one decrements a counter this mod never incremented. Every other mod's lock
is then silently released.

The handle returned by `Lock` captures the exact manager it locked and releases that one or nothing.

Do not call `UIManager.LockInput()` yourself. Use `AS2Input.Lock()`.

## Where it is taken for you

[Mod Menu](Mod-Menu) takes the lock in `AS2ModMenu.Open` and releases it in `Close`. A panel opened
from a Mod Menu row does not need its own lock while the hub still holds one, but it does need one
once the hub has closed itself and handed over.
