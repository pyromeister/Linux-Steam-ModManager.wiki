# Adding a New Game

There are two ways to add a game: **user profile** (no code, no PR) or **bundled profile** (contribute to the repo).

---

## Option A — User profile (no installation change)

Drop a JSON file into `~/.config/linux-mod-manager/games/<slug>.json`.
LSMM picks it up on next launch. User profiles take precedence over bundled ones.

This is the recommended way to test a new game before opening a PR.

Full field reference: [Game Profile Schema](Game-Profile-Schema)

---

## Option B — Bundled profile (PR to the repo)

### 1. Create a game profile JSON

Add `lsmm/games/<yourgame>.json`. The Steam library root is auto-detected via `steam_app_id` — you only need to provide the folder name inside `steamapps/common/`.

```json
{
  "name": "Your Game",
  "steam_app_id": "123456",
  "engine": "bethesda",
  "game_exe": "YourGame.exe",
  "install_subdir": "YourGame",
  "nexus_domain": "yourgame"
}
```

See [Game Profile Schema](Game-Profile-Schema) for all fields including `script_extender`, `modfolder`, `smapi`, etc.

### 2. Pick or create an engine

If the game uses the same mod format as an existing engine, reuse it by setting `"engine"` accordingly:

| Engine | Use for |
|--------|---------|
| `bethesda` | Games with a `Data/` folder and `Plugins.txt` |
| `modfolder` | Games with a dedicated `Mods/` folder |
| `bepinex` | Unity games using BepInEx |
| `rimworld` | RimWorld (reads `ModsConfig.xml`) |

If no engine fits, create `lsmm/engines/<yourgame>.py`:

```python
from lsmm.engines.base import BaseEngine

class YourGameEngine(BaseEngine):
    has_load_order = False

    def install(self, archive_path, mod_name=None, **kwargs):
        ...

    def uninstall(self, mod_name):
        ...

    def list_mods(self):
        ...
```

### 3. Register the engine

In `lsmm/core/utils.py`, add your engine to `load_engine()`:

```python
def load_engine(game: str):
    profile = load_profile(game)
    profile["slug"] = game
    engine_name = profile["engine"]
    ...
    if engine_name == "yourgame":
        from lsmm.engines.yourgame import YourGameEngine
        return YourGameEngine(profile)
    raise ValueError(f"Engine '{engine_name}' not yet implemented")
```

### 4. Test

```bash
lsmm --game yourgame check
lsmm --game yourgame install ~/path/to/testmod.zip
lsmm --game yourgame list
lsmm --game yourgame uninstall testmod
```

### Opening a PR

- Test end-to-end: install, enable/disable, uninstall, and (if applicable) load order
- Open an issue first if adding a new engine (not just a JSON profile)
- Include the game name, Steam App ID, and a brief description of how mods are installed
