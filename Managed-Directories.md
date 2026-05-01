# Managed Directories

LSMM follows XDG conventions and spreads state across three locations.

## Config — `~/.config/linux-mod-manager/`

```
~/.config/linux-mod-manager/
├── config.json             ← Steam root path, Nexus API key
└── games/                  ← user-defined game profiles (optional)
    └── mygame.json
```

`config.json` is written automatically when you choose a Steam root or enter a Nexus API key in the GUI.

The `games/` subdirectory is checked first when loading a profile — drop a JSON file there to add a new game or override a bundled one. See [Game Profile Schema](Game-Profile-Schema).

## Data — `~/.local/share/linux-mod-manager/`

```
~/.local/share/linux-mod-manager/
├── installed_mods.json     ← manifest of all installed mods and their files
├── archives/
│   └── <game>/             ← cached copy of every installed archive
│       ├── SomeMod.zip
│       └── AnotherMod.7z
└── backups/
    └── <game>/
        └── <mod>/          ← files overwritten by this mod, restored on uninstall
            └── Data/
                └── Interface/
                    └── somefile.swf
```

### Archive cache

When you install a mod, LSMM copies the archive to the cache. You can move or delete the original without affecting the tracked state. The cached copy is used if you ever reinstall.

### Backups

Before overwriting any file (vanilla or from another mod), LSMM backs up the original. On uninstall, all backed-up files are restored automatically — no leftover files.

### Clearing cache / backups

Delete entries from `archives/` or `backups/` to free disk space. LSMM won't break — it just won't be able to restore deleted backups.

## State — `~/.local/state/linux-mod-manager/`

```
~/.local/state/linux-mod-manager/
├── lsmm.log                ← debug/info log (rotated on startup)
└── update_check.json       ← timestamp of last LSMM self-update check (24 h debounce)
```
