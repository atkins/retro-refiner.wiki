# Troubleshooting Guide

Solutions for common Retro-Refiner issues including installation problems, ROM detection, DAT verification errors, network download failures, and file permission issues.

## Installation Issues

### "python: command not found"

**Cause:** Python is not installed or not in PATH.

**Solutions:**
- **Windows:** Install from [python.org](https://python.org), check "Add to PATH"
- **macOS:** Use `python3` instead, or install via Homebrew
- **Linux:** Install via package manager (`apt install python3`)

### "ModuleNotFoundError: No module named 'tqdm'"

**Cause:** Optional dependency not installed.

**Solutions:**
1. Install it: `pip install tqdm`
2. Or ignore - script works without progress bars

### Permission denied creating symlinks (Windows)

**Cause:** Symlinks require elevated privileges on Windows.

**Solutions:**
1. Run as Administrator
2. Enable Developer Mode in Windows Settings
3. Use `--hardlink` instead (same filesystem only)
4. Use default copy mode (no flag)

## Scanning Issues

### "No systems detected"

**Cause:** ROMs not in recognized folder structure.

**Solutions:**
1. Organize ROMs in system folders (`nes/`, `snes/`, etc.)
2. Use `--auto-detect` for flat directories
3. Check folder names match aliases (`--list-systems`)
4. Specify systems manually: `--systems nes snes`

### "0 ROMs found"

**Cause:** Files not recognized as ROMs.

**Check:**
- File extensions are correct (`.nes`, `.zip`, etc.)
- Files aren't in nested subfolders
- Folder has read permissions

### System detected but wrong

**Cause:** Folder name ambiguous or mismatched.

**Solution:** Rename folder to standard name or use `--systems` to specify.

## Selection Issues

### Duplicate games appearing

**Cause:** Regional variants not being grouped together.

**Solution:** Add a title mapping to `title_mappings.json`:
```json
{
  "your_category": {
    "japanese title normalized": "english title normalized"
  }
}
```

**Debug:** Use `--verbose` to see title normalization.

See [[Title Mappings]] for details on the mapping file format.

### Wrong version selected

**Cause:** Region priority or scoring issue.

**Debug:**
1. Check `_selection_log.txt` for scoring details
2. Use `--verbose` to see selection reasoning
3. Adjust `--region-priority` if needed

### Japan version selected instead of USA

**Cause:** No USA version exists, or title not mapped.

**Check:**
1. Verify USA version exists in source
2. Check if titles are being grouped correctly
3. Add title mapping if needed

### Translation not selected

**Cause:** Official release exists and is preferred.

**Solution:** Translations are selected when:
- No official English release exists
- Use `--keep-regions` to keep both

### Prototype/Beta included unexpectedly

**Cause:** It's being treated as the only version.

**Check:**
- Verify official release exists
- Check title mapping is correct

### Good ROM filtered out

**Cause:** Incorrectly detected as beta/demo/hack.

**Debug:**
1. Check filename for problematic tags
2. Use `--verbose` to see filtering reason
3. May need to rename file

## DAT Issues

### "Failed to download DAT"

**Cause:** Network error or DAT doesn't exist.

**Solutions:**
1. Check internet connection
2. Try again later
3. Use `--no-dat` to skip DAT features

### "CRC mismatch"

**Cause:** ROM doesn't match known good dump.

**Possible reasons:**
- Corrupted file
- Wrong ROM version
- Bad dump
- Headered vs headerless ROM

**Solutions:**
1. Re-download ROM
2. Verify source is trustworthy
3. May be acceptable if game works

### Verification is slow

**Cause:** CRC calculation is CPU-intensive.

**Solution:** Use `--no-verify` for faster processing.

## Network Source Issues

### "Connection refused"

**Cause:** Server not accessible.

**Check:**
- URL is correct
- Server is online
- No firewall blocking

### "SSL certificate verify failed"

**Cause:** Certificate issue.

**Solutions:**
1. `pip install certifi`
2. Use HTTP instead of HTTPS
3. Check system certificates

### Downloads are slow

**Cause:** Server bandwidth or network.

**Solutions:**
1. Process one system at a time
2. Use filters to reduce downloads
3. Try different times

### Page format not supported

**Cause:** HTML structure not recognized.

**Workaround:**
1. Download manually
2. Process locally
3. Report issue with URL format

## File Operation Issues

### "Permission denied"

**Cause:** No write access to destination.

**Solutions:**
1. Check destination permissions
2. Run as Administrator (Windows)
3. Use different destination

### "No space left on device"

**Cause:** Destination disk full.

**Solutions:**
1. Free up space
2. Use `--link` to save space
3. Use different destination

### Symlinks not working

**Cause:** Platform limitations.

**Solutions:**
- Windows: Requires Admin or Developer Mode
- Cross-filesystem: Use `--hardlink` or copy
- Network drives: Use copy mode

### Files not appearing in destination

**Cause:** Dry run mode (default).

**Solution:** Add `--commit` to actually copy files.

## Output Issues

### Selection log missing

**Cause:** Dry run mode or error during processing.

**Solution:** Run with `--commit` to generate logs.

### Wrong files in output

**Cause:** Previous run's files still present.

**Note:** Destination is NOT cleared automatically.

**Solution:** Manually clear destination before running.

## Performance Issues

### Processing is slow

**Causes and solutions:**
1. **Large DAT files:** Use `--no-dat`
2. **Verification:** Use `--no-verify`
3. **Many systems:** Process one at a time
4. **Network source:** Use local copy

### High memory usage

**Cause:** Large DAT files loaded in memory.

**Solution:** Process fewer systems at once.

### Script hangs

**Cause:** Network timeout or large file.

**Solution:** Press Ctrl+C to cancel, then retry with smaller scope.

## Getting Help

### Enable verbose output

```shell
python retro-refiner.py -s /roms --verbose
```

### Check selection logs

Look at `_selection_log.txt` in each system folder for details.

### Report an issue

Include:
1. Command used
2. Error message
3. Relevant portion of verbose output
4. System information (OS, Python version)

Submit at: https://github.com/atkins/retro-refiner/issues
