# Frequently Asked Questions (FAQ)

Common questions about Retro-Refiner, ROM filtering, 1G1R sets, No-Intro verification, and RetroArch integration.

## General

### What is Retro-Refiner?

Retro-Refiner is a Python script that filters ROM collections to select the best version of each game. It's designed to help you create clean, organized ROM sets for RetroArch and other emulators.

### What does "1G1R" mean?

1G1R stands for "One Game, One ROM" - a philosophy where you keep only one version of each game instead of multiple regional variants. This reduces collection size while maintaining playability.

### Is Retro-Refiner legal?

Retro-Refiner is a file management utility - it doesn't download, distribute, or include any copyrighted content. It simply organizes files you already have. Users are responsible for ensuring they have legal rights to their files.

### What systems are supported?

144 systems including Nintendo (NES through Switch), Sega (SG-1000 through Dreamcast), Sony (PlayStation 1-3, PSP, Vita), Atari, NEC, SNK, various computers, and arcade (MAME, FBNeo). See [[Supported Systems]] for the full list.

## Usage

### Why aren't my files being copied?

By default, Retro-Refiner runs in **dry run mode** - it shows what would happen without actually doing it. Add `--commit` to actually copy files:

```shell
python retro-refiner.py -s /roms --commit
```

### How do I process only specific systems?

Use the `--systems` flag:

```shell
python retro-refiner.py --systems nes snes genesis gba
```

### How do I see what's being filtered out?

Use `--verbose` for detailed output:

```shell
python retro-refiner.py -s /roms --verbose
```

Also check `_selection_log.txt` in each system folder after processing.

### Can I use multiple ROM sources?

Yes, use `-s` multiple times:

```shell
python retro-refiner.py -s /local/roms -s /external/roms -s https://server.com/roms/
```

### How do I prioritize one source over another?

Use `--prefer-source`:

```shell
python retro-refiner.py -s /verified -s /other --prefer-source /verified
```

## Selection

### Why is the Japan version being selected?

The Japan version is selected when:
1. No USA/World/Europe version exists
2. The game is Japan-exclusive
3. Title mapping is missing (see [[Title Mappings]])

### Why is a translation being selected over the official release?

This shouldn't happen by default. Translations are deprioritized compared to official releases. If you're seeing this:
1. Check the title mapping
2. Verify the official release exists in your source
3. Report as a bug

### How do I keep multiple language versions?

Use `--keep-regions` (regions correspond to languages):

```shell
# Keep both English (USA) and Japanese versions
python retro-refiner.py --keep-regions "USA,Japan"
```

This keeps one ROM per listed region/language instead of just one total.

### Why are prototypes included?

Prototypes are included by default because they often represent unique or unreleased content that collectors value. Exclude them with:

```shell
python retro-refiner.py --exclude-protos
```

### How do I include only specific games?

Use `--include` with glob patterns:

```shell
python retro-refiner.py --include "*Mario*" --include "*Zelda*"
```

### How do I limit the total size of my collection?

Use `--size` with a size budget:

```shell
# Fit everything into 10 GB
python retro-refiner.py -s /roms --size 10G --commit

# 500 MB for a small device
python retro-refiner.py -s /roms --size 500M --commit
```

Higher-rated games (via LaunchBox ratings) are prioritized. Rating data is downloaded automatically.

### How do I keep only the best-rated games?

Use `--top` to filter by LaunchBox ratings:

```shell
# Top 50 per system
python retro-refiner.py -s /roms --top 50 --commit

# Top 10% per system
python retro-refiner.py -s /roms --top 10% --commit
```

### How do I cap the total number of ROMs?

Use `--limit`:

```shell
python retro-refiner.py -s /roms --limit 500 --commit
```

### Can I combine `--top`, `--limit`, and `--size`?

Yes, they stack. `--top` filters per system first, then `--limit` caps the count, and `--size` caps the total size. For example:

```shell
# Top 100 per system, but no more than 20 GB total
python retro-refiner.py -s /roms --top 100 --size 20G --commit
```

## Technical

### Do I need to verify ROMs against DAT files?

Not required, but recommended. Verification confirms your ROMs are known good dumps. Skip with `--no-verify` for faster processing.

### What's the difference between `--no-verify` and `--no-dat`?

- `--no-verify`: Skip CRC checksum verification on selected ROMs (faster, still uses DAT for metadata). CRC results are cached between runs, so subsequent runs are fast even with verification enabled.
- `--no-dat`: Skip DAT entirely, use filename parsing only (fastest, less accurate)

### What file formats are supported?

Most common ROM formats:
- Compressed: `.zip`, `.7z` (read-only)
- Cartridge: `.nes`, `.sfc`, `.gb`, `.gba`, `.md`, etc.
- Disc: `.iso`, `.cue`, `.chd`, `.pbp`

See [[Supported Systems]] for all extensions.

### Can I use hard links instead of copying?

Yes, use `--hardlink`:

```shell
python retro-refiner.py --hardlink --commit
```

Note: Files must be on the same filesystem.

### Does it modify my original files?

**No**, unless you use `--move`. By default, files are copied to a new destination. Your source remains unchanged.

## Network Sources

### How do I speed up downloads?

Install aria2c for significantly faster downloads:

```shell
# macOS
brew install aria2

# Linux
apt install aria2
```

Then use `--parallel` to control concurrency:

```shell
python retro-refiner.py -s https://server.com/roms/ --parallel 8 --commit
```

With aria2c, downloads use multiple connections per file, which dramatically speeds up large files.

### Can I download from any website?

Retro-Refiner can scan HTML pages with directory listings or download links. It works with:
- Apache/nginx autoindex
- Custom HTML pages
- Various link formats

It does NOT work with:
- Password-protected sites
- JavaScript-only sites
- Sites requiring authentication

### Are downloads cached?

Yes. Downloaded files are cached in `<source>/cache/` by default. Use `--cache-dir` for a custom location.

### Why is verification disabled for network sources?

Verification requires calculating checksums after downloading files. Since Retro-Refiner filters before downloading (only selected ROMs are fetched), CRC verification is skipped for network sources. For verified sets, download to a local directory first, then re-run with verification enabled — CRC results are cached for fast re-runs.

## MAME/Arcade

### Why are so many MAME games filtered out?

MAME includes many non-playable or niche games:
- Gambling/casino machines
- Mahjong (complex Japan-only rules)
- Quiz games (Japanese trivia)
- Mechanical/medal games

Retro-Refiner filters to playable arcade games.

### How do I include adult/mature games?

They're included by default. To exclude:

```shell
python retro-refiner.py --systems mame --no-adult
```

### What about CHD files?

CHD files are handled automatically - they're copied alongside their ROM files. Skip with `--no-chd` to save space (games requiring CHDs won't work).

## Output

### Where do refined ROMs go?

By default: `<source>_refined/` in the parent directory of your source.

Custom location:
```shell
python retro-refiner.py -s /roms -d /output
```

### Can I generate playlists?

Yes:
```shell
python retro-refiner.py --playlists --commit           # M3U playlists
python retro-refiner.py --gamelist --commit            # EmulationStation XML
python retro-refiner.py --retroarch-playlists /path    # RetroArch .lpl
```

### What's in the selection log?

`_selection_log.txt` contains:
- Total ROMs scanned
- Games identified
- ROMs selected (with metadata)
- ROMs filtered out and why

## Problems

### It's too slow

Speed up with:
```shell
python retro-refiner.py --no-verify --no-dat
```

Or process one system at a time.

**Note:** CRC results are automatically cached in `_crc_cache.json`, so re-runs are significantly faster even with verification enabled. The first run calculates CRC only for selected ROMs (not all), and subsequent runs use cached results.

### I'm getting wrong results

1. Use `--verbose` to see selection reasoning
2. Check `_selection_log.txt`
3. Verify title mappings are correct
4. Report as bug if needed

### Where do I report bugs?

https://github.com/atkins/retro-refiner/issues

Include:
- Command used
- Error message or unexpected behavior
- Verbose output if relevant
