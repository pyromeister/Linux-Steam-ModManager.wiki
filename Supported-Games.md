# Supported Games

## Tested

Profiles verified end-to-end (install, enable/disable, uninstall, load order) by the maintainer.

| Game | Profile | Steam App ID | Engine | Script Extender | Notes |
|------|---------|-------------|--------|-----------------|-------|
| Craftopia | `craftopia` | 1307550 | BepInEx | — | ✅ Fully tested |
| Fallout 4 | `fallout4` | 377160 | Bethesda | F4SE | ✅ Fully tested |
| Fallout: New Vegas | `fallout_nv` | 22380 | Bethesda | NVSE | ✅ Fully tested — requires **GE-Proton** (stock Proton 9 breaks NVSE injection) |
| Planet Crafter, The | `planet_crafter` | 1284190 | BepInEx | — | ✅ Fully tested |
| Skyrim Special Edition | `skyrim_se` | 489830 | Bethesda | SKSE | ✅ Fully tested |
| Starfield | `starfield` | 1716740 | Bethesda | SFSE | ✅ Fully tested |

## Profile created, needs testing

Bundled profile exists. Feedback and PRs welcome.

| Game | Profile | Steam App ID | Engine | Notes |
|------|---------|-------------|--------|-------|
| 7 Days to Die | `7days_to_die` | 251570 | modfolder | Native Linux build |
| RimWorld | `rimworld` | 294100 | rimworld | Dedicated engine, reads ModsConfig.xml |
| Stardew Valley | `stardew_valley` | 413150 | modfolder | SMAPI auto-install supported |

## Community-reported / Untested

Games on NexusMods with mods available. Profile not yet created or not yet verified.

| Game | Steam App ID | Nexus Domain | Expected Engine | Notes |
|------|-------------|--------------|----------------|-------|
| Alchemy Factory | 3669570 | `alchemyfactory` | unknown | Unreal Engine, mod structure unknown |
| Crust, The | 1465470 | `thecrust` | unknown | Unreal Engine, mod structure unknown |
| Deep Rock Galactic: Survivor | 2321470 | `deeprockgalacticsurvivor` | unknown | Unity, mod structure unknown |
| Factorio | 427520 | `factorio` | — | Mods in `~/.factorio/mods/`, not game dir — architecture mismatch |
| Into the Dead: Our Darkest Days | 2239710 | `intothedeadourdarkestdays` | unknown | Unity, early access |
| Last Starship, The | 1857080 | — | unknown | Not yet on Nexus |
| Little Rocket Lab | 2451100 | `littlerocketlab` | unknown | Unity, mod structure unknown |
| Path of Exile | 238960 | `pathofexile` | — | No official mod support |
| Soulmask | 2646460 | `soulmask` | unknown | Unreal Engine, pak-based mods |
| Soulstone Survivors | 2066020 | `soulstonesurvivors` | unknown | Unity, no BepInEx detected |
| Yakuza Kiwami 3 & Dark Ties | 3937550 | `yakuzakiwami3` | unknown | Console port, mod support unclear |

## Requesting a new game

[Open a Game Request](https://github.com/pyromeister/Linux-Steam-ModManager/issues/new?template=game_request.yml) — include the Steam App ID and how mods are installed for that game.

Or add it yourself: [Game Profile Schema](Game-Profile-Schema) · [Adding a New Game](Adding-a-New-Game)
