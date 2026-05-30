# Supported Games

Bundled profiles live in `lsmm/games/*.json`. User profiles in `~/.config/linux-mod-manager/games/` can add or override profiles locally.

## Tested / bundled profiles

| Game | Profile | Steam App ID | Engine | Script Extender / Loader | Notes |
|------|---------|-------------|--------|---------------------------|-------|
| Starfield | `starfield` | 1716740 | Bethesda | SFSE | Bethesda `Data/`, `Plugins.txt`, script extender helper |
| Skyrim Special Edition | `skyrim_se` | 489830 | Bethesda | SKSE | Bethesda `Data/`, `Plugins.txt`, script extender helper |
| Fallout 4 | `fallout4` | 377160 | Bethesda | F4SE | Bethesda `Data/`, `Plugins.txt`, script extender helper |
| Fallout: New Vegas | `falloutnv` | 22380 | Bethesda | NVSE | Uses `appdata_name: FalloutNV`; GE-Proton may be needed for NVSE injection |
| The Planet Crafter | `planet_crafter` | 1284190 | BepInEx | — | Proton/Windows BepInEx profile, `BepInEx/plugins` |
| Craftopia | `craftopia` | 1307550 | BepInEx | — | Proton/Windows BepInEx profile, `BepInEx/plugins` |
| Stardew Valley | `stardew_valley` | 413150 | ModFolder / SMAPI | SMAPI | Native Linux build; SMAPI auto-install metadata is present |
| RimWorld | `rimworld` | 294100 | RimWorld | — | Dedicated engine; reads/writes `ModsConfig.xml` |
| 7 Days to Die | `7days_to_die` | 251570 | ModFolder | — | Native Linux build; installs into `Mods/` |

## Engine notes

- **Bethesda** profiles manage files under `Data/`, use Proton AppData paths for `Plugins.txt`, and can set up supported script extenders.
- **BepInEx** profiles place mods under `BepInEx/plugins` and can use BepInEx release metadata when configured.
- **ModFolder** profiles install into a configured mods directory such as `Mods/`.
- **RimWorld** uses its own engine for RimWorld mod folders and `ModsConfig.xml`.

## Community-reported / unprofiled candidates

These games are known candidates but do not currently have bundled profiles. Open an issue or PR if you can verify install paths and mod structure.

| Game | Steam App ID | Nexus Domain | Expected Engine | Notes |
|------|-------------|--------------|----------------|-------|
| Alchemy Factory | 3669570 | `alchemyfactory` | unknown | Unreal Engine, mod structure unknown |
| The Crust | 1465470 | `thecrust` | unknown | Unreal Engine, mod structure unknown |
| Deep Rock Galactic: Survivor | 2321470 | `deeprockgalacticsurvivor` | unknown | Unity, mod structure unknown |
| Factorio | 427520 | `factorio` | custom | Mods in `~/.factorio/mods/`, not game dir — architecture mismatch |
| Into the Dead: Our Darkest Days | 2239710 | `intothedeadourdarkestdays` | unknown | Unity, early access |
| The Last Starship | 1857080 | — | unknown | Not yet on Nexus |
| Little Rocket Lab | 2451100 | `littlerocketlab` | unknown | Unity, mod structure unknown |
| Path of Exile | 238960 | `pathofexile` | unsupported | No official mod support |
| Soulmask | 2646460 | `soulmask` | unknown | Unreal Engine, pak-based mods |
| Soulstone Survivors | 2066020 | `soulstonesurvivors` | unknown | Unity, no BepInEx profile verified |
| Yakuza Kiwami 3 & Dark Ties | 3937550 | `yakuzakiwami3` | unknown | Console port, mod support unclear |

## Requesting a new game

[Open a Game Request](https://github.com/pyromeister/Linux-Steam-ModManager/issues/new?template=game_request.yml) — include the Steam App ID, Nexus domain if known, and how mods are installed for that game.

Or add it yourself: [Game Profile Schema](Game-Profile-Schema) · [Adding a New Game](Adding-a-New-Game)
