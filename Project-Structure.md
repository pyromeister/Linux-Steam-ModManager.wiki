# Project Structure

```text
Linux-Steam-ModManager/
├── README.md
├── pyproject.toml                  # Package config; registers `lsmm` and `lsmm-gui`
├── modlauncher.py                  # Legacy CLI wrapper delegating to lsmm.cli
├── modlauncher-gui.py              # Legacy GUI wrapper delegating to lsmm.gui.app
├── install-nxm-handler.sh          # Source-install helper for x-scheme-handler/nxm
├── docs/
│   ├── QA.md
│   └── game-profile-schema.md
├── flatpak/
│   ├── README.md
│   ├── io.github.pyromeister.lsmm.yml
│   ├── io.github.pyromeister.lsmm.desktop
│   └── io.github.pyromeister.lsmm.metainfo.xml
├── lsmm/
│   ├── cli.py                      # argparse CLI commands
│   ├── core/
│   │   ├── config.py               # XDG paths, Steam root/library detection, overrides
│   │   ├── fomod.py                # FOMOD parser/installer support
│   │   ├── installer.py            # Archive extraction, staging, manifests, cache, backups
│   │   ├── loot.py                 # LOOT detection and sort invocation
│   │   ├── net.py                  # urllib helper with common headers/timeouts
│   │   ├── nexus.py                # NXM parsing/downloads, mod updates, collections
│   │   ├── plugins.py              # Bethesda Plugins.txt read/write/reorder
│   │   ├── profiles.py             # Named mod loadouts per game
│   │   ├── proton.py               # Proton / launch helper logic
│   │   ├── script_extender.py      # Script extender install/update helpers
│   │   ├── staging.py              # Install staging helpers
│   │   ├── updater.py              # LSMM self-update checks via GitHub releases
│   │   ├── utils.py                # available_games(), find_game_by_nexus_domain()
│   │   └── version.py              # APP_VERSION metadata
│   ├── engines/
│   │   ├── __init__.py             # Engine registry used by CLI/GUI loaders
│   │   ├── base.py                 # BaseEngine interface and capability flags
│   │   ├── bethesda.py             # Starfield, Skyrim SE, Fallout 4, Fallout NV
│   │   ├── bepinex.py              # Planet Crafter, Craftopia
│   │   ├── modfolder.py            # Stardew Valley, 7 Days to Die
│   │   └── rimworld.py             # RimWorld ModsConfig.xml handling
│   ├── games/
│   │   ├── 7days_to_die.json
│   │   ├── craftopia.json
│   │   ├── fallout4.json
│   │   ├── falloutnv.json
│   │   ├── planet_crafter.json
│   │   ├── rimworld.json
│   │   ├── skyrim_se.json
│   │   ├── stardew_valley.json
│   │   └── starfield.json
│   └── gui/
│       ├── app.py                  # Adw.Application and NXM command-line dispatch
│       ├── window.py               # Main window and navigation
│       ├── dialogs/                # API key, first-run, settings, FOMOD, conflicts, updates
│       ├── handlers/               # install, collection, games, load order, nxm, profiles, updates
│       └── widgets/                # ModRow and PluginRow widgets
└── tests/
    ├── gui/
    └── test_*.py
```

## Key concepts

**Engines** (`lsmm/engines/`) implement mod-installation logic for a class of games. `BaseEngine` defines the interface and capability flags such as `has_load_order` and `has_script_extender`. New engine classes are registered in `lsmm/engines/__init__.py`.

**Game profiles** (`lsmm/games/*.json`) map a slug, e.g. `starfield`, to its Steam App ID, install path, engine, Nexus domain, and optional script extender/SMAPI/BepInEx metadata. User-defined profiles in `~/.config/linux-mod-manager/games/` take precedence over bundled profiles.

**Installer/staging** (`lsmm/core/installer.py`, `lsmm/core/staging.py`) handles archive extraction, structure normalization, conflict detection, manifest tracking, archive caching, and backup/restore.

**Nexus** (`lsmm/core/nexus.py`) handles NXM URL parsing, download-link resolution, MD5 verification, update checks, and collection metadata imports.

**GUI handlers** (`lsmm/gui/handlers/`) keep long-running or feature-specific logic out of `window.py`: install/uninstall, NXM dispatch, collection import, load order, profiles, updates, and game switching.

For a step-by-step guide to adding support for a new game, see [Adding a New Game](Adding-a-New-Game).
