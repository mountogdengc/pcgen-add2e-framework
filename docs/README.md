# AD&D 2e Framework for PCGen

A homebrew plugin for PCGen 6.08.00RC10 providing a complete AD&D 2nd Edition game mode and dataset, pre-populated with mechanical data from For Gold & Glory (OGC).

## Installation

1. Download or clone this repository
2. Copy `system/gameModes/adnd2e/` into your PCGen `system/gameModes/` directory
3. Copy `data/adnd2e/` into your PCGen `data/` directory
4. Launch PCGen, select "AD&D 2e" as the game mode
5. Load the "AD&D 2e Framework" source

## What's Included

- Custom AD&D 2e game mode with THAC0, descending AC display, 5 saving throws
- 7 PC races (Human, Dwarf, Elf, Gnome, Half-Elf, Halfling, Half-Orc)
- 9 base classes (Fighter, Paladin, Ranger, Cleric, Druid, Mage, Illusionist, Thief, Bard)
- 13 multiclass combinations + Psionicist skeleton
- 385+ spells (Wizard L1-9, Illusionist L1-7, Cleric L1-7, Druid L1-7)
- Complete weapon, armor, and equipment tables
- 80+ monsters from the FG&G bestiary
- Non-weapon proficiency system
- Weapon proficiency slot system
- Thief skills, Turn Undead, Percentile Strength
- Magic item enhancement framework
- Psionics scaffolding (ready for user content)

## Adding Your Own Content

Add entries to existing LST files following the established format, or create new LST files and reference them in the PCC.

To override default values without editing original files, use .MOD entries:
```
Dwarf.MOD    BONUS:STAT|CON|1    BONUS:STAT|CHA|-1
```

## Data Source

Mechanical data is from For Gold & Glory by Justen Brown, published as Open Game Content under the OGL. The free PDF is available at DriveThruRPG.

## License

This project is licensed under the Open Game License v1.0a. See LICENSE for details.
