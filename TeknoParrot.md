# TeknoParrot Arcade ROM Filtering

Filter TeknoParrot ROM sets to get the latest version of each modern arcade game. Supports hardware platform filtering and automatic version deduplication.

## Overview

TeknoParrot ROMs differ from traditional MAME/FBNeo sets:
- Uses version-based deduplication (keeps latest Ver.2 over Ver.1)
- Filters by hardware platform (Sega Nu, Taito Type X, etc.)
- ROM filenames include version, date, and platform information
- All ROMs are tagged with `[TP]` suffix

## ROM Naming Format

TeknoParrot ROMs follow this naming convention:
```
Game Title (Version) (Date) [Hardware Platform] [TP].zip
```

Examples:
- `BlazBlue Central Fiction (1.30.01) (2016-12-09) [Taito NESiCAxLive] [TP].zip`
- `Initial D Arcade Stage Zero Ver.2 (2.30.00) (Rev.6 +B) (2017) [Sega Nu] [TP].zip`
- `Tekken 7 Fated Retribution (Export) (2.00.00) [Namco System ES3] [TP].zip`

## Quick Start

### Basic Usage

```shell
# Preview TeknoParrot selection
python retro-refiner.py -s /path/to/roms --systems teknoparrot

# Process and copy
python retro-refiner.py -s /path/to/roms --systems teknoparrot --commit
```

### From Myrient

```shell
# Download all TeknoParrot games (latest version of each)
python retro-refiner.py \
  -s "https://myrient.erista.me/files/TeknoParrot/" \
  --systems teknoparrot --commit
```

## Version Deduplication

By default, Retro-Refiner selects the **latest version** of each game:

| Available Versions | Selected |
|-------------------|----------|
| Initial D Zero (1.00.00) | |
| Initial D Zero (1.50.00) | |
| Initial D Zero Ver.2 (2.30.00) | **Selected** |

### Keep All Versions

To keep all versions instead of just the latest:

```shell
python retro-refiner.py -s /path/to/roms --systems teknoparrot --tp-all-versions --commit
```

## Platform Filtering

### Include Specific Platforms

Only include games from certain hardware platforms:

```shell
# Only Sega platforms
python retro-refiner.py -s /path/to/roms --systems teknoparrot \
  --tp-include-platforms "Sega Nu,Sega RingEdge,Sega RingEdge 2" --commit

# Only Taito Type X series
python retro-refiner.py -s /path/to/roms --systems teknoparrot \
  --tp-include-platforms "Taito Type X,Taito Type X2,Taito Type X3" --commit
```

### Exclude Specific Platforms

Exclude games from certain platforms:

```shell
# Exclude Windows PC games
python retro-refiner.py -s /path/to/roms --systems teknoparrot \
  --tp-exclude-platforms "Windows PC" --commit
```

### Supported Hardware Platforms

| Manufacturer | Platforms |
|--------------|-----------|
| **Sega** | Lindbergh, RingEdge, RingEdge 2, RingWide, Nu, Nu 1.1, Nu 2, ALLS, ALLS UX |
| **Taito** | Type X, Type X2, Type X3, Type X4, NESiCAxLive, NESiCAxLive 2 |
| **Namco** | System 246, System 256, System 357, System ES1, System ES3 |
| **Other** | Examu eX-BOARD, Raw Thrills PC, IGS PGM2, Konami PC, Windows PC |

## Command Line Options

| Option | Description |
|--------|-------------|
| `--tp-include-platforms` | Only include games from these platforms (comma-separated) |
| `--tp-exclude-platforms` | Exclude games from these platforms (comma-separated) |
| `--tp-all-versions` | Keep all versions instead of selecting latest only |

## Configuration File

Add TeknoParrot options to your `retro-refiner.yaml`:

```yaml
systems:
  - teknoparrot

# Platform filtering
tp_include_platforms: "Sega Nu,Sega RingEdge,Taito Type X2"
tp_exclude_platforms: "Windows PC"

# Version handling
tp_all_versions: false  # Keep only latest version (default)
```

## DAT File

TeknoParrot DAT file is automatically downloaded from GitHub on first run:
- Source: https://github.com/Eggmansworld/Datfiles/releases/tag/teknoparrot
- Stored in: `dat_files/teknoparrot.dat`

The DAT file provides improved game metadata when available.

## Directory Structure

### Input Structure

```
roms/
└── teknoparrot/
    ├── BlazBlue Central Fiction (1.30.01) (2016-12-09) [Taito NESiCAxLive] [TP].zip
    ├── Initial D Arcade Stage Zero (1.00.00) (2016) [Sega Nu] [TP].zip
    ├── Initial D Arcade Stage Zero Ver.2 (2.30.00) (2017) [Sega Nu] [TP].zip
    └── ...
```

### Output Structure

```
roms_refined/
└── teknoparrot/
    ├── BlazBlue Central Fiction (1.30.01) (2016-12-09) [Taito NESiCAxLive] [TP].zip
    ├── Initial D Arcade Stage Zero Ver.2 (2.30.00) (2017) [Sega Nu] [TP].zip  # Latest version only
    └── _selection_log.txt
```

## Selection Log

The `_selection_log.txt` shows:
- Total ROMs scanned
- Games filtered by platform
- Version deduplication decisions
- Selected games with metadata (platform, version, year, region)

Example:
```
TeknoParrot Selection Log
============================================================

Total ROMs available: 519
Games with CHDs: 0
Selected: 432
Skipped: 87

Source size: 1.64 TB
Selected size: 1.31 TB
Size saved: 327.81 GB

SELECTED GAMES
------------------------------------------------------------
BlazBlue Central Fiction (1.30.01) (2016-12-09) [Taito NESiCAxLive] [TP]
  Platform: Taito NESiCAxLive
  Version: 1.30.01 | Year: 2016 | Region: World

Initial D Arcade Stage Zero Ver.2 (2.30.00) (2017) [Sega Nu] [TP]
  Platform: Sega Nu
  Version: 2.30.00 | Year: 2017 | Region: World
...

SKIPPED GAMES
------------------------------------------------------------
Initial D Arcade Stage Zero (1.00.00) (2016) [Sega Nu] [TP]
  Reason: Superseded by 2.30.00
```

## Examples

### Full TeknoParrot Set (Latest Versions)

```shell
python retro-refiner.py \
  -s "https://myrient.erista.me/files/TeknoParrot/" \
  --systems teknoparrot --commit
```

Result: ~432 games, 1.31 TB (20% reduction)

### Sega Hardware Only

```shell
python retro-refiner.py \
  -s "https://myrient.erista.me/files/TeknoParrot/" \
  --systems teknoparrot \
  --tp-include-platforms "Sega Nu,Sega RingEdge,Sega RingEdge 2,Sega RingWide,Sega Lindbergh" \
  --commit
```

Result: ~50 games, focused on Sega arcade hardware

### Fighting Games Collection

```shell
python retro-refiner.py \
  -s "https://myrient.erista.me/files/TeknoParrot/" \
  --systems teknoparrot \
  --include "*BlazBlue*" --include "*Guilty Gear*" --include "*Tekken*" --include "*Street Fighter*" \
  --commit
```

### All Versions for Testing

```shell
python retro-refiner.py \
  -s "https://myrient.erista.me/files/TeknoParrot/" \
  --systems teknoparrot \
  --tp-all-versions --commit
```

## Troubleshooting

### "Not a TeknoParrot ROM"

ROMs without the `[TP]` tag are skipped. Ensure your ROMs are properly named TeknoParrot dumps.

### Platform Not Recognized

The platform is extracted from the `[Platform]` brackets in the filename. If filtering doesn't work as expected, check that:
- Platform names match exactly (case-sensitive)
- Use comma-separated list for multiple platforms
- Check the selection log for actual platform names

### Version Not Detected

Version is extracted from parentheses like `(1.30.01)` or `Ver.X` in the title. If version detection fails, games will be grouped but may not deduplicate correctly.

## Statistics

Typical results from Myrient TeknoParrot collection:

| Metric | Full Set | After Filtering |
|--------|----------|-----------------|
| Total ROMs | 519 | 432 |
| Total Size | 1.64 TB | 1.31 TB |
| Size Saved | - | 328 GB (20%) |
| Unique Games | 432 | 432 |
| Duplicate Versions | 87 | 0 |
