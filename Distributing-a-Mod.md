# Distributing a Mod

Getting a mod onto Nexus Mods and working under Vortex. The obstacles are not the ones packaging
guides prepare you for. The hard part is not the archive layout — it is that the install needs a
Steam launch option no mod manager can set.

Facts below were checked in August 2026. Re-check them, because both platforms move.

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
2. **An off-Nexus hard dependency.** The community patch is required and lives on ModDB. Vortex
   resolves dependencies from Nexus, so it cannot fetch or check it
3. **The Steam launch option.** This is the real blocker

```
--doorstop-target "<game>\AS2ModLoader\AS2.Bootstrap.dll"
```

**Vortex cannot set Steam launch options.** No archive layout, FOMOD installer or extension changes
that. It stays a manual step, and a wrong path here reports nothing — the game simply starts
unmodded, which is the worst failure mode to hand a mod-manager user who reasonably assumes the
manager did everything.

The ini fallback is not a way out. `doorstop_config.ini` belongs to the community patch, so deploying
over it puts Vortex in a fight with the patch updater. A managed deployment reverted on somebody
else's schedule is worse than a manual step that stays put.

## The two packages

`tools/pack.ps1` emits `AS2ModFramework`, `AS2ModLoader` and `AS2ModApi`, with a checksum for each.

| Package | Contents | Vortex |
| --- | --- | --- |
| `AS2ModLoader` | `BepInEx\core\`, `AS2ModLoader\AS2.Bootstrap.dll` | **Not deployable.** Two roots, plus the launch option. Manual install, or an extension `setup` that copies and then prompts |
| `AS2ModApi` | `BepInEx\plugins\AS2.ModApi.dll` | **Deploys cleanly.** One DLL into one folder is exactly the BepInEx shape Vortex already handles |

That is the strongest argument for splitting, and it is a different argument from the Thunderstore
one. Thunderstore wanted the split so a plain BepInEx plugin need not drag in the event layer. Nexus
and Vortex want it because it is the difference between one archive no mod manager can install, and
one manual prerequisite plus normal managed plugins.

Bundled, every consumer inherits the loader's unmanageability. Split, only the one-time prerequisite
is awkward.

It also matches how a player thinks about updates: the API changes when events are added, the loader
changes almost never, and bundling forces a re-download of BepInEx for an event signature.

## Your own mod

One DLL into `BepInEx\plugins\`. That is the shape Vortex already handles, and it is the shape to
aim for.

Depend on `AS2ModApi` rather than bundling `AS2.ModApi.dll` with your mod. Two copies in the plugins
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
