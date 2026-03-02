# Command Line Reference

Complete reference for all command-line options.

## Synopsis

```
python retro-refiner.py [OPTIONS]
```

## Basic Options

### `-s, --source PATH`
Source ROM directory or URL. Can be specified multiple times for multiple sources.

```shell
# Single local source
python retro-refiner.py -s /path/to/roms

# Multiple sources
python retro-refiner.py -s /local/roms -s /external/roms

# Network source
python retro-refiner.py -s https://myserver.com/roms/

# Mixed sources
python retro-refiner.py -s /local/roms -s https://server.com/roms/
```

**Default:** Current directory

### `-d, --dest PATH`
Destination directory for selected ROMs.

```shell
python retro-refiner.py -s /roms -d /output
```

**Default:** `<source>_refined` in parent directory

### `-y, --systems SYSTEM [SYSTEM ...]`
Process only specified systems. Use `--list-systems` to see all options.

```shell
python retro-refiner.py --systems nes snes genesis gba
```

**Default:** Auto-detect all systems

### `-a, --auto-detect`
Detect systems from file extensions instead of folder names. Useful for flat directories.

```shell
python retro-refiner.py -s /mixed-roms --auto-detect
```

### `-c, --commit`
Actually perform file operations. Without this flag, the script runs in dry-run mode.

```shell
# Dry run (preview only)
python retro-refiner.py -s /roms

# Actually copy files
python retro-refiner.py -s /roms --commit
```

**Default:** Dry run (no files touched)

### `-v, --verbose`
Show detailed output including filtering decisions and selection reasoning.

```shell
python retro-refiner.py -s /roms --verbose
```

### `--config PATH`
Use specified configuration file.

```shell
python retro-refiner.py --config /path/to/config.yaml
```

**Default:** `retro-refiner.yaml` in current or source directory

### `--list-systems`
Display all supported systems with extensions and folder aliases, then exit.

```shell
python retro-refiner.py --list-systems
```

---

## File Operation Options

### `--link`
Create symbolic links instead of copying files. Saves disk space but requires source to remain accessible.

```shell
python retro-refiner.py -s /roms --link --commit
```

**Note:** On Windows, requires Administrator privileges or Developer Mode.

### `--hardlink`
Create hard links instead of copying. Files must be on the same filesystem.

```shell
python retro-refiner.py -s /roms --hardlink --commit
```

### `--move`
Move files instead of copying. **Destructive** - removes files from source.

```shell
python retro-refiner.py -s /roms --move --commit
```

**Warning:** Use with caution. Original files will be deleted.

### `--flat`
Output all ROMs to a single folder without system subfolders.

```shell
python retro-refiner.py -s /roms --flat --commit
```

Output:
```
output/
├── Contra (USA).zip         # NES
├── Sonic (USA).zip          # Genesis
└── Chrono Trigger (USA).zip # SNES
```

---

## Language Priority Options

Language is determined by region: USA/Europe = English, Japan = Japanese, etc.

### `--region-priority REGIONS`
Set language priority via region order. Comma-separated list.

```shell
# English first (default behavior)
python retro-refiner.py --region-priority "USA,Europe,World,Japan"

# Japanese first (for collectors/language learners)
python retro-refiner.py --region-priority "Japan,USA,World,Europe"
```

**Default:** `USA,World,Europe,Australia,England,Spain,France,Germany,Italy,Netherlands,Sweden,Asia,Japan,Korea,China,Taiwan,Brazil`

### `--keep-regions REGIONS`
Keep multiple language versions (one ROM per listed region). Comma-separated.

```shell
# Keep both English (USA) and Japanese versions
python retro-refiner.py --keep-regions "USA,Japan"
```

---

## Filtering Options

### `--include PATTERN [PATTERN ...]`
Include only ROMs matching glob patterns. Multiple patterns act as OR.

```shell
# Mario games only
python retro-refiner.py --include "*Mario*"

# Mario and Zelda
python retro-refiner.py --include "*Mario*" --include "*Zelda*"

# Pattern with wildcards
python retro-refiner.py --include "*Mega Man*" --include "*Rockman*"
```

### `--exclude PATTERN [PATTERN ...]`
Exclude ROMs matching glob patterns. Applied after include filter.

```shell
# Exclude betas and demos
python retro-refiner.py --exclude "*Beta*" --exclude "*Demo*"
```

### `--exclude-protos`
Exclude prototype ROMs (included by default).

```shell
python retro-refiner.py --exclude-protos
```

### `--include-betas`
Include beta ROMs (normally excluded).

```shell
python retro-refiner.py --include-betas
```

### `--include-unlicensed`
Include unlicensed/pirate ROMs (normally excluded).

```shell
python retro-refiner.py --include-unlicensed
```

### `--year-from YEAR`
Include only ROMs from this year or later.

```shell
python retro-refiner.py --year-from 1990
```

### `--year-to YEAR`
Include only ROMs up to this year.

```shell
python retro-refiner.py --year-to 1999
```

---

## Rating & Budget Options

### `--top N`
Keep only the top N highest-rated games per system, using LaunchBox ratings. Can be an absolute number or a percentage.

```shell
# Top 50 rated games per system
python retro-refiner.py --top 50

# Top 10% of each system
python retro-refiner.py --top 10%
```

Rating data is automatically downloaded from LaunchBox on first use.

### `--include-unrated`
When using `--top`, include unrated games after the rated ones (filling remaining slots).

```shell
python retro-refiner.py --top 50 --include-unrated
```

**Default:** Unrated games are excluded when using `--top`

### `--limit N`
Maximum total number of ROMs to select across all systems. Systems are processed alphabetically; once the limit is reached, remaining systems are skipped.

```shell
# Select at most 500 ROMs total
python retro-refiner.py --limit 500
```

### `--size SIZE`
Maximum total size budget across all systems (e.g., `10G`, `500M`, `1.5T`). ROMs are prioritized by LaunchBox rating — the highest-rated games that fit within the budget are selected. Accepts common suffixes: `K`, `M`, `G`, `T` (binary units, e.g., `1G` = 1,073,741,824 bytes).

```shell
# Fit into 10 GB
python retro-refiner.py --size 10G

# Fit into 500 MB (e.g., for a handheld with limited storage)
python retro-refiner.py --size 500M

# Combine with --top for rated + size-limited collection
python retro-refiner.py --top 100 --size 20G
```

Rating data is automatically downloaded for `--size` to prioritize higher-rated games. If ratings are unavailable, items are kept in their default order.

---

## Multi-Source Options

### `-s` (multiple)
Specify multiple sources to merge.

```shell
python retro-refiner.py -s /primary/roms -s /secondary/roms -s /external/roms
```

### `--prefer-source PATH`
When the same ROM exists in multiple sources, prefer this source.

```shell
python retro-refiner.py -s /verified/roms -s /other/roms --prefer-source /verified/roms
```

---

## Scanning Options

### `-r, --recursive`
Enable recursive scanning of subdirectories. Required for sources with nested system folders.

```shell
# Scan all systems from FinalBurn Neo
python retro-refiner.py -s "https://myrient.erista.me/files/FinalBurn%20Neo/" -r --commit

# Scan Myrient No-Intro (multiple system folders)
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/" -r --systems nes snes --commit
```

**Default:** Non-recursive (scans only the specified directory)

### `--max-depth N`
Maximum subdirectory depth when using recursive scanning.

```shell
# Limit recursion to 2 levels deep
python retro-refiner.py -s https://server.com/roms/ -r --max-depth 2 --commit
```

**Default:** 3

### `--scan-workers N`
Number of parallel workers for scanning network directories. Higher values speed up scanning of sources with many subdirectories.

```shell
# Use 32 workers for faster scanning
python retro-refiner.py -s "https://myrient.erista.me/files/MAME/CHDs%20(merged)/" --scan-workers 32
```

**Default:** 16

---

## Network Options

### `--cache-dir PATH`
Directory for caching downloaded files from network sources.

```shell
python retro-refiner.py -s https://server.com/roms/ --cache-dir /data/cache
```

**Default:** `<source>/cache/`

### `-p, --parallel N`
Number of parallel downloads (default: 4). Also sets connections per file when using aria2c.

```shell
# 8 parallel downloads
python retro-refiner.py -s https://server.com/roms/ --parallel 8 --commit
```

**Default:** 4

**Note:** For best performance, install aria2c (`brew install aria2` on macOS, `apt install aria2` on Linux).

### `--ia-access-key KEY`
Internet Archive S3 access key for downloading from archive.org. Can also be set via `IA_ACCESS_KEY` environment variable.

```shell
python retro-refiner.py -s "https://archive.org/download/collection/" --ia-access-key YOUR_KEY --ia-secret-key YOUR_SECRET --commit
```

### `--ia-secret-key KEY`
Internet Archive S3 secret key for downloading from archive.org. Can also be set via `IA_SECRET_KEY` environment variable.

```shell
# Using environment variables (recommended - safer)
export IA_ACCESS_KEY=your_access_key
export IA_SECRET_KEY=your_secret_key
python retro-refiner.py -s "https://archive.org/download/collection/" --commit
```

Get credentials at: https://archive.org/account/s3.php

---

## DAT Options

### `--no-verify`
Skip ROM checksum verification against DAT files. CRC is normally calculated only for selected ROMs (not all) and cached in `_crc_cache.json` for fast re-runs.

```shell
python retro-refiner.py --no-verify
```

### `--no-dat`
Use filename parsing instead of DAT metadata. Faster but less accurate region detection.

```shell
python retro-refiner.py --no-dat
```

### `--dat-dir PATH`
Custom directory for DAT files.

```shell
python retro-refiner.py --dat-dir /path/to/dats
```

**Default:** `dat_files/` in source directory

### `--update-dats`
Delete and re-download all DAT files, then exit.

```shell
python retro-refiner.py --update-dats
```

### `--clean`
Delete cache, DAT files, CRC caches, logs, playlists, and other generated data, then exit.

```shell
python retro-refiner.py --clean
```

Removes:
- `dat_files/` directory (downloaded DAT files)
- `cache/` directory (downloaded ROM cache)
- `_selection_log.txt` files
- `_verification_report.txt` files
- `_crc_cache.json` files (persistent CRC cache)
- `gamelist.xml` files
- `.m3u` and `.lpl` playlists

---

## MAME/Arcade Options

### `--mame-version VERSION`
MAME version for auto-downloading data files.

```shell
python retro-refiner.py --systems mame --mame-version 0.274
```

**Default:** Latest available

### `--no-chd`
Skip copying CHD files for MAME. Saves significant space.

```shell
python retro-refiner.py --systems mame --no-chd
```

### `--no-adult`
Exclude adult/mature MAME games.

```shell
python retro-refiner.py --systems mame --no-adult
```

---

## TeknoParrot Options

### `--tp-include-platforms PLATFORMS`
Only include TeknoParrot games from specified hardware platforms. Comma-separated list.

```shell
# Only Sega platforms
python retro-refiner.py --systems teknoparrot --tp-include-platforms "Sega Nu,Sega RingEdge"

# Only Taito Type X series
python retro-refiner.py --systems teknoparrot --tp-include-platforms "Taito Type X,Taito Type X2,Taito Type X3"
```

### `--tp-exclude-platforms PLATFORMS`
Exclude TeknoParrot games from specified hardware platforms. Comma-separated list.

```shell
# Exclude Windows PC games
python retro-refiner.py --systems teknoparrot --tp-exclude-platforms "Windows PC"
```

### `--tp-all-versions`
Keep all versions of TeknoParrot games instead of selecting only the latest.

```shell
# Keep all versions (Ver.1, Ver.2, etc.)
python retro-refiner.py --systems teknoparrot --tp-all-versions --commit
```

**Default:** Latest version only (deduplicates Ver.1/Ver.2 games)

See [TeknoParrot](TeknoParrot) for more details on platform filtering and version deduplication.

---

## Export Options

### `--playlists`
Generate M3U playlists for each system.

```shell
python retro-refiner.py --playlists --commit
```

### `--gamelist`
Generate EmulationStation `gamelist.xml` files.

```shell
python retro-refiner.py --gamelist --commit
```

### `--retroarch-playlists PATH`
Generate RetroArch `.lpl` playlists to specified directory.

```shell
python retro-refiner.py --retroarch-playlists /path/to/retroarch/playlists --commit
```

---

## Examples

### Basic usage
```shell
# Preview
python retro-refiner.py -s /roms

# Commit
python retro-refiner.py -s /roms --commit
```

### Fast processing
```shell
# Skip all verification (fastest)
python retro-refiner.py -s /roms --no-verify --no-dat --commit

# Re-runs are fast automatically (CRC results cached in _crc_cache.json)
python retro-refiner.py -s /roms --commit
```

### Network source
```shell
python retro-refiner.py -s https://server.com/roms/ --commit
```

### Specific games
```shell
python retro-refiner.py -s /roms --include "*Mario*" --include "*Zelda*" --commit
```

### Retro collection
```shell
python retro-refiner.py -s /roms --year-to 1999 --playlists --commit
```

### Space-saving
```shell
python retro-refiner.py -s /roms --link --commit
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Error (check output) |
| 130 | Interrupted (Ctrl+C) |
