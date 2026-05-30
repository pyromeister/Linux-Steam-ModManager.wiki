# CLI Reference

LSMM includes a command-line interface for scripting and power users.

```bash
lsmm [--game <profile>] <command> [args]
# or from a source checkout without installing:
python3 modlauncher.py [--game <profile>] <command> [args]
```

## Global flags

| Flag | Default | Description |
|------|---------|-------------|
| `--game <profile>` | `starfield` | Game profile slug, e.g. `starfield`, `skyrim_se`, `falloutnv` |

## Commands

### `games`
List available game profiles. Bundled profiles are always shown; user profiles from `~/.config/linux-mod-manager/games/` are included when present.

```bash
lsmm games
```

### `check`
Verify configured paths for a game.

```bash
lsmm --game starfield check
```

### `list`
List installed mods and current load order when the engine supports load order.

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
Remove a mod and restore any files it overwrote where backups are available.

```bash
lsmm --game starfield uninstall MyModName
```

### `enable <name>` / `disable <name>`
Toggle a mod without removing it.

```bash
lsmm --game starfield enable MyModName
lsmm --game starfield disable MyModName
```

### `order [mod_name position]`
Show the current load order, or move a mod/plugin to a specific 0-based position.

```bash
lsmm --game starfield order
lsmm --game starfield order MyPlugin.esm 2
```

If the selected engine has no load-order support, LSMM prints a message and exits without changing anything.

### `setup-se`
Set up the script extender for games whose profile defines one.

```bash
lsmm --game starfield setup-se
```

### `setup-ini`
Create or update game INI files required for modding, e.g. loose-file loading for Bethesda games.

```bash
lsmm --game starfield setup-ini
```

## Common examples

```bash
lsmm games
lsmm --game skyrim_se check
lsmm --game falloutnv list
lsmm --game stardew_valley install ~/Downloads/SomeStardewMod.zip
```
