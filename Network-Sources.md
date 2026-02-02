# Network Sources

Retro-Refiner can fetch ROMs directly from HTTP/HTTPS servers, making it easy to build curated sets from online archives.

## Overview

Instead of downloading entire ROM sets manually, point Retro-Refiner at a web server:

```bash
python retro-refiner.py -s https://myserver.com/roms/
```

The tool will:
1. Scan the server for ROM files
2. Apply all filtering (region, patterns, etc.)
3. Show you what would be downloaded
4. Download only the selected ROMs (with `--commit`)

## Basic Usage

### Preview (Dry Run)

```bash
# See what would be downloaded without downloading
python retro-refiner.py -s https://myserver.com/roms/
```

### Download Selected ROMs

```bash
# Actually download the files
python retro-refiner.py -s https://myserver.com/roms/ --commit
```

### Skip Confirmation

```bash
# Don't ask for confirmation before downloading
python retro-refiner.py -s https://myserver.com/roms/ --yes --commit
```

## Supported Page Formats

Retro-Refiner can parse various HTML page formats:

### Apache/nginx Autoindex

Standard directory listings:
```html
<a href="game.zip">game.zip</a>
<a href="subfolder/">subfolder/</a>
```

### Custom HTML Pages

Pages with download links:
```html
<a href="/downloads/game.zip">Download Game</a>
<a class="download" href="game.zip">Game</a>
```

### FTP-Style Listings

Text listings in `<pre>` blocks:
```html
<pre>
game1.zip    1.2M
game2.zip    3.4M
subfolder/
</pre>
```

### Table-Based Listings

Files listed in HTML tables:
```html
<table>
  <tr><td><a href="game.zip">game.zip</a></td><td>1.2 MB</td></tr>
</table>
```

### Various Link Formats

- Standard `href` attributes
- `data-url` attributes
- `onclick` handlers with URLs
- JavaScript-generated links

## URL Structure

### Directory URLs

End URLs with `/` to indicate directories:
```bash
# Correct - scans as directory
python retro-refiner.py -s https://server.com/roms/

# May not work - treated as file
python retro-refiner.py -s https://server.com/roms
```

### Nested Directories

Retro-Refiner recursively scans subdirectories (up to 3 levels):

```
https://server.com/roms/
├── nes/
│   └── (NES ROMs)
├── snes/
│   └── (SNES ROMs)
└── genesis/
    └── (Genesis ROMs)
```

### Mixed Sources

Combine local and network sources:
```bash
python retro-refiner.py \
  -s /local/roms \
  -s https://server1.com/roms/ \
  -s https://server2.com/more-roms/
```

## Caching

Downloaded files are cached locally to avoid re-downloading:

### Default Cache Location

```
<first_source>/cache/<system>/filename.zip
```

Example:
```
/home/user/roms/cache/nes/Contra (USA).zip
```

### Custom Cache Directory

```bash
python retro-refiner.py -s https://server.com/roms/ --cache-dir /data/cache
```

### Cache Behavior

- Files are checked by filename before downloading
- Existing cached files are used without re-downloading
- Delete cache directory to force re-download
- Cache persists between runs

## Filtering Before Download

All filtering happens **before** any downloads occur:

```bash
# Only download Mario games
python retro-refiner.py -s https://server.com/roms/ --include "*Mario*" --commit

# Only download NES and SNES
python retro-refiner.py -s https://server.com/roms/ --systems nes snes --commit

# Only USA versions
python retro-refiner.py -s https://server.com/roms/ --region-priority "USA" --commit
```

This saves significant bandwidth compared to downloading everything first.

## Confirmation Prompt

Before downloading, Retro-Refiner shows a summary:

```
=== Network Download Summary ===

Systems: nes, snes, genesis
ROMs to download: 2,847
Estimated size: 1.2 GB

Sources:
  - https://server.com/roms/

Destination: /home/user/roms_refined/

Proceed with download? [y/N]
```

Skip with `--yes`:
```bash
python retro-refiner.py -s https://server.com/roms/ --yes --commit
```

## Verification

**Important:** ROM verification is automatically disabled for network sources.

Why? Checksums can only be calculated after downloading, defeating the purpose of filter-before-download.

ROMs from network sources are:
- Filtered by filename only
- Not verified against DAT checksums
- Assumed to match No-Intro naming

For verified ROMs, download to a local directory first, then run Retro-Refiner locally with verification enabled.

## Error Handling

### Connection Errors

```
Error: Failed to fetch https://server.com/roms/
  Connection refused
```

Check:
- Server is accessible
- URL is correct
- No firewall blocking

### SSL/Certificate Errors

```
Error: SSL certificate verify failed
```

Solutions:
1. Install certificates: `pip install certifi`
2. Use HTTP instead of HTTPS (if available)
3. Check system certificate store

### Timeout Errors

```
Error: Connection timed out
```

The server may be slow or overloaded. Try:
- Retry later
- Use smaller batches with `--systems`
- Check your internet connection

### 404 Not Found

```
Error: 404 Not Found - https://server.com/roms/game.zip
```

The file may have been removed. Retro-Refiner continues with other files.

## Performance Tips

### Process Systems Individually

For large archives, process one system at a time:
```bash
python retro-refiner.py -s https://server.com/roms/ --systems nes --commit
python retro-refiner.py -s https://server.com/roms/ --systems snes --commit
```

### Use Filters

Reduce download size with filters:
```bash
# Only specific games
python retro-refiner.py -s https://server.com/roms/ --include "*Mario*" --commit

# Only certain years
python retro-refiner.py -s https://server.com/roms/ --year-from 1990 --year-to 1995 --commit
```

### Local Cache

Use a persistent cache directory:
```bash
python retro-refiner.py -s https://server.com/roms/ --cache-dir /data/rom-cache --commit
```

Subsequent runs reuse cached files.

## Security Considerations

- Only use trusted sources
- HTTPS is preferred over HTTP
- Downloaded files are not executed
- Files are stored as-is without modification

## Examples

### Basic Download

```bash
# Preview
python retro-refiner.py -s https://archive.example.com/roms/

# Download
python retro-refiner.py -s https://archive.example.com/roms/ --commit
```

### Specific Systems

```bash
python retro-refiner.py \
  -s https://archive.example.com/roms/ \
  --systems nes snes genesis gba \
  --commit
```

### Filtered Collection

```bash
python retro-refiner.py \
  -s https://archive.example.com/roms/ \
  --include "*Mario*" --include "*Zelda*" --include "*Metroid*" \
  --region-priority "USA,Europe" \
  --commit
```

### Multiple Archives

```bash
python retro-refiner.py \
  -s https://archive1.example.com/roms/ \
  -s https://archive2.example.com/more-roms/ \
  --prefer-source https://archive1.example.com/roms/ \
  --commit
```
