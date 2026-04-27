# CLI Reference

LSMM includes a command-line interface for scripting and power users.

```bash
python3 modlauncher.py [--game <profile>] <command> [args]
```

## Global flags

| Flag | Description |
|------|-------------|
| `--game <profile>` | Game profile to operate on (e.g. `starfield`, `skyrim_se`) |

## Commands

### `list`
List installed mods and current load order.
```bash
python3 modlauncher.py --game starfield list
```

### `install <archive> [name]`
Install a mod from an archive. Optional custom name overrides the archive filename.
```bash
python3 modlauncher.py --game starfield install ~/Downloads/SomeMod.zip
python3 modlauncher.py --game starfield install ~/Downloads/SomeMod.zip MyModName
```

### `uninstall <name>`
Remove a mod and restore any files it overwrote.
```bash
python3 modlauncher.py --game starfield uninstall MyModName
```

### `enable <name>` / `disable <name>`
Toggle a mod without removing it.
```bash
python3 modlauncher.py --game starfield enable MyModName
python3 modlauncher.py --game starfield disable MyModName
```

### `order`
Print the current load order.
```bash
python3 modlauncher.py --game starfield order
```

### `setup-se`
Generate the Proton wrapper script for the script extender. Run once per game.
```bash
python3 modlauncher.py --game starfield setup-se
```

### `check`
Verify all configured paths exist and are accessible.
```bash
python3 modlauncher.py --game starfield check
```

### `games`
List all available game profiles.
```bash
python3 modlauncher.py games
```
