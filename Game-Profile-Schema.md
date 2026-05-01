# Game Profile Schema

Game profiles are JSON files that tell LSMM how to manage mods for a specific game.

## Location

| Priority | Path |
|----------|------|
| 1 — user (takes precedence) | `~/.config/linux-mod-manager/games/<slug>.json` |
| 2 — bundled | installed alongside the package in `lsmm/games/` |

Drop a file in the user directory to add a new game or override a bundled profile.
The `<slug>` becomes the internal identifier used with `--game` (e.g. `oblivion`, `skyrim_se`).

## Required fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display name shown in the UI |
| `steam_app_id` | string | Steam application ID (find at store.steampowered.com) |
| `engine` | string | Engine plugin — see [Engines](#engines) |
| `game_exe` | string | Game executable filename (e.g. `Starfield.exe`) |
| `install_subdir` | string | Subfolder name inside `steamapps/common/` (e.g. `Starfield`) |

## Optional fields

| Field | Type | Description |
|-------|------|-------------|
| `nexus_domain` | string | Nexus Mods game domain (e.g. `starfield`) — enables NXM links and update checks |
| `script_extender` | object | See [Script extender](#script-extender) |
| `modfolder` | object | Required for `modfolder` engine — see [ModFolder options](#modfolder-options) |
| `smapi` | object | Optional SMAPI auto-install for Stardew Valley — see [SMAPI options](#smapi-options) |

## Engines

| Value | Use for |
|-------|---------|
| `bethesda` | Starfield, Skyrim SE, Fallout 4 — manages `Data/` and `Plugins.txt` |
| `modfolder` | Stardew Valley, 7 Days to Die — copies files into a named `Mods/` folder |
| `bepinex` | Planet Crafter, Craftopia — Unity + BepInEx DLLs |
| `rimworld` | RimWorld — reads/writes `ModsConfig.xml` |

## Script extender

Only for `bethesda` engine games that have a script extender.

```json
"script_extender": {
  "name": "SFSE",
  "loader_exe": "sfse_loader.exe",
  "plugins_dir": "Data/SFSE/Plugins"
}
```

| Field | Description |
|-------|-------------|
| `name` | Short name shown in the UI (e.g. `SFSE`, `SKSE`, `F4SE`) |
| `loader_exe` | Filename of the script extender loader inside the game root |
| `plugins_dir` | Path relative to game root where SE DLL plugins live |

Set `"script_extender": null` (or omit the key) if the game has no script extender.

## ModFolder options

Required when `"engine": "modfolder"`.

```json
"modfolder": {
  "mods_dir": "Mods"
}
```

| Field | Description |
|-------|-------------|
| `mods_dir` | Subdirectory inside the game folder where mods are placed |

## SMAPI options

Optional. When present, LSMM can auto-install SMAPI via GitHub releases.

```json
"smapi": {
  "executable": "StardewModdingAPI",
  "launch_script": "unix-launcher.sh",
  "github_repo": "Pathoschild/SMAPI",
  "asset_name": "installer.zip",
  "installer_subdir": "internal/linux",
  "install_dat": "install.dat"
}
```

## Full examples

### Bethesda game with script extender

```json
{
  "name": "Starfield",
  "steam_app_id": "1716740",
  "engine": "bethesda",
  "game_exe": "Starfield.exe",
  "install_subdir": "Starfield",
  "nexus_domain": "starfield",
  "script_extender": {
    "name": "SFSE",
    "loader_exe": "sfse_loader.exe",
    "plugins_dir": "Data/SFSE/Plugins"
  }
}
```

### Bethesda game without script extender (hypothetical)

```json
{
  "name": "Oblivion Remastered",
  "steam_app_id": "2623190",
  "engine": "bethesda",
  "game_exe": "OblivionRemastered.exe",
  "install_subdir": "Oblivion Remastered",
  "nexus_domain": "oblivionremastered"
}
```

### ModFolder game

```json
{
  "name": "7 Days to Die",
  "steam_app_id": "251570",
  "engine": "modfolder",
  "game_exe": "7DaysToDie.x86_64",
  "install_subdir": "7 Days To Die",
  "nexus_domain": "7daystodie",
  "modfolder": {
    "mods_dir": "Mods"
  }
}
```
