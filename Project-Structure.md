# Project Structure

```
linux-mod-manager/
├── modlauncher.py         # CLI entry point
├── modlauncher-gui.py     # GUI entry point (GTK4 + libadwaita)
├── engines/
│   ├── base.py            # Abstract BaseEngine with capability flags
│   └── bethesda.py        # Bethesda engine (Starfield, Skyrim, Fallout)
├── games/
│   ├── starfield.json     # Game profile
│   └── skyrim_se.json
└── src/
    ├── config.py          # Path resolver, Steam detection, managed dir constants
    ├── installer.py       # Archive extraction, structure detection, manifest, cache, backups
    ├── plugins.py         # Plugins.txt read/write/reorder
    └── gui/
        └── app.py         # GTK4 window, mod list, load order panel
```

## Key concepts

**Engines** (`engines/`) implement the mod-installation logic for a class of games. `BaseEngine` defines the interface and capability flags (e.g. `supports_load_order`). Adding support for a new game usually means either reusing an existing engine or writing a new one.

**Game profiles** (`games/*.json`) map a profile name (e.g. `starfield`) to its Steam App ID, install path pattern, data directory, and script extender info. They bind a game to an engine.

**Installer** (`src/installer.py`) handles archive extraction, structure normalization (detecting `Data/`, double-nested, bare-root layouts), manifest tracking, archive caching, and backup/restore.

**Plugins** (`src/plugins.py`) reads and writes `Plugins.txt` for Bethesda games to manage load order.

For a step-by-step guide to adding support for a new game, see [Adding a New Game](Adding-a-New-Game).
