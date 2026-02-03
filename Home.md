# Retro-Refiner: ROM Collection Manager & 1G1R Filter Tool

**Refine your ROM collection down to the essentials.**

Retro-Refiner is a free, open-source Python tool for filtering and organizing ROM collections. It implements the 1G1R (One Game, One ROM) philosophy—automatically selecting the best version of each game from No-Intro and Redump sets. Perfect for RetroArch, MiSTer, Raspberry Pi, Batocera, RetroPie, and other emulation setups. Works on Windows, macOS, and Linux with no dependencies.

## Quick Navigation

### Getting Started
- [[Installation]] - Requirements and setup
- [[Quick Start]] - Get up and running in minutes
- [[Examples]] - Myrient, local collections, filtering, and more
- [[Configuration]] - Config file options

### Reference
- [[Command Line Reference]] - All CLI options explained
- [[Supported Systems]] - 144 systems with extensions and aliases
- [[Title Mappings]] - 315+ regional name mappings

### Features
- [[Selection Algorithm]] - How ROM selection works
- [[Network Sources]] - HTTP/HTTPS archive support
- [[DAT Files]] - ROM verification system
- [[MAME and Arcade]] - Arcade filtering

### Help
- [[Troubleshooting]] - Common issues and solutions
- [[FAQ]] - Frequently asked questions

---

## Overview

Inspired by the [1G1R (One Game, One ROM)](https://unexpectedpanda.github.io/retool/retool-1g1r/) philosophy, Retro-Refiner automatically selects the single best version of each game—no duplicates, no clutter, just the ROMs you actually want to play.

### Key Features

| Feature | Description |
|---------|-------------|
| **144 Systems** | Nintendo, Sega, Sony, Atari, NEC, SNK, computers, arcade |
| **Network Support** | Fetch ROMs directly from HTTP/HTTPS servers |
| **Smart Selection** | One ROM per game, customizable language priority |
| **DAT Verification** | Validate against No-Intro checksums |
| **Safe by Default** | Dry run mode prevents accidental changes |
| **Flexible Output** | Copy, move, symlink, or hardlink |

### What It Does

1. **Scans** your ROM collection (local or network)
2. **Groups** regional variants of the same game
3. **Selects** the best version based on language priority (default: English first)
4. **Filters** out betas, demos, re-releases, compilations
5. **Copies** selected ROMs to a clean destination

### What It Doesn't Do

- Download ROMs from the internet (it fetches from YOUR sources)
- Include any copyrighted content
- Circumvent copy protection
- Make decisions you can't override

---

## Statistics

| Metric | Value |
|--------|-------|
| Systems supported | 144 |
| DAT files available | 102 |
| Folder aliases | 200+ |
| Title mappings | 315+ |
| File extensions | 90+ |

---

## Use Cases

- **RetroArch Setup** - Create clean ROM libraries for RetroArch with proper playlists
- **MiSTer FPGA** - Build curated sets for MiSTer cores
- **Raspberry Pi / RetroPie** - Optimize collections for limited storage
- **Batocera / Lakka** - Generate organized ROM folders with gamelist.xml
- **ROM Archiving** - Maintain verified No-Intro/Redump collections
- **Myrient Downloads** - Filter and download directly from Myrient archives

## Related Tools

Retro-Refiner complements other ROM management tools:

- **[Retool](https://unexpectedpanda.github.io/retool/)** - Full-featured 1G1R tool with GUI
- **[RomVault](https://www.romvault.com/)** - DAT-based ROM manager
- **[clrmamepro](https://mamedev.emulab.it/clrmamepro/)** - Classic ROM auditing tool

---

## License

MIT License - see [LICENSE](https://github.com/atkins/retro-refiner/blob/master/LICENSE)
