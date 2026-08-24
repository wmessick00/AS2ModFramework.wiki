# Distributing a Mod

Getting a mod onto Nexus Mods and working under Vortex.

The obstacles are not the ones packaging guides prepare you for. The archive layout is not the
problem, and neither is the launch option. What blocks it today is that Audiosurf 2 has no Nexus
page and no Vortex extension.

Facts below were checked August 2026. Re-check them. Both platforms move.

## Where things stand

| | State | Consequence |
| --- | --- | --- |
| Nexus game page for Audiosurf 2 | **Does not exist** | There is nothing to upload to yet |
| Vortex extension for Audiosurf 2 | **Does not exist**, no match in `Nexus-Mods/vortex-games` | Somebody has to write one |
| Thunderstore listing | Does not exist | Same shape of problem |

Both platforms add a game only when a conforming mod is submitted alongside the request, so the order
is forced: **a mod unlocks the listing, the listing does not unlock the mod.**

The framework is the wrong thing to lead with either way. It is infrastructure, and a player does not
want "a mod loader" — they want the thing it enables.

The Nexus page check was made by search rather than by loading the site, because nexusmods.com
refuses automated fetches. Confirm at `nexusmods.com/audiosurf2` before acting on it.

## What Vortex can and cannot do here

Vortex deploys a mod by linking files from a staging folder into **one** directory, the extension's
`queryModPath`. Three things fight that model, in increasing order of severity.

1. **Two install roots.** `AS2ModLoader\` and `BepInEx\` are siblings in the game folder. A single
   `queryModPath` cannot cover both
2. **An off-Nexus hard dependency.** The community patch is required and lives on
   [audiosurf2.info](https://audiosurf2.info/download/windows). Vortex resolves dependencies from
   Nexus, so it cannot fetch or check it
3. **The doorstop target.** Routine, and the part most often got wrong

```
--doorstop-target "<game>\AS2ModLoader\AS2.Bootstrap.dll"
```

Vortex cannot edit the **Steam** launch options field. It does not need to. A Vortex extension
defines its own tools, and a tool takes arguments:

```js
{
  id: 'audiosurf2-modded',
  name: 'Audiosurf 2 (modded)',
  executable: () => 'Audiosurf2.exe',
  parameters: ['--doorstop-target', '<game>/AS2ModLoader/AS2.Bootstrap.dll'],
  relative: true,
}
```

The player sets that as the default launcher and Vortex's Play button uses it. Ten of the first
forty extensions in `Nexus-Mods/vortex-games` already ship `parameters` this way — Blade and Sorcery
carries two, one per VR runtime.

This is the **script extender pattern**, and Nexus documents it officially in
[Tool Setup: Script Extenders](https://wiki.nexusmods.com/index.php/Tool_Setup:_Script_Extenders).
Every Skyrim and Fallout modder installs SKSE by hand, adds it as a tool, and sets it default. That
is a larger ask than one launch option, and millions of people do it.

The caveat that survives: a player who hits **Play in Steam** rather than launching through Vortex
gets an unmodded game with no error. Real, and the same caveat SKSE already lives with — launching
`SkyrimSE.exe` directly skips SKSE too. Say so on the description page and move on.

The ini fallback is still not a way out. `doorstop_config.ini` belongs to the community patch, so
deploying over it puts Vortex in a fight with the patch updater. A managed deployment reverted on
somebody else's schedule is worse than a manual step that stays put.

## Why other BepInEx games need none of this

The launch option is not a BepInEx thing. It is a consequence of sharing a doorstop with another
project.

A normal BepInEx install is: extract into the game folder, run the game.

- BepInEx drops `winhttp.dll` in the game root
- Windows resolves a DLL from the application directory before `System32`, so the game loads it on
  startup by itself
- Doorstop reads its target out of `doorstop_config.ini`
- No command-line arguments at all. The `--doorstop-*` flags exist only as overrides for that ini

Audiosurf 2 cannot do that, because the community patch got there first. It already ships
`winhttp.dll` and already owns the single `targetAssembly` slot.

- Ship our own `winhttp.dll` — replaces the patch's Doorstop 3.4.1 with 4.5.0, different entry
  point, patch breaks
- Overwrite `doorstop_config.ini` — the next patch update reverts it, silently and permanently

So the bootstrap does neither, and points the patch's existing doorstop at itself with the CLI
override instead. See [The Loading Chain](The-Loading-Chain).

That is also why Vortex handles other BepInEx games without complaint: one deploy root,
`BepInEx\plugins\`, and nothing to fight over. Subnautica and Subnautica: Below Zero both have
official Vortex extensions and both run BepInEx.

## Thunderstore does not hit this at all

Not because the packaging differs. Because the Thunderstore managers **launch the game themselves**.

r2modman and Thunderstore Mod Manager keep a per-profile folder and start the game with arguments
pointing at it — the same mechanism this framework uses:

```
--doorstop-enable true --doorstop-target "<profile>/BepInEx/core/BepInEx.Preloader.dll"
```

They need that for profile switching anyway, so setting a doorstop target is free.

| | Sets launch arguments? | Because |
| --- | --- | --- |
| r2modman, Thunderstore Mod Manager | yes | it owns the launch, and profiles require it |
| Vortex | through a tool entry | it links files and steps back, so the player picks the launcher |

**Watch the argument spelling if you package for Thunderstore.** The managers assume Doorstop 4 and
emit `--doorstop-target-assembly`. The community patch ships 3.4.1, which wants `--doorstop-target`.
Confirm which one the manager writes before assuming a stock package works unmodified.

## The two packages

`tools/pack.ps1` emits `AS2ModFramework`, `AS2ModLoader` and `AS2ModApi`, with a checksum for each.

| Package | Contents | Vortex |
| --- | --- | --- |
| `AS2ModLoader` | `BepInEx\core\`, `AS2ModLoader\AS2.Bootstrap.dll` | **Not deployable.** Two roots, plus the launch option. Manual install, or an extension `setup` that copies and then prompts |
| `AS2ModApi` | `BepInEx\plugins\AS2.ModApi.dll` | **Deploys cleanly.** One DLL into one folder is exactly the BepInEx shape Vortex already handles |

The strongest argument for splitting, and a different one from Thunderstore's:

- Thunderstore — so a plain BepInEx plugin need not drag in the event layer
- Nexus and Vortex — the difference between one archive no mod manager can install, and one manual
  prerequisite plus normal managed plugins

Bundled, every consumer inherits the loader's unmanageability. Split, only the one-time prerequisite
is awkward.

It matches how a player thinks about updates too. The API changes when events are added, the loader
changes almost never, and bundling forces a re-download of BepInEx for an event signature.

## Your own mod

One DLL into `BepInEx\plugins\`. The shape Vortex already handles, and the shape to aim for.

Depend on `AS2ModApi`. Do not bundle `AS2.ModApi.dll` with your mod — two copies in the plugins
folder means two `AS2Events` types, and a subscription on one is invisible to a raise on the other.

## Redistribution

The release bundles BepInEx unmodified under LGPL v2.1, with `THIRD-PARTY-NOTICES.txt` naming the
version, source URL, SHA-256 and licence.

Nexus requires the uploader to hold redistribution rights. LGPL grants them provided the notice
travels with the files, which it does.

Keep that file in every archive that contains `BepInEx\core\`, including any split package.

## References

- [Creating a Vortex game extension](https://github.com/Nexus-Mods/Vortex/wiki/MODDINGWIKI-Developers-General-Creating-a-game-extension)
- [Nexus: how to add a new game](https://help.nexusmods.com/article/104-how-can-i-add-a-new-game-to-nexus-mods)
- [`Nexus-Mods/vortex-games`](https://github.com/Nexus-Mods/vortex-games), the official extension collection
- [The Loading Chain](The-Loading-Chain) — why the launch option exists, and why the ini is the fallback
