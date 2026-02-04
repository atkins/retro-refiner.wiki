# MAME & FinalBurn Neo Arcade ROM Filtering

Filter MAME and FinalBurn Neo ROM sets to keep only playable arcade games. Automatically excludes gambling, mahjong, quiz games, and non-working titles. Handles CHD files, parent/clone relationships, and category-based selection using catver.ini.

## Overview

Arcade filtering differs from console ROM filtering:
- Uses `catver.ini` for game categories
- Filters by playability (excludes gambling, quiz, etc.)
- Handles parent/clone relationships
- Supports CHD files for games requiring hard drive images

## Supported Systems

| System | Folder Names | DAT Source |
|--------|--------------|------------|
| MAME | `mame`, `arcade` | MAME XML |
| FinalBurn Neo | `fbneo`, `fba`, `finalburn` | FBNeo DAT |
| CPS1 | `cps1` | Via MAME |
| CPS2 | `cps2` | Via MAME |
| CPS3 | `cps3` | Via MAME |
| Naomi | `naomi` | Via MAME |

## Quick Start

### Basic Usage

```shell
# Preview MAME selection
python retro-refiner.py -s /path/to/roms --systems mame

# Process and copy
python retro-refiner.py -s /path/to/roms --systems mame --commit
```

### FinalBurn Neo

```shell
python retro-refiner.py -s /path/to/roms --systems fbneo --commit
```

### Both Together

```shell
python retro-refiner.py -s /path/to/roms --systems mame fbneo --commit
```

## Directory Structure

### Input Structure

```
roms/
├── mame/
│   ├── sf2.zip           # Street Fighter II
│   ├── sf2ce.zip         # SF2 Champion Edition (clone)
│   ├── mslug/            # Metal Slug (with CHD)
│   │   ├── mslug.zip
│   │   └── mslug.chd
│   └── ...
└── fbneo/
    ├── samsho.zip
    └── ...
```

### Output Structure

```
roms_refined/
├── mame/
│   ├── sf2.zip           # Best version selected
│   ├── mslug/
│   │   ├── mslug.zip
│   │   └── mslug.chd
│   └── _selection_log.txt
└── fbneo/
    └── ...
```

## Data Files

All data files are stored in `dat_files/`:

| File | Source | Purpose |
|------|--------|---------|
| `catver.ini` | Progetto Snaps | Game categories |
| `MAME 0.XXX (arcade).dat` | Progetto Snaps | MAME game metadata |
| `FBNeo_Arcade.dat` | FBNeo project | FBNeo metadata |

### Auto-Download

Data files are automatically downloaded on first run:

```
Downloading MAME data...
  catver.ini: ✓
  MAME 0.284 (arcade).dat: ✓
```

### Manual Download

If auto-download fails, download manually from:
- **catver.ini**: https://www.progettosnaps.net/catver/
- **MAME DAT**: https://www.progettosnaps.net/dats/

### Specify MAME Version

```shell
python retro-refiner.py --systems mame --mame-version 0.274
```

### Custom Data Directory

```shell
python retro-refiner.py --systems mame --dat-dir /path/to/data
```

## Category Filtering

### Included Categories

Games are included if they match these categories:

- **Fighters**: Ball & Paddle, Fighter, Platform, Beat 'em Up
- **Shooters**: Shooter, Run & Gun, Shoot 'em Up
- **Driving**: Driving, Racing
- **Sports**: Sports, Baseball, Basketball, Football, etc.
- **Puzzle**: Puzzle, Breakout
- **Action**: Climbing, Maze, Multiplay
- **Light Gun**: Shooter (Light Gun)
- **Mature**: Mature (unless `--no-adult`)

### Excluded Categories

Games are excluded if they match:

- **Gambling**: Casino, Slot Machine, Poker, Pachinko
- **Mahjong**: Mahjong (usually Japan-only with complex rules)
- **Quiz**: Quiz (usually Japanese trivia)
- **Rhythm**: Rhythm (DDR, etc. - requires special controllers)
- **Mechanical**: Electromechanical, Coin Pusher
- **Non-Games**: Board Game, Card Game, Medal Game
- **System**: BIOS, Device, Computer, Console

### Customizing Categories

Edit `MAME_INCLUDE_CATEGORIES` and `MAME_EXCLUDE_CATEGORIES` in `retro-refiner.py`:

```python
MAME_INCLUDE_CATEGORIES = {
    'Fighter',
    'Shooter',
    # Add categories here
}

MAME_EXCLUDE_CATEGORIES = {
    'Mahjong',
    'Quiz',
    # Add categories here
}
```

## Clone Selection

MAME ROMs have parent/clone relationships:
- **Parent**: Original or canonical version
- **Clone**: Regional variant or revision

### Selection Priority

When multiple versions exist:
1. USA version
2. World version
3. Europe version
4. Asia version
5. Japan version
6. Parent ROM (if no regional preference)

Example:
```
Street Fighter II:
  - sf2 (World)          → Selected ✓
  - sf2u (USA)           → Considered
  - sf2j (Japan)         → Skipped
  - sf2ua (USA, alt)     → Skipped
```

### All Clones Mode

To keep all playable clones (not just best version):
- Currently not supported
- May be added in future version

## CHD Files

Some MAME games require CHD (Compressed Hunks of Data) files for:
- Hard drive images
- CD-ROM images
- LaserDisc content

### CHD Structure

CHD files must be in subdirectories named after the ROM:
```
mame/
├── kinst/
│   ├── kinst.zip
│   └── kinst.chd
├── area51/
│   ├── area51.zip
│   └── area51.chd
└── ...
```

### Copying CHDs

CHDs are automatically copied alongside ROMs:
```shell
python retro-refiner.py --systems mame --commit
```

### Skip CHDs

To save space, skip CHD files:
```shell
python retro-refiner.py --systems mame --no-chd --commit
```

Note: Games requiring CHDs won't work without them.

## Adult/Mature Games

Mature-rated games (Mortal Kombat, etc.) are included by default.

### Exclude Adult Games

```shell
python retro-refiner.py --systems mame --no-adult --commit
```

This excludes:
- Games in "Mature" category
- Adult-themed games
- Excessively violent games (as categorized in catver.ini)

## Troubleshooting

### "No MAME data found"

```
Error: catver.ini not found
```

Solutions:
1. Let it auto-download: wait for first run to complete
2. Manual download from Progetto Snaps
3. Specify path: `--dat-dir /path/to/data`

### "ROM not found in DAT"

Some ROMs may not be in the DAT:
- Very new games
- Bootlegs/hacks
- Non-arcade content

These ROMs are skipped during MAME filtering.

### Missing CHD

```
Warning: CHD missing for kinst
```

The ROM exists but its CHD file is missing. The game won't work in MAME without it.

### Wrong MAME Version

```
Warning: ROM xyz not found (may be wrong MAME version)
```

ROM sets are version-specific. Ensure your ROMs match your MAME version:
```shell
python retro-refiner.py --systems mame --mame-version 0.274
```

## FinalBurn Neo Specifics

FBNeo uses the same category filtering as MAME but with its own DAT file.

### Differences from MAME

- Smaller game library (arcade-focused)
- Generally more compatible ROM sets
- Some games have different ROM names
- Uses `FBNeo_Arcade.dat` instead of MAME XML

### Shared catver.ini

Both MAME and FBNeo use the same `catver.ini` for categories. Most game names are compatible.

## Examples

### Full MAME Processing

```shell
# Preview
python retro-refiner.py -s /arcade/mame --systems mame

# Commit
python retro-refiner.py -s /arcade/mame --systems mame --commit
```

### MAME Without CHDs

```shell
python retro-refiner.py -s /arcade/mame --systems mame --no-chd --commit
```

### Family-Friendly Arcade

```shell
python retro-refiner.py -s /arcade --systems mame fbneo --no-adult --commit
```

### Specific MAME Version

```shell
python retro-refiner.py -s /arcade/mame --systems mame --mame-version 0.274 --commit
```

## Statistics

Typical results:

| Metric | MAME Full Set | After Filtering |
|--------|---------------|-----------------|
| Total ROMs | ~45,000 | ~8,000 |
| Playable games | ~8,000 | ~8,000 |
| Excluded (gambling) | ~5,000 | 0 |
| Excluded (mahjong) | ~3,000 | 0 |
| Excluded (BIOS/device) | ~2,000 | 0 |
