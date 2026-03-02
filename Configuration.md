# Configuration

Retro-Refiner can be configured via command-line arguments or a YAML configuration file. The config file is useful for complex setups or repeatable workflows.

## Config File Location

By default, Retro-Refiner looks for `retro-refiner.yaml` in:
1. Current working directory
2. Source directory (if specified with `-s`)

Specify a custom location with `--config`:
```shell
python retro-refiner.py --config /path/to/myconfig.yaml
```

## Config File Generation

A default config file with all options documented is included in the repository as `retro-refiner.yaml`. Copy and modify it for your needs.

## Config File Structure

```yaml
# =============================================================================
# Retro-Refiner Configuration File
# =============================================================================

# -----------------------------------------------------------------------------
# Source and Destination
# -----------------------------------------------------------------------------

# Source directories (list for multiple sources)
source:
  - /path/to/roms
  - /path/to/more/roms
  - https://myserver.com/roms/

# Destination directory (default: <source>_refined)
dest: /path/to/output

# Prefer ROMs from this source when duplicates exist
prefer_source: /path/to/preferred/source

# -----------------------------------------------------------------------------
# System Selection
# -----------------------------------------------------------------------------

# Systems to process (default: auto-detect all)
systems:
  - nes
  - snes
  - genesis
  - gba

# -----------------------------------------------------------------------------
# Language Priority
# -----------------------------------------------------------------------------

# Set language priority via region order (first = highest priority)
# Regions correspond to languages: USA/Europe = English, Japan = Japanese, etc.
region_priority: "USA,World,Europe,Australia,Japan"

# Keep multiple language versions
keep_regions: "USA,Japan"

# -----------------------------------------------------------------------------
# File Operations
# -----------------------------------------------------------------------------

# Transfer mode (uncomment one)
# link: true       # Symbolic links
# hardlink: true   # Hard links
# move: true       # Move files (destructive!)

# Output structure
flat: false        # true = single folder, false = system subfolders

# -----------------------------------------------------------------------------
# Filtering
# -----------------------------------------------------------------------------

# Include only matching patterns
include:
  - "*Mario*"
  - "*Zelda*"

# Exclude matching patterns
exclude:
  - "*Beta*"
  - "*Demo*"

# Include special categories
exclude_protos: false
include_betas: false
include_unlicensed: false

# Filter by year
year_from: 1985
year_to: 1999

# -----------------------------------------------------------------------------
# Rating & Budget
# -----------------------------------------------------------------------------

# Keep only the top N rated games per system (uses LaunchBox ratings)
# top: 50

# Include unrated games after rated ones when using top-N
# include_unrated: false

# Maximum total ROMs to select across all systems
# limit: 500

# Maximum total size budget across all systems (e.g., 10G, 500M, 1.5T)
# size: 10G

# -----------------------------------------------------------------------------
# DAT Options
# -----------------------------------------------------------------------------

no_verify: false    # Skip checksum verification
no_dat: false       # Use filename parsing only
dat_dir: /path/to/dat_files

# -----------------------------------------------------------------------------
# Network Options
# -----------------------------------------------------------------------------

cache_dir: /path/to/cache
parallel: 4         # Number of parallel downloads

# -----------------------------------------------------------------------------
# MAME/Arcade Options
# -----------------------------------------------------------------------------

mame_version: "0.284"
no_chd: false       # Skip CHD files
no_adult: false     # Exclude adult games

# -----------------------------------------------------------------------------
# Export Options
# -----------------------------------------------------------------------------

playlists: false              # Generate M3U playlists
gamelist: false               # Generate EmulationStation XML
retroarch_playlists: /path/to/retroarch/playlists
```

## Option Reference

### Source and Destination

| Option | Type | Description |
|--------|------|-------------|
| `source` | list/string | Source directories or URLs |
| `dest` | string | Destination directory |
| `prefer_source` | string | Preferred source for duplicates |

### System Selection

| Option | Type | Description |
|--------|------|-------------|
| `systems` | list | Systems to process (default: all) |

### Language Priority

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `region_priority` | string | "USA,World,Europe,..." | Set language priority via region order |
| `keep_regions` | string | none | Keep multiple language versions |

### File Operations

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `link` | bool | false | Use symbolic links |
| `hardlink` | bool | false | Use hard links |
| `move` | bool | false | Move files (destructive) |
| `flat` | bool | false | Single output folder |

### Filtering

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `include` | list | none | Include patterns (glob) |
| `exclude` | list | none | Exclude patterns (glob) |
| `exclude_protos` | bool | false | Exclude prototypes (included by default) |
| `include_betas` | bool | false | Include betas |
| `include_unlicensed` | bool | false | Include unlicensed |
| `year_from` | int | none | Minimum year |
| `year_to` | int | none | Maximum year |

### Rating & Budget

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `top` | string/int | none | Top N rated games per system (or "10%") |
| `include_unrated` | bool | false | Include unrated games with `--top` |
| `limit` | int | none | Max total ROMs across all systems |
| `size` | string | none | Max total size budget (e.g., "10G") |

### DAT Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `no_verify` | bool | false | Skip CRC verification |
| `no_dat` | bool | false | Filename parsing only |
| `dat_dir` | string | `dat_files/` | DAT file directory |

### Network Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cache_dir` | string | `<source>/cache/` | Download cache |
| `parallel` | int | 4 | Number of parallel downloads |

### MAME Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `mame_version` | string | latest | MAME version for downloads |
| `no_chd` | bool | false | Skip CHD files |
| `no_adult` | bool | false | Exclude adult games |

### Export Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `playlists` | bool | false | Generate M3U playlists |
| `gamelist` | bool | false | Generate gamelist.xml |
| `retroarch_playlists` | string | none | RetroArch playlist dir |

## CLI Override

Command-line arguments always override config file settings:

```shell
# Config sets region_priority: "USA,Japan"
# CLI overrides to Europe first:
python retro-refiner.py --config myconfig.yaml --region-priority "Europe,USA,Japan"
```

## Example Configurations

### Minimal English Collection

```yaml
region_priority: "USA,World,Europe"
no_verify: true
no_dat: true
```

### Japanese Game Collector

```yaml
region_priority: "Japan,USA,World"
keep_regions: "Japan,USA"
```

### Retro Gaming (Pre-2000)

```yaml
year_to: 1999
playlists: true
```

### Space-Saving Setup

```yaml
link: true
```

### Size-Constrained Handheld

```yaml
size: 8G
link: true
playlists: true
```

### Top-Rated Collection

```yaml
top: 50
include_unrated: false
```

### Nintendo Fan Collection

```yaml
include:
  - "*Mario*"
  - "*Zelda*"
  - "*Metroid*"
  - "*Kirby*"
  - "*Pokemon*"
playlists: true
gamelist: true
```

### Network Archive User

```yaml
source:
  - https://myserver.com/roms/
cache_dir: /data/rom-cache
yes: true
no_verify: true
```
