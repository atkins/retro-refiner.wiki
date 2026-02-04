# Japanese to English ROM Title Mappings (315+ Games)

Retro-Refiner includes 315+ title mappings to correctly group Japanese and English regional variants of the same game. Maps titles like Rockman→Mega Man, Pocket Monsters→Pokemon, Akumajou Dracula→Castlevania, and more.

## How Mappings Work

When a ROM filename is parsed, the title goes through normalization:

1. Convert to lowercase
2. Remove punctuation
3. Convert Roman numerals to Arabic (III → 3)
4. Apply title mappings

Example:
```
"Pocket Monsters Aka (Japan).zip"
  → base_title: "Pocket Monsters Aka"
  → normalized: "pocket monsters aka"
  → mapped: "pokemon red version"
```

This allows Japanese and English versions to be grouped together.

## Pokemon Series

| Japanese Title | English Title |
|---------------|---------------|
| Pocket Monsters Aka | Pokemon Red Version |
| Pocket Monsters Ao | Pokemon Blue Version |
| Pocket Monsters Midori | Pokemon Green Version |
| Pocket Monsters Pikachu | Pokemon Yellow Version |
| Pocket Monsters Kin | Pokemon Gold Version |
| Pocket Monsters Gin | Pokemon Silver Version |
| Pocket Monsters Crystal | Pokemon Crystal Version |
| Pocket Monsters Ruby | Pokemon Ruby Version |
| Pocket Monsters Sapphire | Pokemon Sapphire Version |
| Pocket Monsters Emerald | Pokemon Emerald Version |
| Pocket Monsters FireRed | Pokemon FireRed Version |
| Pocket Monsters LeafGreen | Pokemon LeafGreen Version |
| Pocket Monsters Diamond | Pokemon Diamond Version |
| Pocket Monsters Pearl | Pokemon Pearl Version |
| Pocket Monsters Platinum | Pokemon Platinum Version |

## Mega Man / Rockman Series

### Classic Series

| Japanese Title | English Title |
|---------------|---------------|
| Rockman | Mega Man |
| Rockman 2 | Mega Man 2 |
| Rockman 3 | Mega Man 3 |
| Rockman 4 | Mega Man 4 |
| Rockman 5 | Mega Man 5 |
| Rockman 6 | Mega Man 6 |
| Rockman 7 | Mega Man 7 |
| Rockman 8 | Mega Man 8 |
| Rockman & Forte | Mega Man & Bass |

### X Series

| Japanese Title | English Title |
|---------------|---------------|
| Rockman X | Mega Man X |
| Rockman X2 | Mega Man X2 |
| Rockman X3 | Mega Man X3 |
| Rockman X4 | Mega Man X4 |
| Rockman X5 | Mega Man X5 |
| Rockman X6 | Mega Man X6 |

### Zero Series

| Japanese Title | English Title |
|---------------|---------------|
| Rockman Zero | Mega Man Zero |
| Rockman Zero 2 | Mega Man Zero 2 |
| Rockman Zero 3 | Mega Man Zero 3 |
| Rockman Zero 4 | Mega Man Zero 4 |

### Battle Network / EXE Series

| Japanese Title | English Title |
|---------------|---------------|
| Rockman EXE | Mega Man Battle Network |
| Rockman EXE 2 | Mega Man Battle Network 2 |
| Rockman EXE 3 | Mega Man Battle Network 3 |
| Rockman EXE 4 | Mega Man Battle Network 4 |
| Rockman EXE 5 | Mega Man Battle Network 5 |
| Rockman EXE 6 | Mega Man Battle Network 6 |

### World / Game Boy Series

| Japanese Title | English Title |
|---------------|---------------|
| Rockman World | Mega Man Dr Wilys Revenge |
| Rockman World 2 | Mega Man 2 |
| Rockman World 3 | Mega Man 3 |
| Rockman World 4 | Mega Man 4 |
| Rockman World 5 | Mega Man 5 |

## Legend of Zelda Series

| Japanese Title | English Title |
|---------------|---------------|
| Zelda no Densetsu | Legend of Zelda |
| Zelda no Densetsu Triforce | Legend of Zelda A Link to the Past |
| Zelda no Densetsu Yume wo Miru Shima | Legend of Zelda Links Awakening |
| Zelda no Densetsu Toki no Ocarina | Legend of Zelda Ocarina of Time |
| Zelda no Densetsu Majoras Mask | Legend of Zelda Majoras Mask |
| Zelda no Densetsu Fushigi no Boushi | Legend of Zelda Minish Cap |

### Classic NES / Famicom Mini

| Japanese Title | English Title |
|---------------|---------------|
| Famicom Mini Zelda no Densetsu | Classic NES Series Legend of Zelda |
| Famicom Mini Zelda no Densetsu 2 | Classic NES Series Zelda 2 Adventure of Link |

## Final Fantasy Series

Note: Japanese and US numbering differs for classic titles.

| Japanese Title | English Title |
|---------------|---------------|
| Final Fantasy | Final Fantasy |
| Final Fantasy 2 | Final Fantasy 2 |
| Final Fantasy 3 | Final Fantasy 3 |
| Final Fantasy 4 | Final Fantasy 2 (SNES) / Final Fantasy 4 (later) |
| Final Fantasy 5 | Final Fantasy 5 |
| Final Fantasy 6 | Final Fantasy 3 (SNES) / Final Fantasy 6 (later) |
| Final Fantasy 7 | Final Fantasy 7 |
| Final Fantasy Tactics | Final Fantasy Tactics |
| Final Fantasy Tactics Advance | Final Fantasy Tactics Advance |

## Castlevania / Akumajou Dracula

| Japanese Title | English Title |
|---------------|---------------|
| Akumajou Dracula | Castlevania |
| Dracula 2 | Castlevania 2 Simons Quest |
| Akumajou Densetsu | Castlevania 3 Draculas Curse |
| Akumajou Dracula X | Castlevania Dracula X |
| Dracula Densetsu | Castlevania Adventure |
| Dracula Densetsu 2 | Castlevania 2 Belmonts Revenge |
| Akumajou Dracula Circle of the Moon | Castlevania Circle of the Moon |
| Akumajou Dracula Harmony of Dissonance | Castlevania Harmony of Dissonance |
| Akumajou Dracula Aria of Sorrow | Castlevania Aria of Sorrow |

## Contra / Probotector Series

| Regional Title | Canonical Title |
|---------------|-----------------|
| Probotector | Contra |
| Probotector 2 | Super C |
| Super Probotector | Contra 3 Alien Wars |
| Contra Spirits | Contra 3 Alien Wars |
| Probotector (MD) | Contra Hard Corps |
| Contra Hard Corps (JP) | Contra Hard Corps |

## Street Fighter Series

| Japanese/Regional Title | English Title |
|------------------------|---------------|
| Street Fighter Zero | Street Fighter Alpha |
| Street Fighter Zero 2 | Street Fighter Alpha 2 |
| Street Fighter Zero 3 | Street Fighter Alpha 3 |
| Street Fighter 2 Dash | Street Fighter 2 Champion Edition |
| Street Fighter 2 Dash Turbo | Street Fighter 2 Turbo |
| Super Street Fighter 2 X | Super Street Fighter 2 Turbo |

## Dragon Quest / Dragon Warrior

| Japanese Title | English Title (Classic) |
|---------------|------------------------|
| Dragon Quest | Dragon Warrior |
| Dragon Quest 2 | Dragon Warrior 2 |
| Dragon Quest 3 | Dragon Warrior 3 |
| Dragon Quest 4 | Dragon Warrior 4 |
| Dragon Quest Monsters | Dragon Warrior Monsters |

## Mario / Donkey Kong Series

| Japanese Title | English Title |
|---------------|---------------|
| Super Donkey Kong | Donkey Kong Country |
| Super Donkey Kong 2 | Donkey Kong Country 2 |
| Super Donkey Kong 3 | Donkey Kong Country 3 |
| Donkey Kong GB | Donkey Kong Land |
| Super Mario USA | Super Mario Bros 2 |
| Super Mario Bros 2 (JP) | Super Mario Bros The Lost Levels |
| Super Mario Advance | Super Mario Advance |

## Kirby Series

| Japanese Title | English Title |
|---------------|---------------|
| Hoshi no Kirby | Kirbys Dream Land |
| Hoshi no Kirby 2 | Kirbys Dream Land 2 |
| Hoshi no Kirby 3 | Kirbys Dream Land 3 |
| Hoshi no Kirby Super Deluxe | Kirby Super Star |
| Kirby no Kirakira Kids | Kirbys Star Stacker |
| Kirby no Pinball | Kirbys Pinball Land |
| Kirby Bowl | Kirbys Dream Course |

## Fire Emblem Series

| Japanese Title | English Title |
|---------------|---------------|
| Fire Emblem Ankoku Ryu | Fire Emblem Shadow Dragon |
| Fire Emblem Gaiden | Fire Emblem Gaiden |
| Fire Emblem Monsho no Nazo | Fire Emblem Mystery of the Emblem |
| Fire Emblem Seisen no Keifu | Fire Emblem Genealogy of the Holy War |
| Fire Emblem Thracia 776 | Fire Emblem Thracia 776 |
| Fire Emblem Fuuin no Tsurugi | Fire Emblem Binding Blade |
| Fire Emblem Rekka no Ken | Fire Emblem |
| Fire Emblem Seima no Kouseki | Fire Emblem Sacred Stones |

## TMNT / Hero Turtles

| European Title | US Title |
|---------------|----------|
| Teenage Mutant Hero Turtles | Teenage Mutant Ninja Turtles |
| TMHT | TMNT |
| Hero Turtles | Ninja Turtles |

## Bomberman Series

| Japanese Title | English Title |
|---------------|---------------|
| Baku Bomberman | Bomberman 64 |
| Baku Bomberman 2 | Bomberman 64 The Second Attack |
| Bomberman Max | Bomberman Max Blue/Red Champion |
| Bomberman Story | Bomberman Tournament |

## Gradius / Nemesis Series

| Regional Title | Canonical Title |
|---------------|-----------------|
| Nemesis | Gradius |
| Nemesis 2 | Gradius 2 |
| Nemesis 3 | Gradius 3 |
| Gradius Galaxies | Gradius Advance |
| Gradius Generation | Gradius Advance |

## Other Notable Mappings

| Japanese/Regional | English |
|-------------------|---------|
| Goemon | Mystical Ninja |
| Parodius | Parodius |
| Twinbee | Twinbee |
| Puyo Puyo | Puyo Pop |
| Kunio | River City |
| Nekketsu | River City |
| Ganbare Goemon | Legend of the Mystical Ninja |
| Star Soldier | Star Soldier |
| Bonks Adventure | Bonks Adventure |
| PC Genjin | Bonk |

## Mapping File Structure

Title mappings are stored in `title_mappings.json`, organized by category:

```json
{
  "_meta": {
    "description": "Title mappings for regional game name normalization",
    "updated": "2025-02-02"
  },
  "pokemon": {
    "pocket monsters aka": "pokemon red version",
    "pocket monsters ao": "pokemon blue version"
  },
  "mega_man": {
    "rockman": "mega man",
    "rockman 2 dr wily no nazo": "mega man 2"
  }
}
```

**Notes:**
- Keys starting with `_` are metadata (ignored during loading)
- Titles should be lowercase with punctuation removed
- Roman numerals are converted to Arabic numbers (III → 3)
- Test with `--verbose` to verify mappings work

## Adding New Mappings Manually

Edit `title_mappings.json` directly:

```json
{
  "your_category": {
    "japanese normalized title": "english normalized title",
    "bokujou monogatari": "harvest moon"
  }
}
```

## Automated Mapping Discovery

The `update_mappings.py` tool helps discover new mappings by scanning ROM archives and DAT files.

### List Available Systems

```shell
python update_mappings.py --list-systems
```

Available systems: nes, snes, n64, gb, gbc, gba, nds, genesis, sms, gg, pce, psx, ps2, saturn, segacd

### Scan Myrient Archive

Scan No-Intro archives for cartridge-based systems:

```shell
python update_mappings.py --scan-myrient snes --suggest
```

Scan Redump archives for disc-based systems:

```shell
python update_mappings.py --scan-myrient psx --suggest
```

### Scan Custom Archive URL

```shell
python update_mappings.py --scan-url https://example.com/roms/ --suggest
```

### Scan Local DAT Files

```shell
python update_mappings.py --scan-dats /path/to/dat/directory --suggest
```

Supports both XML and ClrMamePro DAT formats from No-Intro and Redump.

### Save Suggestions to File

```shell
python update_mappings.py --scan-myrient gba --suggest --output suggestions.txt
```

### How It Works

1. **Fetches ROM listings** from archives or parses local DAT files
2. **Extracts region info** from filenames (USA, Europe, Japan, etc.)
3. **Normalizes titles** for comparison (lowercase, no punctuation, Roman → Arabic)
4. **Identifies regional pairs** where Japan and USA/Europe versions have different names
5. **Compares against existing mappings** to find new suggestions
6. **Outputs suggestions** in JSON-ready format

### Example Output

```
Scanning: https://myrient.erista.me/files/No-Intro/Nintendo%20-%20Game%20Boy%20Advance/
  Found 3847 files

42 suggested new mappings:
------------------------------------------------------------
  "bokujou monogatari": "harvest moon friends of mineral town",
  "densetsu no stafy": "legendary starfy",
  "rhythm tengoku": "rhythm heaven",
```

### Workflow for Updating Mappings

1. Run the tool to discover suggestions:
   ```shell
   python update_mappings.py --scan-myrient gba --suggest
   ```

2. Review suggestions for accuracy

3. Add verified mappings to `title_mappings.json` under appropriate category

4. Test with retro-refiner:
   ```shell
   python retro-refiner.py -s /path/to/roms --verbose
   ```
