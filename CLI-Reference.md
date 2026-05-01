# CLI Reference

LSMM includes a command-line interface for scripting and power users.

```bash
lsmm [--game <profile>] <command> [args]
# or without installing:
python3 modlauncher.py [--game <profile>] <command> [args]
```

## Global flags

| Flag | Default | Description |
|------|---------|-------------|
| `--game <profile>` | `starfield` | Game profile slug (e.g. `starfield`, `skyrim_se`) |

## Commands

### `list`
List installed mods and current load order.
```bash
lsmm --game starfield list
```

### `install <archive> [name]`
Install a mod from an archive. Optional custom name overrides the archive filename.
```bash
lsmm --game starfield install ~/Downloads/SomeMod.zip
lsmm --game starfield install ~/Downloads/SomeMod.zip MyModName
```

### `uninstall <name>`
Remove a mod and restore any files it overwrote.
```bash
lsmm --game starfield uninstall MyModName
```

### `enable <name>` / `disable <name>`
Toggle a mod without removing it.
```bash
lsmm --game starfield enable MyModName
lsmm --game starfield disable MyModName
```

### `order`
Show the current load order, or move a mod to a specific position (0-based).
```bash
lsmm --game starfield order
lsmm --game starfield order MyPlugin.esm 2
```

### `setup-se`
Generate the Proton wrapper script for the script extender. Run once per game.
```bash
lsmm --game starfield setup-se
```

### `setup-ini`
Create or update game INI files required for modding (e.g. enables loose-file loading for Bethesda games).
```bash
lsmm --game starfield setup-ini
```

### `check`
Verify all configured paths exist and are accessible.
```bash
lsmm --game starfield check
```

### `games`
List all available game profiles (bundled + user-defined).
```bash
lsmm games
```
