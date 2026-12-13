# Input Lock

Hold this while your panel is on screen, so the player's clicks do not also go to the game under
it.

```csharp
public static IDisposable AS2Input.Lock()
```

## Why you need it

The selector screens are EZGUI, and they read `UnityEngine.Input` directly. Using up the IMGUI event
in your panel does not stop them. Unless the game's `UIManager` input is locked, a click on your
panel also clicks the list underneath.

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

- `Lock` never returns null and never throws
- If there is no `UIManager` at the time, you get a handle that does nothing
- Calling `Dispose` twice is safe

Do not call `UIManager.LockInput()` yourself. Use `AS2Input.Lock()`.

## Why not call UIManager directly

`UIManager.LockInput()` and `UnlockInput()` are a counter, so several mods can hold the lock at the
same time as long as each one unlocks the same manager it locked. The counter belongs to the
`UIManager` instance, and the game makes a new one when the scene changes. If you unlock the new
manager, you take away a lock some other mod is holding.

The handle from `Lock` remembers the exact manager it locked, and `Dispose` releases that one or
nothing.

## Where it is taken for you

`AS2ModMenu.Open` takes a lock, and the hub releases it when it closes. The hub closes itself before
it calls your row's callback, so take your own lock when your panel opens. See [Mod Menu](Mod-Menu).
