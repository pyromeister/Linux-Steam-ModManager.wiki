# Managed Directories

LSMM follows XDG-style locations for config, data/cache, and logs/state.

## Config — `~/.config/linux-mod-manager/`

```text
~/.config/linux-mod-manager/
├── config.json             ← Steam root, Nexus API key, update preferences, path overrides
└── games/                  ← user-defined game profiles (optional)
    └── mygame.json
```

`config.json` is written automatically when you choose a Steam root, enter a Nexus API key, configure path overrides, or change update-check settings in the GUI. It is written with mode `0600` because it may contain a Nexus API key.

The `games/` subdirectory is checked before bundled profiles, so you can add a new game or override an existing profile without changing the installation. See [Game Profile Schema](Game-Profile-Schema).

## Data/cache — `~/.local/share/linux-mod-manager/`

```text
~/.local/share/linux-mod-manager/
├── installed_mods.json     ← manifest of installed mods and tracked files
├── archives/
│   └── <game>/             ← cached copy of installed archives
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

When you install a mod, LSMM copies the archive to the cache. You can move or delete the original without affecting tracked state. The cached copy can be used by reinstall/update flows.

### Backups

Before overwriting any file, LSMM backs up the original. On uninstall, backed-up files are restored automatically where possible.

### Clearing cache / backups

You can delete entries from `archives/` to free disk space. Deleting `backups/` is riskier: LSMM will still know about installed files, but it may not be able to restore overwritten files if a mod is removed.

## Staging — `~/.local/share/lsmm/staging/`

```text
~/.local/share/lsmm/staging/
└── <temporary install workdirs>
```

Install flows use staging space before files are copied into a game directory. This keeps archive extraction and structure detection separate from the live game tree.

## State/logs — `~/.local/state/linux-mod-manager/`

```text
~/.local/state/linux-mod-manager/
├── lsmm.log                ← rotating debug/info log
└── update_check.json       ← timestamp/version cache for LSMM self-update checks
```

The log is rotated at about 2 MB with three backups.
