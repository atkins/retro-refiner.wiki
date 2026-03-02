# Examples: Myrient, Archive.org Downloads & Local Filtering

Practical examples for common Retro-Refiner use cases including downloading from Myrient and Archive.org, filtering local ROM collections, using symlinks, combining sources, and customizing output.

---

## TL;DR - One Command ROM Sets

Grab a refined ROM set from Myrient in one command. Combines the full No-Intro set with fan translations, picks the best English version of each game, and downloads only what you need.

### Game Boy Advance

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Advance/" -s "https://myrient.erista.me/files/T-En%20Collection/Nintendo%20-%20Game%20Boy%20Advance%20%5BT-En%5D%20Collection/" --commit
```

### NES

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Nintendo%20Entertainment%20System%20(Headered)/" -s "https://myrient.erista.me/files/T-En%20Collection/Nintendo%20-%20Famicom%20%5BT-En%5D%20Collection/" --commit
```

### SNES

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/" -s "https://myrient.erista.me/files/T-En%20Collection/Nintendo%20-%20Super%20Famicom%20%5BT-En%5D%20Collection/" --commit
```

### Game Boy

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy/" -s "https://myrient.erista.me/files/T-En%20Collection/Nintendo%20-%20Game%20Boy%20%5BT-En%5D%20Collection/" --commit
```

### Game Boy Color

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Color/" -s "https://myrient.erista.me/files/T-En%20Collection/Nintendo%20-%20Game%20Boy%20Color%20%5BT-En%5D%20Collection/" --commit
```

### Nintendo DS

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Nintendo%20DS%20(Decrypted)/" -s "https://myrient.erista.me/files/T-En%20Collection/Nintendo%20-%20Nintendo%20DS%20%5BT-En%5D%20Collection/" --commit
```

### Sega Genesis / Mega Drive

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Sega%20-%20Mega%20Drive%20-%20Genesis/" -s "https://myrient.erista.me/files/T-En%20Collection/Sega%20-%20Mega%20Drive%20%5BT-En%5D%20Collection/" --commit
```

### PlayStation

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/Redump/Sony%20-%20PlayStation/" -s "https://myrient.erista.me/files/T-En%20Collection/Sony%20-%20PlayStation%20%5BT-En%5D%20Collection/" --commit
```

### TeknoParrot (Modern Arcade)

```shell
python retro-refiner.py -s "https://myrient.erista.me/files/TeknoParrot/" --systems teknoparrot --commit
```

Filter by hardware platform:
```shell
python retro-refiner.py -s "https://myrient.erista.me/files/TeknoParrot/" --systems teknoparrot --tp-include-platforms "Sega Nu,Sega RingEdge,Taito Type X2" --commit
```

> **Tip:** Remove `--commit` to preview what will be selected without downloading anything.

---

## Table of Contents

- [Local ROM Collections](#local-rom-collections)
- [Using Symlinks: Full Archive + Refined Set](#using-symlinks-full-archive--refined-set-without-duplication)
- [Fetching from Myrient](#fetching-from-myrient)
- [Fetching from Archive.org](#fetching-from-archiveorg)
- [Combining Local and Remote Sources](#combining-local-and-remote-sources)
- [Filtering and Customization](#filtering-and-customization)
- [Output Options](#output-options)
- [Advanced Examples](#advanced-examples)

---

## Local ROM Collections

### Refine a single system folder

```shell
# Process a local NES ROM folder
python retro-refiner.py -s /path/to/roms/nes

# Dry run (default) - see what would be selected without copying
python retro-refiner.py -s /path/to/roms/snes

# Actually copy the refined set
python retro-refiner.py -s /path/to/roms/genesis --commit
```

### Refine an entire ROM collection with multiple systems

```shell
# Process all system subfolders (nes/, snes/, genesis/, etc.)
python retro-refiner.py -s /path/to/roms --commit

# Process only specific systems from a collection
python retro-refiner.py -s /path/to/roms --systems nes snes gba --commit
```

### Using Symlinks: Full Archive + Refined Set Without Duplication

One of the most powerful ways to use Retro-Refiner is with symbolic links (`--link`). This lets you maintain **both** a complete ROM archive and a curated playable set without duplicating any files.

**Why this matters:**

| Approach | Full Set | Refined Set | Total Disk Space |
|----------|----------|-------------|------------------|
| Copy files | 50 GB | 15 GB | **65 GB** |
| Symlinks | 50 GB | ~1 MB | **~50 GB** |

**Benefits of keeping a full archive:**

- **Preservation** - You have every regional variant, revision, and prototype
- **Future-proof** - If your preferences change, the originals are there
- **Verification** - Can re-verify against DAT files anytime
- **Completionist** - Some people just want the complete set archived

**Benefits of a refined symlink set:**

- **Clean library** - Only the best version of each game appears in your emulator
- **No wasted space** - Symlinks are just pointers (~100 bytes each)
- **Instant updates** - Re-run Retro-Refiner to update your refined set
- **Multiple views** - Create different refined sets (e.g., "USA only", "Japan RPGs", "multiplayer games")

**Example setup:**

```shell
# Your folder structure:
# /Games/
#   archive/          <- Full ROM sets (50+ GB)
#     nes/
#     snes/
#     genesis/
#   refined/          <- Symlinks to best ROMs (~1 MB)
#     nes/
#     snes/
#     genesis/

# Create the refined symlink set
python retro-refiner.py -s /Games/archive -d /Games/refined --link --commit

# Point your emulator at /Games/refined - clean and curated!
# Your full archive at /Games/archive stays untouched.
```

**Create multiple "views" of the same archive:**

```shell
# USA-only collection for your main setup
python retro-refiner.py -s /Games/archive -d /Games/usa-only --region-priority "USA" --link --commit

# Japan RPGs for a specific project
python retro-refiner.py -s /Games/archive/snes -d /Games/japan-rpgs --region-priority "Japan,USA" --include "*Fantasy*" --include "*Quest*" --include "*Saga*" --link --commit

# Kid-friendly collection
python retro-refiner.py -s /Games/archive -d /Games/kids --include "*Mario*" --include "*Kirby*" --include "*Yoshi*" --include "*Pokemon*" --link --commit
```

**Hard links vs symbolic links:**

```shell
# Symbolic links (--link)
# - Work across filesystems
# - Show as shortcuts in file browsers
# - Break if you move the source files
python retro-refiner.py -s /path/to/roms --link --commit

# Hard links (--hardlink)
# - Must be on the same filesystem
# - Appear as regular files
# - Survive if "original" is moved/deleted (both are equal references)
# - Some backup tools handle them better
python retro-refiner.py -s /path/to/roms --hardlink --commit
```

**Tip:** After creating a symlink set, you can safely delete and recreate it anytime. Your archive is the source of truth - the refined set is just a curated view into it.

### Specify a custom destination

```shell
# Output to a specific directory
python retro-refiner.py -s /path/to/roms -d /path/to/output --commit

# Output to a USB drive
python retro-refiner.py -s ~/ROMs -d /Volumes/RetroUSB/roms --commit
```

---

## Fetching from Myrient

[Myrient](https://myrient.erista.me/) hosts No-Intro and Redump ROM sets. Retro-Refiner can fetch directly from their servers.

### Fetch a single system (No-Intro)

```shell
# Vectrex (small set, good for testing)
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/GCE%20-%20Vectrex/" --commit

# NES
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Nintendo%20Entertainment%20System%20(Headered)/" --commit

# SNES
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Super%20Nintendo%20Entertainment%20System/" --commit

# Game Boy Advance
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Advance/" --commit

# Sega Genesis / Mega Drive
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Sega%20-%20Mega%20Drive%20-%20Genesis/" --commit
```

### Faster Downloads

For faster downloads, install aria2c and use `--parallel`:

```shell
# Install aria2c (recommended)
brew install aria2        # macOS
apt install aria2         # Linux

# Download with 8 parallel connections
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Advance/" --parallel 8 --commit
```

### Fetch CD-based systems (Redump)

```shell
# PlayStation (large files benefit from parallel connections)
python retro-refiner.py -s "https://myrient.erista.me/files/Redump/Sony%20-%20PlayStation/" --parallel 4 --commit

# Sega CD
python retro-refiner.py -s "https://myrient.erista.me/files/Redump/Sega%20-%20Mega-CD%20-%20Sega%20CD/" --commit

# Sega Saturn
python retro-refiner.py -s "https://myrient.erista.me/files/Redump/Sega%20-%20Saturn/" --commit

# TurboGrafx-CD
python retro-refiner.py -s "https://myrient.erista.me/files/Redump/NEC%20-%20PC%20Engine%20CD%20-%20TurboGrafx-CD/" --commit
```

---

## Fetching from Archive.org

[Archive.org](https://archive.org/) hosts various ROM collections. Use direct links to collection folders.

### Authentication Required

Archive.org requires authentication to download files. Get your S3-style credentials at:
https://archive.org/account/s3.php

**Using environment variables (recommended):**

```shell
# Set credentials (safer - no keys in shell history)
export IA_ACCESS_KEY=your_access_key
export IA_SECRET_KEY=your_secret_key

# Sega Saturn Redump collection
python retro-refiner.py -s "https://archive.org/download/sega_saturn/" --commit

# Or any other Archive.org collection
python retro-refiner.py -s "https://archive.org/download/your-collection-name/" --commit
```

**Using command line arguments:**

```shell
python retro-refiner.py -s "https://archive.org/download/sega_saturn/" --ia-access-key YOUR_ACCESS_KEY --ia-secret-key YOUR_SECRET_KEY --commit
```

> **Note:** Archive.org URLs vary by collection. Browse to find the download directory URL ending in `/`.

---

## Combining Local and Remote Sources

### Merge local ROMs with remote source

```shell
# Prefer local ROMs, fill gaps from remote
python retro-refiner.py -s /path/to/local/roms -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Nintendo%20Entertainment%20System%20(Headered)/" --prefer-source /path/to/local/roms --commit
```

### Combine multiple remote sources

```shell
# Fetch from multiple Myrient paths
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy/" -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Color/" --commit
```

### Update an existing collection with new releases

```shell
# Your existing refined set + remote source for updates
python retro-refiner.py -s /path/to/existing/refined -s "https://myrient.erista.me/files/No-Intro/Sega%20-%20Mega%20Drive%20-%20Genesis/" --prefer-source /path/to/existing/refined --commit
```

---

## Filtering and Customization

### Filter by game name patterns

```shell
# Only Mario games
python retro-refiner.py -s /path/to/roms --include "*Mario*" --commit

# Multiple franchises
python retro-refiner.py -s /path/to/roms --include "*Mario*" --include "*Zelda*" --include "*Metroid*" --commit

# Exclude specific games
python retro-refiner.py -s /path/to/roms --exclude "*Golf*" --exclude "*Tennis*" --commit

# Combine include and exclude
python retro-refiner.py -s /path/to/roms --include "*Mario*" --exclude "*Olympics*" --commit
```

### Filter by year

```shell
# Only games from 1985-1995
python retro-refiner.py -s /path/to/roms --year-from 1985 --year-to 1995 --commit

# Only games from 1990 onwards
python retro-refiner.py -s /path/to/roms --year-from 1990 --commit
```

### Region priority customization

```shell
# Prefer Japanese versions first
python retro-refiner.py -s /path/to/roms --region-priority "Japan,USA,Europe" --commit

# Europe first (for PAL collections)
python retro-refiner.py -s /path/to/roms --region-priority "Europe,USA,Japan" --commit

# Keep both USA and Japan versions
python retro-refiner.py -s /path/to/roms --keep-regions "USA,Japan" --commit
```

### Include/exclude special ROM types

```shell
# Include beta and prototype ROMs
python retro-refiner.py -s /path/to/roms --include-betas --commit

# Exclude prototypes (included by default)
python retro-refiner.py -s /path/to/roms --exclude-protos --commit

# Include unlicensed games
python retro-refiner.py -s /path/to/roms --include-unlicensed --commit
```

### Rating and budget constraints

```shell
# Top 50 rated games per system (uses LaunchBox ratings)
python retro-refiner.py -s /path/to/roms --top 50 --commit

# Top 10% of each system
python retro-refiner.py -s /path/to/roms --top 10% --commit

# Top 100 per system, include unrated games to fill slots
python retro-refiner.py -s /path/to/roms --top 100 --include-unrated --commit

# Fit the best-rated ROMs into a 10 GB budget
python retro-refiner.py -s /path/to/roms --size 10G --commit

# 500 MB for a small device
python retro-refiner.py -s /path/to/roms --size 500M --commit

# Cap at 500 ROMs total across all systems
python retro-refiner.py -s /path/to/roms --limit 500 --commit

# Combine: top 100 per system, fitting into 20 GB
python retro-refiner.py -s /path/to/roms --top 100 --size 20G --commit
```

---

## Output Options

### Generate playlists

```shell
# Generate M3U playlists for each system
python retro-refiner.py -s /path/to/roms --playlists --commit

# Generate EmulationStation gamelist.xml files
python retro-refiner.py -s /path/to/roms --gamelist --commit

# Generate RetroArch .lpl playlists
python retro-refiner.py -s /path/to/roms --retroarch-playlists /path/to/retroarch/playlists --commit

# All playlist types
python retro-refiner.py -s /path/to/roms --playlists --gamelist --commit
```

### Flat output (no system subfolders)

```shell
# All ROMs in one folder (useful for single-system devices)
python retro-refiner.py -s /path/to/roms/nes --flat --commit
```

---

## Advanced Examples

### Build a curated handheld collection

```shell
# Game Boy family for a handheld device
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy/" -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Color/" -s "https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Advance/" -d /Volumes/Handheld/roms --playlists --commit
```

### Build a "best of" collection

```shell
# Top Nintendo franchises only
python retro-refiner.py -s /path/to/full/collection --include "*Mario*" --include "*Zelda*" --include "*Metroid*" --include "*Pokemon*" --include "*Kirby*" --include "*Donkey Kong*" -d /path/to/best-of --playlists --gamelist --commit
```

### Retro-only collection (pre-2000)

```shell
python retro-refiner.py -s /path/to/roms --year-to 1999 --systems nes snes genesis tg16 -d /path/to/retro --commit
```

### MAME arcade filtering

```shell
# Filter MAME set by category
python retro-refiner.py -s /path/to/mame/roms --systems mame --genres "platformer,shooter,puzzle" --commit

# Exclude adult games
python retro-refiner.py -s /path/to/mame/roms --no-adult --commit

# Skip CHD files (save space)
python retro-refiner.py -s /path/to/mame/roms --no-chd --commit
```

### Verbose output for debugging

```shell
# See detailed filtering decisions
python retro-refiner.py -s /path/to/roms -v

# Verbose with network source
python retro-refiner.py -s "https://myrient.erista.me/files/No-Intro/GCE%20-%20Vectrex/" -v
```

### Using a config file

```shell
# Generate default config
python retro-refiner.py -s /path/to/roms  # Creates retro-refiner.yaml on first run

# Use a specific config
python retro-refiner.py --config /path/to/my-config.yaml --commit

# Config file example (retro-refiner.yaml):
# region_priority: "USA,Europe,Japan"
# include:
#   - "*Mario*"
#   - "*Zelda*"
# playlists: true
# gamelist: true
```

---

## Quick Reference

| Task | Command |
|------|---------|
| Dry run (preview) | `python retro-refiner.py -s SOURCE` |
| Actually copy files | `python retro-refiner.py -s SOURCE --commit` |
| Use symlinks | `python retro-refiner.py -s SOURCE --link --commit` |
| Custom destination | `python retro-refiner.py -s SOURCE -d DEST --commit` |
| Specific systems | `python retro-refiner.py -s SOURCE --systems nes snes --commit` |
| Filter by name | `python retro-refiner.py -s SOURCE --include "*Mario*" --commit` |
| Top rated games | `python retro-refiner.py -s SOURCE --top 50 --commit` |
| Size budget | `python retro-refiner.py -s SOURCE --size 10G --commit` |
| Limit ROM count | `python retro-refiner.py -s SOURCE --limit 500 --commit` |
| Generate playlists | `python retro-refiner.py -s SOURCE --playlists --commit` |
| Verbose output | `python retro-refiner.py -s SOURCE -v` |

---

See also:
- [[Quick-Start]] - Getting started guide
- [[Command-Line-Reference]] - Full list of options
- [[Configuration]] - Config file documentation
- [[Network-Sources]] - More on fetching from URLs
