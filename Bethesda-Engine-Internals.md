# Bethesda Engine Internals

This page explains how LSMM handles Bethesda games on Linux via Proton.

Bundled Bethesda profiles currently include Starfield, Skyrim Special Edition, Fallout 4, and Fallout: New Vegas.

## Why Proton complicates things

Bethesda games run via Proton, so the game executable is a Windows `.exe` launched through Steam's compatibility layer. Script extenders such as SFSE, SKSE, F4SE, and NVSE are also Windows executables and normally need to be launched instead of the base game executable, while still going through Proton.

## The wrapper script approach

`setup-se` generates `se_launch.sh` in the game root. The wrapper receives Steam's `%command%` and swaps the base executable for the configured script extender loader:

```bash
#!/bin/bash
exec "${@/Starfield.exe/sfse_loader.exe}"
```

After running `setup-se`, add the generated script to Steam launch options:

```text
"/path/to/se_launch.sh" %command%
```

The concrete loader is profile-driven:

| Game | Loader |
|------|--------|
| Starfield | `sfse_loader.exe` |
| Skyrim Special Edition | `skse64_loader.exe` |
| Fallout 4 | `f4se_loader.exe` |
| Fallout: New Vegas | `nvse_loader.exe` |

The GUI can also download/update supported script extenders when the profile contains GitHub release/tag metadata. Some script extenders still need manual download pages when upstream does not expose suitable binary release assets.

## Load order (`Plugins.txt`)

Bethesda games read `Plugins.txt` to determine which plugins to load and in what order. LSMM reads/writes this file through `lsmm/core/plugins.py` and the Bethesda engine.

Typical Proton path:

```text
<steam-library>/steamapps/compatdata/<app-id>/pfx/drive_c/users/steamuser/AppData/Local/<AppDataName>/Plugins.txt
```

Most profiles use the display name as `<AppDataName>`. Profiles can override it with `appdata_name`; Fallout: New Vegas uses `FalloutNV`.

## LOOT integration

When LOOT is installed and the selected game is in LSMM's LOOT mapping, LSMM can invoke LOOT to sort load order. Flatpak LOOT (`io.github.loot.loot`) is detected both from host LSMM and Flatpak LSMM contexts.

## Linux case-sensitivity fix

Bethesda mod archives are commonly packed on Windows, where paths are case-insensitive. Linux filesystems are case-sensitive, so `interface/` and `Interface/` are different directories. LSMM normalizes known directory names at install time, for example:

- `interface/` → `Interface/`
- `textures/` → `Textures/`
- `meshes/` → `Meshes/`
- `sfse/plugins/` → `SFSE/Plugins/`
- `skse/plugins/` → `SKSE/Plugins/`
- `f4se/plugins/` → `F4SE/Plugins/`

If you encounter a mod that does not work due to a casing mismatch not covered here, please [open an issue](https://github.com/pyromeister/Linux-Steam-ModManager/issues).
