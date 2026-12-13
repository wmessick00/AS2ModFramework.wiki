# Distributing a Mod

How to package a mod built on the framework so players can install it by hand or through Vortex.

## Where things stand

- AS2ModFramework is on Nexus Mods at [audiosurf2/mods/1][nexus]
- The Audiosurf 2 extension for Vortex is on Nexus at [site/mods/2315][vortex-ext]. It deploys into
  the game folder, and it adds a launcher that passes the doorstop argument, so a player using Vortex
  does not need the Steam launch option
- The community patch is not on Nexus. Vortex cannot download it or check for it, so your mod page
  should tell players to install it first
- There is no Thunderstore listing for Audiosurf 2

## Packaging your mod

Generally your mod is one DLL that goes into `BepInEx\plugins\`. There are two layouts that work:

- A zip with `YourMod.dll` at the top level. The Vortex extension routes a loose `.dll` into
  `BepInEx\plugins\` for you
- A zip laid out relative to the game folder, with your DLL at `BepInEx\plugins\YourMod.dll`. Use
  this one if your mod also ships other files, such as a data file or a skin

Do NOT put `AS2.ModApi.dll` in your zip. If two copies end up in the plugins folder, there are two
`AS2Events` types, and a subscription on one never sees a raise on the other. Mark AS2ModFramework as
a requirement on your Nexus page instead.

Do not put BepInEx in your zip either. The framework already ships it, and a second copy with its
own `winhttp.dll` or `doorstop_config.ini` replaces the community patch's files and stops every mod
from loading. See [The Loading Chain](The-Loading-Chain) for why.

## What to tell players on your mod page

Include these three things, in this order:

1. Install the [Audiosurf 2 Community Patch][patch]
2. Install [AS2ModFramework][nexus], through Vortex or by hand, see [Installing](Installing)
3. Install your mod

If they use Vortex, they need to start the game from Vortex's Play button. If they start it from
Steam, mods only load when the Steam launch option is set. It is worth saying that on your page,
because a game started the wrong way just runs with no mods and gives no error.

## Your version and your dependency

Use `[BepInDependency(ModApiPlugin.Id)]` with no version unless your mod needs something added in a
specific release. If it does, pass that version as the minimum so BepInEx refuses to load your mod
against an older framework and says why in `LogOutput.log`:

```csharp
[BepInDependency(ModApiPlugin.Id, "0.4.0")]
```

New events and members are added without breaking existing mods. A removed or changed member is a
major version bump.

## Redistribution

If you only ship your own DLL, there is nothing to check here.

The framework's own zip carries BepInEx unmodified under LGPL v2.1, with
`AS2ModLoader\THIRD-PARTY-NOTICES.txt` naming the version, source URL, SHA-256 and license. If you
ever repackage the framework, for example in a modpack, keep that file in every archive that holds
`BepInEx\core\`.

[nexus]: https://www.nexusmods.com/audiosurf2/mods/1
[vortex-ext]: https://www.nexusmods.com/site/mods/2315
[patch]: https://audiosurf2.info/download/windows
