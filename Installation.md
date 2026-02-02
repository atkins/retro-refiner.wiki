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
   ```bash
   curl -O https://raw.githubusercontent.com/atkins/retro-refiner/master/retro-refiner.py
   ```

2. (Optional) Install progress bar support:
   ```bash
   pip install tqdm
   ```

3. Run:
   ```bash
   python retro-refiner.py --help
   ```

### Method 2: Clone Repository

```bash
git clone https://github.com/atkins/retro-refiner.git
cd retro-refiner
pip install tqdm  # optional
python retro-refiner.py --help
```

### Method 3: Single Command

```bash
python -c "import urllib.request; urllib.request.urlretrieve('https://raw.githubusercontent.com/atkins/retro-refiner/master/retro-refiner.py', 'retro-refiner.py')"
```

## Dependencies

### Required
| Dependency | Purpose | Included |
|------------|---------|----------|
| Python 3.10+ | Runtime | No (install separately) |
| `argparse` | CLI parsing | Yes (stdlib) |
| `hashlib` | CRC32 checksums | Yes (stdlib) |
| `urllib` | Network requests | Yes (stdlib) |
| `zipfile` | ZIP file handling | Yes (stdlib) |
| `re` | Regex pattern matching | Yes (stdlib) |

### Optional
| Dependency | Purpose | Install |
|------------|---------|---------|
| `tqdm` | Progress bars | `pip install tqdm` |

Without `tqdm`, the script works normally but shows text-based progress instead of visual progress bars.

## Verifying Installation

Run the help command to verify everything works:

```bash
python retro-refiner.py --help
```

Expected output:
```
usage: retro-refiner.py [-h] [-s SOURCE] [-d DEST] ...

Retro-Refiner: Distill your ROM collection down to the essentials.
...
```

## Updating

### If cloned via git:
```bash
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

- Use `python3` command (macOS ships with Python 2 as `python`)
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

### "ModuleNotFoundError: No module named 'tqdm'"
Progress bars are optional. Either:
1. Install tqdm: `pip install tqdm`
2. Or ignore - the script works without it

### "Permission denied" when creating symlinks (Windows)
Either:
1. Run as Administrator
2. Enable Developer Mode in Windows Settings
3. Use `--hardlink` instead (same filesystem only)
4. Use default copy mode (no flag needed)

### SSL Certificate errors (network sources)
If you get SSL errors when using HTTPS sources:
```bash
pip install certifi
```
Or use `--no-verify` to skip SSL verification (not recommended).
