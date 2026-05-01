# Project Structure

```
linux-sfse-modlauncher/
├── modlauncher.py          # CLI entry point (delegates to lsmm.cli)
├── modlauncher-gui.py      # GUI entry point (delegates to lsmm.gui.app)
├── pyproject.toml          # Package config; registers `lsmm` and `lsmm-gui` entry points
├── lsmm/
│   ├── cli.py              # argparse CLI commands
│   ├── core/
│   │   ├── config.py       # Path resolver, Steam detection, managed-dir constants
│   │   ├── installer.py    # Archive extraction, structure detection, manifest, cache, backups
│   │   ├── plugins.py      # Plugins.txt read/write/reorder (Bethesda games)
│   │   ├── nexus.py        # Nexus Mods API: NXM parse, download, update check, collections
│   │   ├── net.py          # Thin urllib wrapper (timeouts, headers)
│   │   ├── profiles.py     # Named mod loadouts (save/restore per game)
│   │   ├── updater.py      # LSMM self-update check against GitHub releases
│   │   ├── utils.py        # load_engine(), available_games() helpers
│   │   └── version.py      # APP_VERSION constant
│   ├── engines/
│   │   ├── base.py         # Abstract BaseEngine with capability flags
│   │   ├── bethesda.py     # Starfield, Skyrim SE, Fallout 4 — Plugins.txt + Data/
│   │   ├── bepinex.py      # Planet Crafter, Craftopia — Unity + BepInEx DLLs
│   │   ├── modfolder.py    # Stardew Valley (SMAPI), 7 Days to Die — mods folder
│   │   └── rimworld.py     # RimWorld — ModsConfig.xml
│   ├── games/
│   │   ├── starfield.json
│   │   ├── skyrim_se.json
│   │   ├── fallout4.json
│   │   ├── planet_crafter.json
│   │   ├── craftopia.json
│   │   ├── rimworld.json
│   │   ├── stardew_valley.json
│   │   └── 7days_to_die.json
│   └── gui/
│       ├── app.py          # Application entry point (Adw.Application)
│       ├── window.py       # Main window, toolbar, game selection
│       ├── dialogs/        # Help, API key, update results, profile manager, …
│       ├── handlers/       # install, nxm, updates, profiles — async logic
│       └── widgets/        # ModRow, LoadOrderRow, SearchBar, …
└── tests/
    ├── test_plugins.py
    └── test_nexus.py
```

## Key concepts

**Engines** (`lsmm/engines/`) implement mod-installation logic for a class of games. `BaseEngine` defines the interface and capability flags (`has_load_order`, `has_script_extender`). Adding a game usually means writing a new JSON profile or a new engine subclass.

**Game profiles** (`lsmm/games/*.json`) map a slug (e.g. `starfield`) to its Steam App ID, install path, engine, and optional script extender config. User-defined profiles in `~/.config/linux-mod-manager/games/` take precedence over bundled ones. See [Game Profile Schema](Game-Profile-Schema).

**Installer** (`lsmm/core/installer.py`) handles archive extraction, structure normalization (detecting `Data/`, double-nested, bare-root, and single-wrapper layouts), manifest tracking, archive caching, and backup/restore.

**Plugins** (`lsmm/core/plugins.py`) reads and writes `Plugins.txt` for Bethesda games to manage load order.

**Nexus** (`lsmm/core/nexus.py`) handles NXM URL parsing, download-link resolution, MD5 verification, update checks, and collection imports.

For a step-by-step guide to adding support for a new game, see [Adding a New Game](Adding-a-New-Game).
