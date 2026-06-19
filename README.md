# Game Launcher

A Linux CLI tool that scans your system for installed games from **Steam**, **Lutris**, and **Heroic Games Launcher** and outputs them as JSON — with cover art, run commands, and metadata.

## Features

- **Steam** — Parses `appmanifest_*.acf` files and `shortcuts.vdf` (non-Steam shortcuts) from all Steam library folders, including Flatpak and multiple userdata directories.
- **Lutris** — Queries SQLite databases (`pga.db`, `lutris.db`) for installed games and reads YAML game configs.
- **Heroic** — Scans store caches (Legendary, GOG, Nile) and sideloaded apps for installed titles.
- **Cover Art** — Automatically detects local cover art and falls back to fetching from Steam CDN via the SteamPoacher proxy if cached.
- **Caching** — Writes results to `~/.cache/gamelauncher/games.json` and only rescans when game sources change.
- **JSON Output** — Clean, structured JSON suitable for piping into launcher UIs or scripts.

## Building

```bash
cc -o gamelauncher gamelauncher.c -lsqlite3 -lpthread
```

Requires `libsqlite3-dev` (or `sqlite3-devel`).

## Usage

```bash
./gamelauncher [options]
```

### Options

| Flag            | Description                              |
|-----------------|------------------------------------------|
| `--steam`       | Scan Steam games                         |
| `--lutris`      | Scan Lutris games                        |
| `--heroic`      | Scan Heroic Games Launcher games         |
| `--force`       | Ignore cache and rescan all sources      |
| `--no-lutris`   | Skip Lutris scanning                     |

If no flags are given, all sources are scanned.

### Example

```bash
./gamelauncher --steam --heroic
```

Output:

```json
[
  {
    "id": "730",
    "name": "Counter-Strike 2",
    "runner": "steam",
    "cover": "/home/user/.cache/gamelauncher/steam/730.jpg",
    "run_command": "xdg-open steam://rungameid/730"
  }
]
```

## Output Fields

| Field         | Description                              |
|---------------|------------------------------------------|
| `id`          | App ID (Steam appid, Lutris DB id, etc.) |
| `name`        | Game title                               |
| `runner`      | Source: `steam`, `lutris`, or `heroic`    |
| `cover`       | Path to local cover art file             |
| `run_command` | Shell command to launch the game         |

## Dependencies

- C99 compiler (gcc/clang)
- SQLite3 (`libsqlite3-dev`)
- `curl` or `wget` (for online cover art fallback)
- `xdg-open` (for launching games)

## License

MIT
