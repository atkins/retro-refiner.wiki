# Quick Start Guide: Filter Your ROM Collection in Minutes

Learn how to use Retro-Refiner to filter your ROM collection and keep only the best version of each game. This guide covers basic usage, common workflows, and tips for organizing ROMs for RetroArch and other emulators.

## TL;DR

```shell
# Preview what would be selected (dry run - no files touched)
python retro-refiner.py -s /path/to/roms

# Actually copy the files
python retro-refiner.py -s /path/to/roms --commit
```

## Step-by-Step Guide

### Step 1: Organize Your ROMs

Retro-Refiner works best with ROMs organized in system folders:

```
roms/
├── nes/
│   ├── Contra (USA).zip
│   ├── Super Mario Bros. (USA).zip
│   └── Super Mario Bros. (Japan).zip
├── snes/
│   ├── Chrono Trigger (USA).zip
│   └── Final Fantasy VI (USA).zip
└── genesis/
    └── Sonic the Hedgehog (USA).zip
```

Folder names are flexible - `nes`, `famicom`, `nintendo`, `fc` all work for NES.

### Step 2: Run a Dry Run (Preview)

**Always start with a dry run** to see what would be selected:

```shell
python retro-refiner.py -s /path/to/roms
```

Output shows:
- Systems detected
- ROMs scanned per system
- Games identified
- ROMs that would be selected
- What would be filtered out

**No files are copied, moved, or modified during dry run.**

### Step 3: Review the Output

```
=== Processing: nes ===
Scanning ROMs... 2,847 files found
Grouping by title... 847 unique games
Selecting best versions...

Selected: 847 ROMs
  - Super Mario Bros. (USA).zip
  - Contra (USA).zip
  - The Legend of Zelda (USA).zip
  ...

Filtered out: 2,000 ROMs
  - Duplicates (regional variants)
  - Betas, demos, samples
  - Re-releases (Virtual Console, etc.)
  - Compilations
```

### Step 4: Commit (Actually Copy Files)

Once satisfied with the preview, run with `--commit`:

```shell
python retro-refiner.py -s /path/to/roms --commit
```

Files are copied to `<source>_refined/` by default:
```
roms_refined/
├── nes/
│   └── (847 selected ROMs)
├── snes/
│   └── (selected ROMs)
└── genesis/
    └── (selected ROMs)
```

### Step 5: Check the Logs

Each system folder contains `_selection_log.txt` with details:
```
=== NES Selection Log ===
Total ROMs scanned: 2,847
Unique games found: 847
ROMs selected: 847

Selected ROMs:
- Super Mario Bros. (USA).zip [USA, Rev 0]
- Contra (USA).zip [USA, Rev 0]
...

Skipped (duplicates):
- Super Mario Bros. (Japan).zip (selected USA version instead)
...
```

## Common Workflows

### Process Only Specific Systems

```shell
python retro-refiner.py -s /path/to/roms --systems nes snes genesis gba
```

### Custom Destination

```shell
python retro-refiner.py -s /path/to/roms -d /path/to/output --commit
```

### Use Symlinks (Save Disk Space)

```shell
python retro-refiner.py -s /path/to/roms --link --commit
```

### Network Source (HTTP Archive)

```shell
# Preview first
python retro-refiner.py -s https://myserver.com/roms/

# Download selected ROMs
python retro-refiner.py -s https://myserver.com/roms/ --commit
```

### Fast Mode (Skip Verification)

```shell
python retro-refiner.py -s /path/to/roms --no-verify --no-dat --commit
```

**Note:** Re-runs are fast even with verification enabled — CRC results are cached automatically in `_crc_cache.json` and only calculated for selected ROMs. Use `--clean` to clear cached data.

### Filter by Pattern

```shell
# Only Mario and Zelda games
python retro-refiner.py -s /path/to/roms --include "*Mario*" --include "*Zelda*"
```

### See Verbose Output

```shell
python retro-refiner.py -s /path/to/roms --verbose
```

## Stopping Mid-Process

Press `Ctrl+C` once to stop gracefully after the current operation.
Press `Ctrl+C` twice to force exit immediately.

## What's Next?

- [[Configuration]] - Use a config file for complex setups
- [[Command Line Reference]] - All available options
- [[Selection Algorithm]] - Understand how ROMs are selected
- [[Network Sources]] - Fetch from HTTP/HTTPS servers
