# Supported Systems: 145 Consoles, Handhelds, Computers & Arcade

Complete list of gaming systems supported by Retro-Refiner, including Nintendo (NES, SNES, N64, GameCube, Wii, Game Boy, GBA, DS), Sega (Genesis, Saturn, Dreamcast, Game Gear), Sony (PlayStation, PS2, PSP), Atari, NEC TurboGrafx, SNK Neo Geo, classic computers, and arcade (MAME, FinalBurn Neo).

Run `python retro-refiner.py --list-systems` for the most up-to-date list.

## Nintendo

### Home Consoles

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| NES / Famicom | `.nes` | nes, famicom, fc, nintendo | Yes |
| Famicom Disk System | `.fds` | fds, famicomdisksystem | Yes |
| SNES / Super Famicom | `.sfc`, `.smc` | snes, super-nes, superfamicom, sfc | Yes |
| Nintendo 64 | `.n64`, `.z64`, `.v64` | n64, nintendo64, nintendo-64 | Yes |
| Nintendo 64DD | `.ndd` | n64dd, 64dd | Yes |
| GameCube | `.gcm`, `.gcz`, `.rvz`, `.iso` | gamecube, gc, ngc | No |
| Wii | `.wbfs`, `.wia`, `.rvz`, `.iso` | wii | No |
| Nintendo Switch | `.nsp`, `.xci` | switch, nx | No |

### Handhelds

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| Game Boy | `.gb` | gameboy, gb, dmg | Yes |
| Game Boy Color | `.gbc` | gameboy-color, gbc, gameboycolor | Yes |
| Game Boy Advance | `.gba` | gba, gameboyadvance | Yes |
| Nintendo DS | `.nds`, `.dsi` | nds, ds, nintendods | Yes |
| Nintendo 3DS | `.3ds`, `.cia` | 3ds, nintendo3ds | No |
| Virtual Boy | `.vb`, `.vboy` | virtualboy, vboy, vb | Yes |
| Pokemon Mini | `.min` | pokemini, pokemonmini | Yes |

## Sega

### Home Consoles

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| SG-1000 | `.sg`, `.sc` | sg1000, sg-1000 | Yes |
| Master System | `.sms` | mastersystem, sms, ms | Yes |
| Genesis / Mega Drive | `.md`, `.gen`, `.smd`, `.bin` | genesis, megadrive, mega-drive, md | Yes |
| Sega CD / Mega CD | `.cue`, `.chd`, `.iso` | segacd, megacd, scd | Yes (Redump) |
| Sega 32X | `.32x` | sega32x, 32x | Yes |
| Saturn | `.cue`, `.chd`, `.iso` | saturn, ss, segasaturn | Yes (Redump) |
| Dreamcast | `.gdi`, `.cdi`, `.chd` | dreamcast, dc | Yes (Redump) |

### Handhelds

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| Game Gear | `.gg` | gamegear, gg | Yes |
| Sega Pico | `.pco` | segapico, pico | Yes |

## Sony

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| PlayStation | `.cue`, `.chd`, `.iso`, `.bin` | psx, ps1, playstation, psone | Yes (Redump) |
| PlayStation 2 | `.iso`, `.chd` | ps2, playstation2 | Yes (Redump) |
| PlayStation 3 | `.iso` | ps3, playstation3 | No |
| PSP | `.pbp`, `.cso`, `.iso` | psp | Yes |
| PS Vita | `.vpk` | psvita, vita | Yes |

## Atari

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| Atari 2600 | `.a26`, `.bin` | atari2600, vcs, 2600 | Yes |
| Atari 5200 | `.a52`, `.bin` | atari5200, 5200 | Yes |
| Atari 7800 | `.a78`, `.bin` | atari7800, 7800 | Yes |
| Atari 800/XL/XE | `.atr`, `.xex`, `.a8`, `.atx` | atari800, atari8bit, a800 | Yes |
| Atari ST | `.st`, `.stx`, `.msa` | atarist, st | Yes |
| Atari Jaguar | `.j64`, `.jag`, `.rom` | atarijaguar, jaguar | Yes |
| Atari Jaguar CD | `.cue`, `.chd` | atarijaguarcd, jaguarcd | Yes (Redump) |
| Atari Lynx | `.lnx` | atarilynx, lynx | Yes |

## NEC

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| TurboGrafx-16 / PC Engine | `.pce`, `.sgx` | tg16, pcengine, pce, turbografx | Yes |
| TurboGrafx-CD / PC Engine CD | `.cue`, `.chd` | tgcd, pcecd, turbografxcd | Yes (Redump) |
| PC-FX | `.cue`, `.chd` | pcfx | Yes (Redump) |
| SuperGrafx | `.sgx` | supergrafx | Yes |

## SNK

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| Neo Geo | `.neo` | neogeo, ng | Yes |
| Neo Geo CD | `.cue`, `.chd` | neogeocd, ngcd | Yes (Redump) |
| Neo Geo Pocket | `.ngp` | ngp, neogeopocket | Yes |
| Neo Geo Pocket Color | `.ngc`, `.ngpc` | ngpc, neogeopocketcolor | Yes |

## Computers

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| Commodore 64 | `.d64`, `.t64`, `.prg`, `.crt`, `.tap` | c64, commodore64, commodore-64 | Yes |
| Amiga | `.adf`, `.adz`, `.ipf`, `.lha` | amiga | No |
| ZX Spectrum | `.tap`, `.tzx`, `.z80`, `.sna` | zxspectrum, spectrum, zx | Yes |
| Amstrad CPC | `.dsk`, `.cdt`, `.sna` | amstradcpc, cpc, amstrad | Yes |
| MSX | `.mx1`, `.rom`, `.cas` | msx | Yes |
| MSX2 | `.mx2` | msx2 | Yes |
| PC-88 | `.d88` | pc88, pc-88 | No |
| PC-98 | `.hdi`, `.fdi` | pc98, pc-98 | No |
| Sharp X68000 | `.dim`, `.xdf` | x68000, x68k | No |
| FM Towns | `.cue`, `.chd` | fmtowns | No |
| Apple II | `.dsk`, `.nib`, `.woz` | apple2, appleii, apple-2 | No |
| TRS-80 | `.dsk`, `.cas` | trs80, trs-80 | No |

## Other Systems

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| ColecoVision | `.col` | colecovision, coleco | Yes |
| Intellivision | `.int`, `.bin` | intellivision, intv | Yes |
| Vectrex | `.vec`, `.bin` | vectrex | Yes |
| Magnavox Odyssey 2 | `.o2`, `.bin` | odyssey2, videopac, odyssey | Yes |
| Fairchild Channel F | `.fcf`, `.bin` | channelf, fairchild | Yes |
| 3DO | `.iso`, `.chd` | 3do | Yes (Redump) |
| WonderSwan | `.ws` | wonderswan | Yes |
| WonderSwan Color | `.wsc` | wonderswan-color, wonderswancolor | Yes |
| Watara Supervision | `.sv` | supervision, watara | Yes |
| Epoch Game Pocket | `.gpc` | gamepocket | No |

## Arcade

| System | Extensions | Folder Aliases | DAT Available |
|--------|------------|----------------|---------------|
| MAME | `.zip` | mame, arcade | Yes (MAME DAT) |
| FinalBurn Neo | `.zip` | fbneo, fba, finalburn | Yes (FBNeo DAT) |
| CPS1 | `.zip` | cps1 | Yes (via MAME) |
| CPS2 | `.zip` | cps2 | Yes (via MAME) |
| CPS3 | `.zip` | cps3 | Yes (via MAME) |
| Naomi | `.zip`, `.chd` | naomi | Yes (via MAME) |
| TeknoParrot | `.zip`, `.7z` | teknoparrot, tp | Yes (GitHub) |

See [TeknoParrot](TeknoParrot) for modern arcade filtering with version deduplication and platform filtering.

## Extension Reference

### Cartridge-Based Extensions

| Extension | Systems |
|-----------|---------|
| `.nes` | NES |
| `.fds` | Famicom Disk System |
| `.sfc`, `.smc` | SNES |
| `.n64`, `.z64`, `.v64` | Nintendo 64 |
| `.gb` | Game Boy |
| `.gbc` | Game Boy Color |
| `.gba` | Game Boy Advance |
| `.nds` | Nintendo DS |
| `.md`, `.gen`, `.smd` | Genesis |
| `.sms` | Master System |
| `.gg` | Game Gear |
| `.pce` | TurboGrafx-16 |
| `.ngp`, `.ngc` | Neo Geo Pocket |

### Disc-Based Extensions

| Extension | Systems |
|-----------|---------|
| `.iso` | Various (PSX, PS2, Saturn, etc.) |
| `.cue` | CD images with cue sheets |
| `.chd` | Compressed disc images (MAME format) |
| `.gdi` | Dreamcast |
| `.cdi` | Dreamcast (DiscJuggler) |
| `.pbp` | PSP (EBOOT format) |
| `.cso` | PSP (compressed ISO) |
| `.wbfs` | Wii |

### Computer Extensions

| Extension | Systems |
|-----------|---------|
| `.d64` | Commodore 64 |
| `.adf` | Amiga |
| `.tap`, `.tzx` | ZX Spectrum |
| `.dsk` | Amstrad CPC, Apple II |
| `.st`, `.stx` | Atari ST |

## Adding Custom Systems

To add support for a new system, edit `retro-refiner.py`:

### Add extension mapping
```python
EXTENSION_TO_SYSTEM = {
    '.newext': 'newsystem',
    # ...
}
```

### Add folder alias
```python
FOLDER_ALIASES = {
    'newsystemfolder': 'newsystem',
    # ...
}
```

### Add to KNOWN_SYSTEMS
```python
KNOWN_SYSTEMS = {
    # ...
    'newsystem',
}
```
