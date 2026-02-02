# Retro-Refiner Wiki

```
   ___  ___ _____  ___  ___        ___  ___ ___ ___ _  _ ___ ___
  | _ \| __|_   _|| _ \/ _ \  ___ | _ \| __| __|_ _| \| | __| _ \
  |   /| _|  | |  |   / (_) ||___||   /| _|| _| | || .` | _||   /
  |_|_\|___| |_|  |_|_\\___/      |_|_\|___|_| |___|_|\_|___|_|_\
```

**Distill your ROM collection down to the essentials.**

Retro-Refiner is a portable Python script that simplifies the generation of RetroArch-friendly ROM sets. Point it at large ROM archives—local or network—and it automatically selects the best English version of each game, filtering out the clutter.

## Quick Navigation

### Getting Started
- [[Installation]] - Requirements and setup
- [[Quick Start]] - Get up and running in minutes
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

Inspired by the [1G1R (One Game, One ROM)](https://wiki.recalbox.com/en/tutorials/utilities/rom-management/1g1r) philosophy, Retro-Refiner automatically selects the single best version of each game—no duplicates, no clutter, just the ROMs you actually want to play.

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

## License

MIT License - see [LICENSE](https://github.com/atkins/retro-refiner/blob/master/LICENSE)
