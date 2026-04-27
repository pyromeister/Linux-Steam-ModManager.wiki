# Bethesda Engine Internals

This page explains how LSMM handles Bethesda games (Starfield, Skyrim SE, Fallout 4) on Linux.

## Why Proton complicates things

Bethesda games run via Proton — Steam's compatibility layer. The game executable is a Windows `.exe`, and Steam launches it through Proton automatically.

The script extender (SFSE, SKSE, F4SE) is *also* a Windows executable that must be launched *instead of* the game's own launcher — but still through Proton. Steam's launch options support a `%command%` substitution, but you can't just replace the executable path directly because Steam will try to detect and run it natively.

## The wrapper script approach

`setup-se` generates a small shell wrapper that Steam runs as a pre-launch command:

```bash
#!/bin/bash
exec "${@/Starfield.exe/sfse_loader.exe}"
```

This takes Steam's launch command (which contains `Starfield.exe`) and replaces the executable name with `sfse_loader.exe` before passing it to Proton. Proton then runs the script extender through the Windows compatibility layer exactly as it would run the base game.

After running `setup-se`, set Steam launch options to:

```
"/path/to/se_launch.sh" %command%
```

## Load order (`Plugins.txt`)

Bethesda games read `Plugins.txt` to determine which plugins to load and in what order. LSMM reads and writes this file directly via `src/plugins.py`. The format is one plugin filename per line; the order of lines is the load order.

## Linux case-sensitivity fix

Bethesda mod archives are packed on Windows, which is case-insensitive. Linux filesystems are case-sensitive. A mod that installs to `interface/` on Windows won't be found if the game expects `Interface/`. LSMM normalizes known directory names at install time:

- `interface/` → `Interface/`
- `sfse/plugins/` → `SFSE/Plugins/`

If you encounter a mod that doesn't work due to a casing mismatch not covered here, please [open an issue](https://github.com/pyromeister/Linux-Steam-ModManager/issues).
