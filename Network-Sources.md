# Download ROMs from Myrient, Archive.org & Other Sources

Retro-Refiner can fetch ROMs directly from HTTP/HTTPS servers like Myrient and Archive.org. Filter before downloading—only selected ROMs are transferred, saving bandwidth and time. Build curated No-Intro and Redump sets without downloading entire archives.

## Overview

Instead of downloading entire ROM sets manually, point Retro-Refiner at a web server:

```shell
python retro-refiner.py -s https://myserver.com/roms/
```

The tool will:
1. Scan the server for ROM files
2. Apply all filtering (region, patterns, etc.)
3. Show you what would be downloaded
4. Download only the selected ROMs (with `--commit`)

## Basic Usage

### Preview (Dry Run)

```shell
# See what would be downloaded without downloading
python retro-refiner.py -s https://myserver.com/roms/
```

### Download Selected ROMs

```shell
# Actually download the files
python retro-refiner.py -s https://myserver.com/roms/ --commit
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
```shell
# Correct - scans as directory
python retro-refiner.py -s https://server.com/roms/

# May not work - treated as file
python retro-refiner.py -s https://server.com/roms
```

### Nested Directories

Use `-r` (recursive) to scan subdirectories (up to 3 levels by default):

```shell
# Scan all system folders recursively
python retro-refiner.py -s https://server.com/roms/ -r --commit
```

Directory structure:
```
https://server.com/roms/
├── nes/
│   └── (NES ROMs)
├── snes/
│   └── (SNES ROMs)
└── genesis/
    └── (Genesis ROMs)
```

Control recursion depth with `--max-depth`:
```shell
python retro-refiner.py -s https://server.com/roms/ -r --max-depth 2 --commit
```

### Mixed Sources

Combine local and network sources:
```shell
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

```shell
python retro-refiner.py -s https://server.com/roms/ --cache-dir /data/cache
```

### Cache Behavior

- Files are checked by filename before downloading
- Existing cached files are used without re-downloading
- Delete cache directory to force re-download
- Cache persists between runs

## Filtering Before Download

All filtering happens **before** any downloads occur:

```shell
# Only download Mario games
python retro-refiner.py -s https://server.com/roms/ --include "*Mario*" --commit

# Only download NES and SNES
python retro-refiner.py -s https://server.com/roms/ --systems nes snes --commit

# Only USA versions
python retro-refiner.py -s https://server.com/roms/ --region-priority "USA" --commit
```

This saves significant bandwidth compared to downloading everything first.

## Download Summary

When using `--commit` with network sources, Retro-Refiner shows a summary before downloading:

```
=== Network Download Summary ===

Systems: nes, snes, genesis
ROMs to download: 2,847
Estimated size: 1.2 GB

Sources:
  - https://server.com/roms/

Destination: /home/user/roms_refined/
Cache directory: /home/user/roms_refined/cache/
```

## Verification

**Important:** ROM verification is automatically disabled for network sources.

Why? CRC verification happens as a post-selection pass (only selected ROMs are verified). For network sources, this would still require downloading files before verification, defeating the purpose of filter-before-download.

ROMs from network sources are:
- Filtered by filename only
- Not verified against DAT checksums
- Assumed to match No-Intro naming

For verified ROMs, download to a local directory first, then run Retro-Refiner locally with verification enabled. CRC results are cached in `_crc_cache.json` for fast subsequent runs.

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

## Scanning Performance

### Parallel Directory Scanning

When scanning sources with many subdirectories (like MAME CHDs with 600+ game folders), Retro-Refiner uses parallel HTTP requests to dramatically speed up scanning.

| Scenario | Sequential | Parallel (16 workers) | Improvement |
|----------|-----------|----------------------|-------------|
| MAME CHDs (673 folders) | ~8+ min | ~48 sec | **10x faster** |
| No-Intro (100 systems) | ~10 sec | ~1 sec | **10x faster** |

Control parallelism with `--scan-workers`:
```shell
# Use 32 workers for faster scanning
python retro-refiner.py -s "https://myrient.erista.me/files/MAME/CHDs%20(merged)/" --scan-workers 32

# Lower workers if server rate-limits
python retro-refiner.py -s https://server.com/roms/ --scan-workers 4
```

**Default:** 16 parallel workers

### Progress Display

During scanning, a progress bar shows:
- Folders scanned and total count
- Elapsed time and ETA
- Throughput (folders/second)

```
Scanning 673 game folders in parallel...
  |####################| 673/673 [48s<0s, 14.1/s]
```

---

## Performance Tips

### Process Systems Individually

For large archives, process one system at a time:
```shell
python retro-refiner.py -s https://server.com/roms/ --systems nes --commit
python retro-refiner.py -s https://server.com/roms/ --systems snes --commit
```

### Use Filters

Reduce download size with filters:
```shell
# Only specific games
python retro-refiner.py -s https://server.com/roms/ --include "*Mario*" --commit

# Only certain years
python retro-refiner.py -s https://server.com/roms/ --year-from 1990 --year-to 1995 --commit
```

### Local Cache

Use a persistent cache directory:
```shell
python retro-refiner.py -s https://server.com/roms/ --cache-dir /data/rom-cache --commit
```

Subsequent runs reuse cached files.

## Download Performance

### Download Tools

Retro-Refiner auto-detects the best available download tool:

| Tool | Priority | Features |
|------|----------|----------|
| aria2c | Best | Parallel downloads + multiple connections per file |
| curl | Good | Parallel downloads |
| Python urllib | Fallback | Sequential downloads (slowest) |

Install aria2c for best performance:
```shell
# macOS
brew install aria2

# Linux (Debian/Ubuntu)
apt install aria2

# Linux (Fedora)
dnf install aria2
```

### Parallel Downloads

Control concurrency with `--parallel`:

```shell
# 8 simultaneous downloads
python retro-refiner.py -s https://server.com/roms/ --parallel 8 --commit

# Single file at a time (slower but gentler on server)
python retro-refiner.py -s https://server.com/roms/ --parallel 1 --commit
```

**Default:** 4 parallel downloads

With aria2c, the parallel value also sets connections per file, which speeds up large file downloads.

### Live Progress Display

During downloads, a live progress display shows:
- Overall progress bar with file count
- Download tool in use
- Active and queued downloads
- Current speed and ETA
- Press `i` for detailed per-file view

## Internet Archive Authentication

[Archive.org](https://archive.org/) requires authentication to download files. Use S3-style credentials.

### Getting Credentials

1. Log in to your Archive.org account
2. Visit https://archive.org/account/s3.php
3. Copy your access key and secret key

### Using Environment Variables (Recommended)

Safer approach—no keys visible in shell history:

```shell
export IA_ACCESS_KEY=your_access_key
export IA_SECRET_KEY=your_secret_key

# Now download from Archive.org
python retro-refiner.py -s "https://archive.org/download/sega_saturn/" --commit
```

### Using Command Line Arguments

```shell
python retro-refiner.py \
  -s "https://archive.org/download/sega_saturn/" \
  --ia-access-key YOUR_ACCESS_KEY \
  --ia-secret-key YOUR_SECRET_KEY \
  --commit
```

### Authentication Detection

Retro-Refiner automatically detects Archive.org URLs and applies authentication headers. Authentication is only sent to `archive.org` domains—other network sources are unaffected.

## Security Considerations

- Only use trusted sources
- HTTPS is preferred over HTTP
- Downloaded files are not executed
- Files are stored as-is without modification
- Archive.org credentials are only sent to archive.org domains

## Examples

### Basic Download

```shell
# Preview
python retro-refiner.py -s https://archive.example.com/roms/

# Download
python retro-refiner.py -s https://archive.example.com/roms/ --commit
```

### Specific Systems

```shell
python retro-refiner.py \
  -s https://archive.example.com/roms/ \
  --systems nes snes genesis gba \
  --commit
```

### Filtered Collection

```shell
python retro-refiner.py \
  -s https://archive.example.com/roms/ \
  --include "*Mario*" --include "*Zelda*" --include "*Metroid*" \
  --region-priority "USA,Europe" \
  --commit
```

### Multiple Archives

```shell
python retro-refiner.py \
  -s https://archive1.example.com/roms/ \
  -s https://archive2.example.com/more-roms/ \
  --prefer-source https://archive1.example.com/roms/ \
  --commit
```

### FinalBurn Neo (Arcade)

```shell
# Arcade ROMs only
python retro-refiner.py \
  -s "https://myrient.erista.me/files/FinalBurn%20Neo/arcade/" \
  --systems fbneo --commit

# All FBNeo systems (arcade, coleco, msx, etc.)
python retro-refiner.py \
  -s "https://myrient.erista.me/files/FinalBurn%20Neo/" \
  -r --commit
```

### MAME CHDs

```shell
# MAME CHD files (large arcade games with CD/HDD data)
python retro-refiner.py \
  -s "https://myrient.erista.me/files/MAME/CHDs%20(merged)/" \
  --systems mame --commit
```
