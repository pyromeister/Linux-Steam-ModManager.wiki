# Managed Directories

LSMM keeps all its state under `~/.local/share/linux-mod-manager/`:

```
~/.local/share/linux-mod-manager/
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

## Archive cache

When you install a mod, LSMM copies the archive to the cache. This means you can move or delete the original archive without affecting the tracked state. The cached copy is used if you ever need to reinstall.

## Backups

Before overwriting any file (vanilla or from another mod), LSMM backs up the original. On uninstall, all backed-up files are restored automatically — no leftover files.

## Clearing cache / backups

You can manually delete entries from `archives/` or `backups/` to free disk space. LSMM won't break — it just won't be able to restore from the deleted backup.
