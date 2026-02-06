# No-Intro & Redump DAT File Verification

Retro-Refiner uses DAT files from No-Intro and Redump preservation projects to verify ROM integrity via CRC32 checksums. DAT files are automatically downloaded from libretro-database for 100+ systems, ensuring your ROMs match known good dumps.

## What Are DAT Files?

DAT files are databases containing:
- Official game names
- Region information
- CRC32/MD5/SHA1 checksums
- ROM sizes
- Version information

They're maintained by preservation projects:
- **No-Intro** - Cartridge-based systems
- **Redump** - Disc-based systems

## How Retro-Refiner Uses DATs

### 1. ROM Verification

Calculates CRC32 checksum of your ROMs and compares against known good dumps:

```
Verifying: Super Mario Bros. (USA).zip
  CRC32: 3337EC46
  Status: ✓ Verified (matches No-Intro)
```

### 2. Metadata Lookup

Uses DAT entries for accurate region/language detection:

```
Filename: Some Game (J).zip
DAT Entry: Some Game (Japan) (En)
  → Detected as: Japan region, English language
```

### 3. Name Normalization

Maps ROM checksums to canonical names regardless of filename.

## DAT Sources

DAT files are auto-downloaded from [libretro-database](https://github.com/libretro/libretro-database):

| Source | URL Base | Systems |
|--------|----------|---------|
| No-Intro | `/metadat/no-intro/` | Cartridge-based |
| Redump | `/metadat/redump/` | Disc-based |
| DAT folder | `/dat/` | Various |

## Supported Systems (102 DATs)

### Nintendo (No-Intro)
- NES, Famicom Disk System
- SNES, Super Famicom
- Nintendo 64, 64DD
- Game Boy, Game Boy Color, Game Boy Advance
- Nintendo DS, DSi
- Virtual Boy, Pokemon Mini

### Sega (No-Intro + Redump)
- SG-1000, Master System, Game Gear
- Genesis/Mega Drive, 32X
- Sega CD (Redump)
- Saturn (Redump)
- Dreamcast (Redump)

### Sony (Redump)
- PlayStation
- PlayStation 2
- PSP, PS Vita

### Atari (No-Intro)
- 2600, 5200, 7800
- Lynx, Jaguar
- ST, 800/XL/XE

### NEC (No-Intro + Redump)
- TurboGrafx-16/PC Engine
- TurboGrafx-CD (Redump)
- PC-FX (Redump)
- SuperGrafx

### SNK (No-Intro + Redump)
- Neo Geo, Neo Geo CD (Redump)
- Neo Geo Pocket, Pocket Color

### Others
- ColecoVision, Intellivision, Vectrex
- Odyssey 2, Channel F
- WonderSwan, WonderSwan Color
- MSX, MSX2
- Commodore 64, ZX Spectrum
- And many more...

## DAT File Management

### Storage Location

DAT files are stored in `dat_files/` directory:
```
dat_files/
├── nes.dat
├── snes.dat
├── genesis.dat
├── psx.dat
└── ...
```

Custom location:
```shell
python retro-refiner.py --dat-dir /path/to/dats
```

### Auto-Download

DATs are automatically downloaded on first use:
```
Downloading DAT for nes...
  Source: libretro-database/no-intro
  Status: ✓ Downloaded
```

### Manual Update

Force re-download of all DATs:
```shell
python retro-refiner.py --update-dats
```

### DAT Format

Retro-Refiner parses ClrMamePro format DATs:
```
clrmamepro (
    name "Nintendo - Nintendo Entertainment System"
    description "Nintendo - Nintendo Entertainment System"
    version "20231215-091234"
)

game (
    name "Super Mario Bros. (World)"
    description "Super Mario Bros. (World)"
    rom ( name "Super Mario Bros. (World).nes" size 40976 crc 3337EC46 md5 ... sha1 ... )
)
```

## Verification Reports

Each system folder gets `_verification_report.txt`:

```
=== NES Verification Report ===
Generated: 2024-01-15 10:30:00

DAT: Nintendo - Nintendo Entertainment System (20231215)
Total ROMs: 847

Verified: 840 (99.2%)
  - Super Mario Bros. (USA).zip ✓
  - Contra (USA).zip ✓
  - ...

Unknown: 5 (0.6%)
  - Homebrew Game.zip (not in DAT)
  - ...

Bad Dumps: 2 (0.2%)
  - Corrupted Game.zip (CRC mismatch)
  - ...
```

## Disabling DAT Features

### Skip Verification Only

Check filenames but skip CRC calculation:
```shell
python retro-refiner.py --no-verify
```

- Faster processing (skips CRC calculation entirely)
- Still uses DAT for metadata
- No verification report generated
- Note: CRC is already deferred to selected ROMs only, so the speedup is smaller than it used to be

### Skip DAT Entirely

Use filename parsing only:
```shell
python retro-refiner.py --no-dat
```

- Fastest processing
- Region detection from filename tags
- No verification
- May be less accurate

### Skip Both

Maximum speed, filename-only mode:
```shell
python retro-refiner.py --no-verify --no-dat
```

## CRC32 Calculation

### For ZIP Files

Extracts ROM from ZIP and calculates CRC:
```python
# Pseudocode
with zipfile.ZipFile('game.zip') as zf:
    rom_data = zf.read(zf.namelist()[0])
    crc32 = zlib.crc32(rom_data)
```

### For Uncompressed ROMs

Calculates CRC directly:
```python
with open('game.nes', 'rb') as f:
    crc32 = zlib.crc32(f.read())
```

### Deferred Calculation

CRC calculation is deferred to a **post-selection pass**. Instead of calculating CRC for every ROM during parsing, Retro-Refiner:

1. Parses all ROMs using filename metadata only
2. Groups and selects the best ROM per game
3. Calculates CRC **only for selected ROMs** (~1 per game)
4. Enriches selected ROMs with DAT metadata (region overrides)

This reduces CRC I/O by ~3-5x compared to calculating for all ROMs upfront. For a system with 3,000 ROMs that selects 800, only 800 CRC calculations are performed instead of 3,000.

### CRC Caching

CRC results are cached persistently in `_crc_cache.json` (stored in each system's destination folder). The cache:

- **Keys** by file path
- **Invalidates** when file modification time or size changes
- **Persists** across runs, making re-runs nearly instant for unchanged files
- **Cleaned** by `--clean` flag

On subsequent runs with the same ROM files, CRC lookups are served from cache without any file I/O.

### Performance

CRC calculation is I/O-intensive:
- ~1000 small ROMs/minute
- ~100 large ROMs/minute (CD images)

With deferred calculation and caching, typical re-runs skip most CRC work entirely. Use `--no-verify` to skip CRC calculation altogether.

## Troubleshooting

### DAT Download Failed

```
Error: Failed to download DAT for xyz
```

Causes:
- No DAT available for this system
- Network error
- libretro-database temporarily unavailable

Solution: Use `--no-dat` for this system

### CRC Mismatch

```
Warning: CRC mismatch for game.zip
  Expected: AABBCCDD
  Got: 11223344
```

Causes:
- Corrupted download
- Wrong ROM version
- Bad dump
- Headered ROM vs headerless

Solution: Re-download or verify ROM source

### Unknown ROM

```
Unknown: game.zip (not in DAT)
```

Causes:
- Homebrew/fan-made game
- Unlicensed ROM
- Renamed file
- New dump not yet in DAT

This is informational - ROM is still processed.

### Missing DAT

```
No DAT available for system: xyz
```

Some systems don't have DAT files:
- Very obscure systems
- Systems without preservation efforts
- Newer systems

Processing continues with filename parsing.

## Adding New DAT Mappings

Add a `dat_name` field to the system entry in `data/systems.json`:

```json
{
  "newsystem": {
    "name": "New System",
    "dat_name": "Manufacturer - New System"
  }
}
```

DAT files must exist in libretro-database:
- `metadat/no-intro/` for cartridge systems
- `metadat/redump/` for disc systems

## Technical Details

### DAT Parsing

The `parse_clrmamepro_dat()` function handles:
- Header extraction (name, version, description)
- Game entries with multiple ROMs
- Various attribute formats
- Unicode characters
- Malformed entries (skipped with warning)

### Checksum Matching

ROMs are matched by:
1. CRC32 (primary, calculated post-selection and cached in `_crc_cache.json`)
2. Filename (fallback)

This handles renamed files as long as content matches.

### Memory Usage

Large DATs are loaded into memory:
- Typical DAT: 1-10 MB
- Parsed entries: 10-50 MB RAM
- No impact on systems with 4+ GB RAM
