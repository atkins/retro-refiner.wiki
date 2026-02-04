# Installation

## Requirements

### Python Version
- **Python 3.10 or higher** is required
- Check your version: `python --version` or `python3 --version`

### Operating Systems
Retro-Refiner is portable and works on:
- Windows 10/11
- macOS 10.15+
- Linux (any modern distribution)

## Installation Methods

### Method 1: Direct Download (Recommended)

1. Download `retro-refiner.py` from the [releases page](https://github.com/atkins/retro-refiner/releases) or directly:
   ```shell
   curl -O https://raw.githubusercontent.com/atkins/retro-refiner/master/retro-refiner.py
   ```

2. Run:
   ```shell
   python retro-refiner.py --help
   ```

### Method 2: Clone Repository

```shell
git clone https://github.com/atkins/retro-refiner.git
cd retro-refiner
python retro-refiner.py --help
```

### Method 3: Single Command

```shell
python -c "import urllib.request; urllib.request.urlretrieve('https://raw.githubusercontent.com/atkins/retro-refiner/master/retro-refiner.py', 'retro-refiner.py')"
```

## Dependencies

Retro-Refiner has **no external dependencies**—everything is built using Python standard library.

### Required
| Dependency | Purpose | Included |
|------------|---------|----------|
| Python 3.10+ | Runtime | No (install separately) |

### Optional (for faster downloads)
| Tool | Purpose | Install |
|------|---------|---------|
| `aria2c` | Parallel downloads with multi-connection | `brew install aria2` (macOS) / `apt install aria2` (Linux) |
| `curl` | Parallel downloads | Usually pre-installed |

Without these, the script uses Python's built-in urllib (slower but works everywhere).

## Verifying Installation

Run the help command to verify everything works:

```shell
python retro-refiner.py --help
```

Expected output:
```
usage: retro-refiner.py [-h] [-s SOURCE] [-d DEST] ...

Retro-Refiner - Refine your ROM collection down to the essentials
...
```

## Updating

### If cloned via git:
```shell
cd retro-refiner
git pull
```

### If downloaded directly:
Re-download the latest `retro-refiner.py` file.

## Platform-Specific Notes

### Windows

- Use `python` or `py` command
- Paths can use forward slashes (`/`) or backslashes (`\`)
- Symbolic links require Administrator privileges or Developer Mode
- Example: `python retro-refiner.py -s D:\Roms`

### macOS

- Use `python3` command (or `python` if Python 3 is your default)
- Install Python via Homebrew if needed: `brew install python`
- Symbolic links work without special permissions
- Example: `python3 retro-refiner.py -s ~/Roms`

### Linux

- Use `python3` or `python` depending on distro
- All features work without special permissions
- Example: `python3 retro-refiner.py -s /home/user/roms`

## Troubleshooting Installation

### "python: command not found"
- Windows: Install Python from [python.org](https://python.org) and check "Add to PATH"
- macOS: Use `python3` instead, or install via Homebrew: `brew install python`
- Linux: Install via package manager: `apt install python3` or `dnf install python3`

### "Permission denied" when creating symlinks (Windows)
Either:
1. Run as Administrator
2. Enable Developer Mode in Windows Settings
3. Use `--hardlink` instead (same filesystem only)
4. Use default copy mode (no flag needed)

### SSL Certificate errors (network sources)
If you get SSL errors when using HTTPS sources:
```shell
pip install certifi
```
Or use `--no-verify` to skip SSL verification (not recommended).
