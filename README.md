# appimage-extractor

Extract AppImages cleanly without polluting your working directory, while setting up both terminal/`dmenu` commands and desktop entries.

## Features

- **Clean isolated extraction**: Extracts inside a temporary directory and cleans up automatically — never leaves `squashfs-root` behind in your current directory.
- **Flattened install layout**: Stores files directly under `/opt/appimages/<app-name>/` (no extra `squashfs-root` subdirectory).
- **Safe atomic updates**: When updating an existing app, extracts first and swaps atomically (prompts before replacing unless `--force` is passed).
- **WM & DE integration**:
  - Creates an executable launcher in `~/.local/bin/<app-name>` (`exec ... "$@"`) so terminals and `dmenu` can run it directly.
  - Installs a `.desktop` entry in `~/.local/share/applications/<app-name>.desktop` with resolved `Exec` and `Icon` paths.
- **Smart naming with override**: Strips `.AppImage` and trailing version/architecture tags, lowercases by default, and supports manual overrides.
- **Source prompt**: Prompts whether to keep or delete the original `.AppImage` after a successful install.

## Installation

1. Clone the repository and make the script executable:

```bash
git clone https://github.com/3c6c/appimage-extractor.git
cd appimage-extractor
chmod +x appimage-extractor
```

2. Symlink it into `~/.local/bin` (make sure `~/.local/bin` is in your `$PATH`):

```bash
mkdir -p ~/.local/bin
ln -s "$(pwd)/appimage-extractor" ~/.local/bin/appimage-extractor
```

3. Ensure `/opt/appimages` exists and is writable by your user (or override the path using `--dir` / `APPIMAGE_DIR`):

```bash
sudo mkdir -p /opt/appimages
sudo chown "$USER:$USER" /opt/appimages
```

## Usage

```bash
appimage-extractor [OPTIONS] <appimage-path> [app-name]
```

### Examples

```bash
# Auto-detect name (e.g. Obsidian-1.12.7.AppImage -> obsidian)
appimage-extractor ~/Downloads/Obsidian-1.12.7.AppImage

# Override the command/app name
appimage-extractor ~/Downloads/MyTool-v2.0-x86_64.AppImage mytool
appimage-extractor -n mytool ~/Downloads/MyTool-v2.0-x86_64.AppImage

# Update an existing app and delete the downloaded AppImage without prompting
appimage-extractor -f -d ~/Downloads/Obsidian-1.12.8.AppImage

# Install into a custom directory
appimage-extractor --dir ~/Applications ~/Downloads/SomeApp.AppImage
```

### Options

| Flag | Description |
| --- | --- |
| `-n, --name <name>` | Override the detected application/command name |
| `--dir <path>` | Override the base install directory (default: `/opt/appimages`) |
| `-f, --force` | Overwrite an existing installation without prompting |
| `-d, --delete` | Delete the original AppImage after extraction |
| `-k, --keep` | Keep the original AppImage after extraction |
| `-h, --help` | Show help message |

### Environment Variables

- `APPIMAGE_DIR` — Base extraction directory (default: `/opt/appimages`)
- `BIN_DIR` — Directory for executable command launchers (default: `~/.local/bin`)
- `DESKTOP_DIR` — Directory for `.desktop` files (default: `~/.local/share/applications`)
