# Adding a New Game

This guide walks through adding mod-management support for a new game.

## 1. Create a game profile JSON

Add `games/<yourgame>.json`. The Steam library root is auto-detected via the `steam_app_id` — you only need to provide the folder name inside `steamapps/common/`:

```json
{
  "name": "Your Game",
  "steam_app_id": "123456",
  "engine": "bethesda",
  "game_exe": "YourGame.exe",
  "install_subdir": "YourGame",
  "script_extender": {
    "name": "YGSE",
    "loader_exe": "ygse_loader.exe",
    "plugins_dir": "Data/YGSE/Plugins"
  }
}
```

Fields:
- `steam_app_id` — found on the game's Steam store page URL
- `install_subdir` — folder name under `steamapps/common/` (LSMM auto-detects which Steam library it lives in)
- `game_exe` — the game's main executable filename
- `engine` — which engine class handles this game (see below)
- `script_extender` — optional; omit entirely if the game has no script extender

## 2. Pick or create an engine

If the game uses the same mod format as an existing engine (e.g. Bethesda `Data/` structure), reuse it by setting `"engine": "bethesda"` in the profile.

If the game needs custom logic, create `engines/<yourgame>.py`:

```python
from engines.base import BaseEngine

class YourGameEngine(BaseEngine):
    supports_load_order = False

    def install(self, archive_path, mod_name):
        ...

    def uninstall(self, mod_name):
        ...
```

## 3. Register the engine

In `modlauncher.py` and `src/gui/app.py`, add your engine to `load_engine()`:

```python
def load_engine(profile):
    if profile["engine"] == "yourgame":
        from engines.yourgame import YourGameEngine
        return YourGameEngine(profile)
    ...
```

## 4. Test

```bash
python3 modlauncher.py --game yourgame check
python3 modlauncher.py --game yourgame install ~/path/to/testmod.zip
python3 modlauncher.py --game yourgame list
python3 modlauncher.py --game yourgame uninstall testmod
```

## Opening a PR

- Open an issue first if it's a new engine (not just a JSON profile)
- Include the game name, Steam App ID, and a brief description of the mod format
