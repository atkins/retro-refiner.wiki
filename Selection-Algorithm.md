# How 1G1R ROM Selection Works

Learn how Retro-Refiner implements the 1G1R (One Game, One ROM) philosophy to select the best version of each game. Covers region priority, language detection, revision handling, and scoring algorithm.

## Overview

The selection process follows these steps:

1. **Scan** - Find all ROM files
2. **Parse** - Extract metadata from filenames
3. **Normalize** - Map regional titles to canonical names
4. **Group** - Cluster ROMs by game title
5. **Filter** - Remove unwanted categories
6. **Score** - Rank candidates by quality
7. **Select** - Choose the best ROM per game
8. **Enrich** - CRC/DAT verification on selected ROMs only
9. **Budget** - Apply `--top`, `--limit`, and `--size` constraints (if specified)

## Step 1: Scanning

The scanner finds ROM files by:

### Folder-based (default)
```
roms/
├── nes/        → scans for NES ROMs
├── snes/       → scans for SNES ROMs
└── genesis/    → scans for Genesis ROMs
```

### Extension-based (`--auto-detect`)
```
roms/
├── game1.nes   → detected as NES
├── game2.sfc   → detected as SNES
└── game3.md    → detected as Genesis
```

## Step 2: Parsing

Each filename is parsed to extract metadata following the No-Intro naming convention:

```
Super Mario Bros. (USA) (Rev 1).zip
│                  │     │
│                  │     └── Revision/Version
│                  └── Region
└── Base Title
```

### Extracted Fields

| Field | Example | Description |
|-------|---------|-------------|
| `base_title` | Super Mario Bros. | Game name without tags |
| `regions` | ['USA'] | Geographic regions |
| `revision` | 1 | Version number |
| `is_beta` | false | Beta release flag |
| `is_demo` | false | Demo/sample flag |
| `is_proto` | false | Prototype flag |
| `is_translation` | false | Fan translation |
| `translator` | None | Translator name |
| `is_hack` | false | ROM hack flag |
| `is_rerelease` | false | Re-release flag |
| `is_compilation` | false | Multi-game compilation |
| `is_unlicensed` | false | Unlicensed/pirate |

### Region Detection

Regions are detected from tags in parentheses:

| Tag | Region |
|-----|--------|
| `(USA)` | USA |
| `(World)` | World |
| `(Europe)` | Europe |
| `(Japan)` | Japan |
| `(En)` | English language |
| `(Japan) (En)` | Japan region, English language |
| `(USA, Europe)` | Multi-region |

### Special Tags

| Tag | Meaning |
|-----|---------|
| `(Rev X)` | Revision X |
| `(Beta)` | Beta version |
| `(Proto)` | Prototype |
| `(Demo)` | Demo version |
| `(Sample)` | Sample cartridge |
| `[T-En by X]` | English translation by X |
| `[h]` | Hacked ROM |
| `(Virtual Console)` | Re-release |
| `(Namco Museum)` | Compilation |

## Step 3: Title Normalization

Regional title variations are mapped to canonical names:

```python
"Pocket Monsters Aka" → "Pokemon Red Version"
"Rockman 2"           → "Mega Man 2"
"Contra Spirits"      → "Contra III"
"Probotector"         → "Contra"
```

This ensures that:
- `Pocket Monsters Aka (Japan).zip`
- `Pokemon Red Version (USA).zip`

Are grouped as the **same game**.

See [[Title Mappings]] for the complete list.

## Step 4: Grouping

ROMs are grouped by normalized title:

```
"pokemon red version":
  - Pokemon Red Version (USA).zip
  - Pokemon Red Version (Europe).zip
  - Pocket Monsters Aka (Japan).zip
  - Pocket Monsters Aka (Japan) (En) [T-En].zip

"mega man 2":
  - Mega Man 2 (USA).zip
  - Mega Man 2 (Europe).zip
  - Rockman 2 (Japan).zip
```

## Step 5: Filtering

ROMs are filtered based on category and settings:

### Always Excluded
- Betas (`--include-betas` to override)
- Demos, samples, kiosk versions
- Re-releases (Virtual Console, Mini consoles, etc.)
- BIOS files
- Compilations (X-in-1, Double Packs)
- Hacks (except pure translations)

### Excluded by Default
- Unlicensed ROMs (`--include-unlicensed` to include)

### Included by Default
- Official releases
- Prototypes (`--exclude-protos` to exclude)
- Fan translations `[T-En]`
- Japan-only games (when no English exists)

## Step 6: Scoring

Each ROM receives a score based on multiple factors:

### Language Score via Region (highest weight)

Language is determined by region: USA/Europe = English, Japan = Japanese, etc.

Default priority: USA > World > Europe > Australia > Japan (English first)

| Region | Language | Default Score |
|--------|----------|---------------|
| USA | English | 100 |
| World | Multi/English | 90 |
| Europe | English | 80 |
| Australia | English | 70 |
| Japan | Japanese | 60 |
| Other | Various | 50 |

Set language priority via `--region-priority`:
```shell
--region-priority "Japan,USA,Europe"
# Japanese first: Japan=100, USA=90, Europe=80
```

### Language Score

| Condition | Score Modifier |
|-----------|----------------|
| English language tag `(En)` | +20 |
| No language tag (assumes native) | 0 |
| Non-English only | -10 |

### Version Score

| Condition | Score Modifier |
|-----------|----------------|
| Higher revision | +5 per rev |
| No revision (Rev 0) | 0 |

### Translation Score

| Condition | Score Modifier |
|-----------|----------------|
| Official release | 0 |
| Fan translation | -5 |

Fan translations are slightly deprioritized so official releases win when available, but included when they're the only English option.

### Hack Penalty

| Condition | Score Modifier |
|-----------|----------------|
| Clean ROM | 0 |
| Hack (non-translation) | -50 |

## Step 7: Selection

For each game group, the ROM with the highest score is selected:

```
"pokemon red version":
  - Pokemon Red Version (USA).zip        → Score: 100 ✓ SELECTED
  - Pokemon Red Version (Europe).zip     → Score: 80
  - Pocket Monsters Aka (Japan).zip      → Score: 60
  - Pocket Monsters Aka [T-En].zip       → Score: 55
```

### Tie Breaking

When scores are equal:
1. Prefer official release over translation
2. Prefer higher revision
3. Prefer alphabetically first filename

### Translation Inclusion

By default, if a Japan-only game has an English translation, the translation is selected:

```
"fire emblem thracia 776":
  - Fire Emblem - Thracia 776 (Japan).zip           → Score: 60
  - Fire Emblem - Thracia 776 (Japan) [T-En].zip    → Score: 75 ✓ SELECTED
```

## Step 8: DAT Enrichment (Post-Selection)

After selection, CRC checksums are calculated **only for the selected ROMs** and matched against DAT entries. This is a performance optimization — instead of calculating CRC for every ROM during parsing (~3,000 for a typical system), only the selected ROMs (~800) need verification.

If a DAT match is found, the ROM's region metadata may be updated with more accurate information from the DAT entry. Results are cached in `_crc_cache.json` for fast re-runs.

```
Selected: Pokemon Red Version (USA).zip
  CRC32: 3337EC46 → Matched in DAT ✓
  Region confirmed: USA
```

This step is skipped when using `--no-dat`.

## Special Cases

### Japan-Only Games

When no English version exists, the Japan version is selected:

```
"mother 3":
  - Mother 3 (Japan).zip → Score: 60 ✓ SELECTED (only option)
```

### Multi-Disc Games

Disc files for the same game are kept together:

```
"final fantasy vii":
  - Final Fantasy VII (Disc 1) (USA).zip ✓
  - Final Fantasy VII (Disc 2) (USA).zip ✓
  - Final Fantasy VII (Disc 3) (USA).zip ✓
```

### Unlicensed Games

With `--include-unlicensed`, unlicensed games are scored normally but with a small penalty:

```
"bible adventures":
  - Bible Adventures (USA) (Unl).zip → Score: 95 ✓
```

## Debugging Selection

Use `--verbose` to see scoring details:

```shell
python retro-refiner.py -s /roms --verbose
```

Output:
```
Scoring: pokemon red version
  Pokemon Red Version (USA).zip: region=100 lang=0 rev=0 → 100
  Pokemon Red Version (Europe).zip: region=80 lang=0 rev=0 → 80
  Pocket Monsters Aka (Japan).zip: region=60 lang=0 rev=0 → 60
  Selected: Pokemon Red Version (USA).zip
```

Check `_selection_log.txt` in each system folder for complete details.

## Step 9: Budget Constraints

After per-game selection, optional budget constraints are applied in order:

### Top-N Rating Filter (`--top`)

Filters each system's selection to the top N games by LaunchBox rating (or top N%). Unrated games are excluded unless `--include-unrated` is set.

### Count Limit (`--limit`)

Caps the total number of ROMs across all systems. Systems are processed alphabetically. Once the cumulative count reaches the limit, remaining systems are skipped.

### Size Budget (`--size`)

Caps the total selected size across all systems. For each system, selected ROMs are sorted by rating (highest first) and greedily added until the remaining budget is exhausted. Items too large to fit are skipped, and smaller items are tried next — this maximizes both quality and quantity within the budget.

```
Budget: 200 MB
Rated order: Game C (50 MB, 4.8★), Game B (200 MB, 4.5★), Game D (150 MB, 3.0★), Game A (100 MB, 2.0★)

Game C (50 MB) → fits (50 total) ✓
Game B (200 MB) → won't fit (250 > 200) ✗
Game D (150 MB) → fits (200 total) ✓
Game A (100 MB) → won't fit (300 > 200) ✗

Result: Game C + Game D = 200 MB
```

These constraints can be combined. For example, `--top 100 --size 20G` first limits each system to the top 100, then fits as many as possible into 20 GB.
