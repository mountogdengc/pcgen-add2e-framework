# PCGen AD&D 2e Framework — Design Specification

**Date:** 2026-04-14
**Target:** PCGen 6.08.00RC10
**Status:** Draft

## Overview

A homebrew plugin for PCGen providing a complete AD&D 2nd Edition game mode and dataset. Pre-populated with mechanical data from For Gold & Glory (FG&G), an AD&D 2e retroclone published entirely as Open Game Content under the OGL. Users can adjust values from their own source books.

No existing PCGen dataset covers AD&D 2e or For Gold & Glory. The OSRIC game mode (AD&D 1e) serves as a structural reference, but all files are written fresh for 2e.

## Repository Structure

```
pcgen-add2e-framework/
├── system/
│   └── gameModes/
│       └── adnd2e/
│           ├── miscinfo.lst
│           ├── statsandchecks.lst
│           ├── level.lst
│           ├── load.lst
│           ├── equipmentslots.lst
│           ├── sizeAdjustment.lst
│           ├── rules.lst
│           ├── codeControl.lst
│           ├── pointbuymethods.lst
│           └── tips.lst
├── data/
│   └── adnd2e/
│       └── fgg_core/
│           ├── fgg__campaign.pcc
│           ├── OGL.txt
│           ├── fgg__stats.lst
│           ├── fgg__saves.lst
│           ├── fgg__align.lst
│           ├── fgg_races.lst
│           ├── fgg_classes.lst
│           ├── fgg_abilities.lst
│           ├── fgg_abilitycategories.lst
│           ├── fgg_skills.lst
│           ├── fgg_spells.lst
│           ├── fgg_equipment.lst
│           ├── fgg_equipmods.lst
│           ├── fgg_weaponprofs.lst
│           ├── fgg_armorprofs.lst
│           ├── fgg_shieldprofs.lst
│           ├── fgg_languages.lst
│           ├── fgg_deities.lst
│           ├── fgg_domains.lst
│           ├── fgg_templates.lst
│           ├── fgg_kits.lst
│           ├── fgg_biosettings.lst
│           ├── fgg_companionmods.lst
│           └── fgg_monsters.lst
├── docs/
│   └── README.md
└── LICENSE
```

### Naming Conventions

- `fgg_` prefix on all data files to attribute the source (For Gold & Glory).
- Double-underscore `fgg__` for system-level definition files (stats, saves, alignment) — PCGen convention for files loaded via system tags.
- `fgg_core/` directory leaves room for future supplement modules.

## Game Mode Mechanics

### THAC0 / Combat

PCGen uses ascending BAB internally. THAC0 is handled as a display conversion:

- Define `THAC0` as a variable: `THAC0 = 20 - BAB`
- Each class sets BAB per level via `BONUS:COMBAT|BAB|<value>|TYPE=Base.REPLACE`
- Four THAC0 progression groups:
  - **Warriors** (Fighter/Paladin/Ranger): +1 per level (THAC0 20 at L1, 1 at L20)
  - **Priests** (Cleric/Druid): +2 every 3 levels
  - **Rogues** (Thief/Bard): +1 every 2 levels
  - **Wizards** (Mage/Illusionist): +1 every 3 levels
- Output sheets display THAC0, not BAB
- Fighter multiple attacks: 3/2 at level 7, 2/1 at level 13

### Armor Class

- Internally ascending (PCGen engine requirement), displayed as descending
- Base AC = 10 (unarmored), armor provides ascending bonuses internally
- Display conversion: `DisplayAC = 20 - InternalAC`
- DEX AC modifier applied per FG&G Dexterity table (Table 1.2)
- Shield bonus adds to AC as a separate modifier

### Saving Throws

Five categories defined in `fgg__saves.lst`:

1. Paralyzation/Poison/Death
2. Rod/Staff/Wand
3. Petrification/Polymorph
4. Breath Weapon
5. Spell

Each class sets save values per level via `BONUS:SAVE|BASE.<save>|<value>`. Values are from the FG&G saving throw tables (Chapter 3). In 2e saves are "roll this number or higher on d20 to save," stored internally as the target number.

Wisdom modifier applies to saves vs. spells (per FG&G Table 1.5).

### Ability Scores

Standard 6 stats (STR, DEX, CON, INT, WIS, CHA), range 3-18 (19 for some racial maximums).

**Percentile Strength:** A separate `ABILITYCATEGORY` called "Exceptional Strength." Only available when STR = 18 and class is in the Warrior group. Ranges: 18/01-18/50, 18/51-18/75, 18/76-18/90, 18/91-18/99, 18/00. Each range provides different hit/damage/weight bonuses per FG&G Table 1.1.

All modifier tables from FG&G encoded as `BONUS:VAR` with `PRESTAT` prerequisites:

- **Strength:** Hit bonus, damage bonus, weight allowance, force doors %, bend bars %
- **Dexterity:** Surprise modifier, missile attack modifier, AC modifier
- **Constitution:** HP bonus per die, system shock %, resurrection survival %, poison save bonus
- **Intelligence:** Bonus languages, max spell level, learn spell %, max spells per level
- **Wisdom:** Mental defense modifier, bonus priest spells, spell failure %
- **Charisma:** Max henchmen, loyalty modifier, reaction modifier

### XP / Leveling

- `level.lst` defines a generic global formula (PCGen requires one)
- Each class overrides with its own XP table via an `XPRequired` variable set at each level
- Per-class XP values from FG&G Chapter 11 / Class tables (Chapter 3):
  - Fighter, Paladin, Ranger, Cleric, Druid, Mage, Illusionist, Thief, Bard
  - Each has unique XP thresholds and post-cap increments

### Stat Generation Methods

Defined in `pointbuymethods.lst`:

- 3d6 in order
- 3d6 arrange to taste
- 4d6 drop lowest, arrange to taste
- Point buy (optional house rule)

## Races

Seven races from FG&G Chapter 2, all OGC:

| Race | Adjustments | Size | Move | Key Racial Abilities |
|------|------------|------|------|---------------------|
| Human | None | M | 12 | Dual-class eligible, no level limits |
| Dwarf | +1 CON, -1 DEX | S | 6 | Infravision 60', save bonuses vs. magic/poison, detect stonework |
| Elf | +1 DEX, -1 CON | M | 12 | Infravision 60', resist sleep/charm, detect secret doors |
| Gnome | +1 INT, -1 WIS | S | 6 | Infravision 60', save bonuses vs. magic, detect underground |
| Half-Elf | None | M | 12 | Infravision 30', partial sleep/charm resistance, detect secret doors |
| Halfling | +1 DEX, -1 STR | S | 6 | Save bonuses vs. magic/poison, surprise bonus, limited infravision |
| Half-Orc | +1 STR/+1 CON, -2 CHA | M | 12 | Infravision 60' |

Each race defines:

- Ability score min/max ranges (per FG&G Table 2.2)
- Racial abilities as entries in `fgg_abilities.lst`
- Permitted class list and level limits per class (from FG&G Table 2.3)
- Thief skill racial adjustments
- Automatic and bonus languages
- Age/height/weight ranges in `fgg_biosettings.lst`

### Level Limits

Implemented as **warnings, not hard blocks**:

- A `LevelLimit` variable tracks the cap per race/class combo
- When a character exceeds the limit, a `DESC:` warning displays on the character sheet
- Advancement is NOT prevented — the DM decides whether to enforce limits
- This matches the user's preference for "warn but don't stop"

### Race/Class Restrictions

Same philosophy: illegal race/class combinations generate warnings but don't prevent selection. The framework respects DM authority to override standard rules.

## Classes

### Base Classes (from FG&G Chapter 3)

| Class | Group | HD | THAC0 Group | WP Init/Rate | NWP Init/Rate |
|-------|-------|----|-------------|--------------|---------------|
| Fighter | Warrior | d10 | Warrior | 4 / +1 per 3 | 3 / +1 per 3 |
| Paladin | Warrior | d10 | Warrior | 4 / +1 per 3 | 3 / +1 per 3 |
| Ranger | Warrior | d10 | Warrior | 4 / +1 per 3 | 3 / +1 per 3 |
| Cleric | Priest | d8 | Priest | 2 / +1 per 4 | 4 / +1 per 3 |
| Druid | Priest | d8 | Priest | 2 / +1 per 4 | 4 / +1 per 3 |
| Mage | Wizard | d4 | Wizard | 1 / +1 per 6 | 4 / +1 per 3 |
| Illusionist | Wizard | d4 | Wizard | 1 / +1 per 6 | 4 / +1 per 3 |
| Thief | Rogue | d6 | Rogue | 2 / +1 per 4 | 3 / +1 per 4 |
| Bard | Rogue | d6 | Rogue | 2 / +1 per 4 | 3 / +1 per 4 |

Each class defines:

- Ability score minimums (from FG&G Table 3.1) as `PRESTAT:` warnings (not blocks)
- Saving throw progression (per FG&G class tables)
- THAC0/BAB progression
- Hit die
- Weapon and armor proficiency restrictions
- Spell progression (for spellcasters) via `CAST:` tags
- Class-specific abilities granted at appropriate levels
- XP table via `XPRequired` variable

### Multiclassing (Demihuman Only)

Defined as separate class entries (e.g., `Fighter/Thief`, `Fighter/Mage`, `Cleric/Mage`):

- Available combos per race from FG&G tables
- XP split evenly between component classes
- HP averaged between classes
- Best saving throw from component classes used
- Armor restrictions follow most restrictive class
- Warnings (not blocks) for non-standard race/combo pairings

### Dual-Classing (Human Only)

Modeled via templates:

- Template locks old class abilities (dormancy period)
- Old class abilities reactivate when new class level exceeds old class level
- Prerequisites: minimum 15 in prime requisite of old class, minimum 17 in prime requisite of new class

## Class-Specific Systems

### Thief Skills

Eight skills, each tracked as a separate percentage variable:

| Skill | Base L1 |
|-------|---------|
| Pick Pockets | varies by level (FG&G Table 3.15) |
| Open Locks | varies by level |
| Find/Remove Traps | varies by level |
| Move Silently | varies by level |
| Hide in Shadows | varies by level |
| Detect Noise | varies by level |
| Climb Walls | varies by level |
| Read Languages | varies by level |

Modifiers applied additively:

- **Racial adjustments:** per FG&G racial modifier table
- **DEX adjustments:** per FG&G DEX/thief skill table
- **Armor penalties:** no armor/leather = no penalty; studded leather = penalties to most skills; heavier armor = severe penalties
- Bard receives a subset at reduced progression

Implemented as abilities with `BONUS:VAR` at each class level.

### Turn Undead

Full FG&G Table 8.7 encoded:

- Clerics turn undead starting at level 1
- Paladins turn as a cleric 2 levels lower (starting at level 3)
- Evil clerics command/rebuke instead of turn (alignment-based toggle)
- Results: number needed on d20, T (auto-turn), D (auto-destroy), — (cannot turn)
- Undead creatures tagged with a Turn Undead type for cross-reference in `fgg_monsters.lst`

### Backstab

Thief backstab damage multiplier scales with level:

- Levels 1-4: x2
- Levels 5-8: x3
- Levels 9-12: x4
- Levels 13+: x5

Modeled as an ability with level-dependent `BONUS:VAR`.

### Fighter Multiple Attacks

- Levels 1-6: 1 attack per round
- Levels 7-12: 3/2 attacks per round
- Levels 13+: 2 attacks per round

## Proficiency System

### Weapon Proficiencies

Slot-based pool via `ABILITYCATEGORY:Weapon Proficiencies`:

| Class Group | Initial Slots | Gain Rate | Non-Prof Penalty |
|-------------|--------------|-----------|-----------------|
| Warrior | 4 | +1 / 3 levels | -2 |
| Priest | 2 | +1 / 4 levels | -3 |
| Rogue | 2 | +1 / 4 levels | -3 |
| Wizard | 1 | +1 / 6 levels | -5 |

- Each weapon proficiency is a selectable ability
- Weapon specialization: Fighter-only, costs 1 additional slot, grants +1 hit / +2 damage
- Double specialization at higher levels (optional house rule in `rules.lst`)

### Non-Weapon Proficiencies

Modeled as skills in `fgg_skills.lst`:

- Slot-based pool via `ABILITYCATEGORY:Non-Weapon Proficiencies`
- Initial slots based on Intelligence (per FG&G Table 1.4)
- Gain rate: +1 every 3-4 levels by class group
- Each NWP has: associated ability score, check modifier, number of slots to learn
- Categories: General (all), Warrior, Priest, Rogue, Wizard
- Class group determines which categories are accessible (cross-group costs extra slots)

## Equipment

### Weapons (from FG&G Chapter 7, OGC)

All melee and ranged weapons with:

- Damage vs. Small/Medium and vs. Large (2e-specific dual damage)
- Speed factor (as a variable, for optional initiative rules)
- Weight, cost
- Type: Slashing, Piercing, Bludgeoning
- Weapon size and hands required
- Rate of fire (ranged weapons)
- Range increments (ranged weapons)

### Armor (from FG&G Chapter 7, OGC)

All armor types with:

- AC value (stored ascending internally, displayed descending)
- Weight, cost
- Movement rate adjustment
- Thief skill penalties
- Class restrictions via armor proficiency system

### General Gear

Adventuring equipment, containers, mounts, tack — from FG&G Chapter 7.

### Magic Item Framework

`fgg_equipmods.lst` provides:

- Enhancement bonuses (+1 through +5) for weapons and armor
- Modifier types for any stat: ability scores, saves, AC, THAC0, skills, HP, movement, etc.
- Template entries for: potions, scrolls, wands, rods, staves, rings, miscellaneous magic
- Specific named items left for users to add from their campaign
- Examples: Gauntlets of Ogre Power (`BONUS:STAT|STR|18|TYPE=Enhancement`), Ring of Protection (`BONUS:COMBAT|AC|1|TYPE=Deflection`)

Magic items can modify any character stat through PCGen's `BONUS:` tag system. The framework ensures all relevant bonus types are defined.

## Spells

### Organization

From FG&G Appendix A, all OGC:

- **Wizard spells:** Levels 1-9 (Mage list)
- **Illusionist spells:** Levels 1-7 (separate list)
- **Priest spells:** Levels 1-7 (Cleric list)
- **Druid spells:** Levels 1-7 (separate list)

### Spell Entry Format

Each spell includes:

- Name, class(es)/level
- School (wizard) or Sphere (priest)
- Components (V, S, M)
- Casting time
- Range, area of effect, duration
- Saving throw
- Description (brief mechanical summary, not full book text)

### Spell Memorization

Vancian system handled by PCGen's `CAST:` tags on each class:

- Defines spell slots available per class level
- Bonus spells for high Wisdom (priests) per FG&G Table 1.5
- Learn spell chance for Wizards based on Intelligence (FG&G Table 1.4)
- Max spells per level for Wizards based on Intelligence

### Priest Spheres

Priests access spells by sphere. Modeled via class spell lists:

- Clerics: major access to certain spheres, minor access to others (per FG&G)
- Druids: different sphere access list
- Sphere restrictions limit which priest spells appear on each class's available list

## Monsters

### Bestiary (from FG&G Appendix C, ~140+ creatures, all OGC)

Each creature modeled as a race entry in `fgg_monsters.lst`:

- Hit Dice (via `MONSTERCLASS:`)
- Armor Class (descending display)
- THAC0
- Movement rate(s)
- Number of attacks and damage per attack
- Special attacks and defenses (as abilities)
- Size, intelligence range, alignment
- XP value
- Creature type via `RACETYPE:` (Undead, Dragon, Giant, Humanoid, etc.)

Undead creatures tagged with Turn Undead category for cross-reference with the turn undead table.

Users can add monsters from their own Monster Manual or other sources.

## Psionics Scaffolding

Framework structure for psionics, ready for user content:

### Variables

- `PSP` — Psionic Strength Points (resource pool)
- `MAC` — Mental Armor Class (descending display, same pattern as regular AC)
- `MTHAC0` — Mental THAC0 (descending display)

### Class

- `Psionicist` class entry in `fgg_classes.lst` (skeleton — users fill from their books)
- HD, THAC0 group, save progression defined
- PSP progression left for users to fill

### Ability Categories

- `ABILITYCATEGORY:Psionic Sciences` — major psionic powers
- `ABILITYCATEGORY:Psionic Devotions` — minor psionic powers
- Five disciplines: Clairsentience, Psychokinesis, Psychometabolism, Psychoportation, Telepathy

### Wild Talent

- Template in `fgg_templates.lst` that grants a random psionic devotion
- Any character may have Wild Talent (per DM discretion)

### Content

All specific psionic power entries left empty — users add from The Complete Psionics Handbook or other sources.

## Templates

### Dual-Class Template

- Applied when a human character dual-classes
- Locks old class abilities (sets dormancy flag)
- Old class abilities reactivate when new class level exceeds old
- Tracks old class name and level

### Creature Templates

Framework entries for:

- Lycanthrope (modifies race, adds alternate form)
- Undead (modifies hit die, adds immunities)
- Users extend with their own templates

## Companion/Follower System

- Ranger animal companions (via `COMPANIONLIST`)
- Paladin war horse
- Wizard familiars (with stat modifications via `COMPANIONMOD`)
- High-level followers for Fighters, Paladins, Rangers (name-level, 9th+)

## House Rules

Toggleable options in `rules.lst`:

- Weapon specialization (Fighter only vs. all warriors)
- Critical hits / fumbles
- Individual initiative with weapon speed factor
- Level limit enforcement (hard block vs. warning only)
- Point buy stat generation

## Licensing & Attribution

### OGL Compliance

- `OGL.txt` contains the full Open Game License v1.0a text
- `LICENSE` at repo root duplicates for visibility

### Section 15 Copyright Notice Chain

```
Open Game License v 1.0a Copyright 2000, Wizards of the Coast, Inc.
System Reference Document Copyright 2000, Wizards of the Coast, Inc.;
  Authors Jonathan Tweet, Monte Cook, Skip Williams,
  based on original material by E. Gary Gygax and Dave Arneson.
OSRIC Copyright 2006-2008, Stuart Marshall, adapting material
  prepared by Matthew J. Finch.
For Gold & Glory Copyright 2015, Justen Brown.
PCGen AD&D 2e Framework Copyright 2026, pcgen-add2e-framework contributors.
```

### Content Declaration

- All mechanical data: Open Game Content, sourced from For Gold & Glory
- File structure and PCGen implementation: original work, declared OGC
- No Product Identity in this framework
- The trademark "For Gold & Glory" is not used in campaign/display names

### PCC Metadata

```
CAMPAIGN:AD&D 2e Framework
GAMEMODE:adnd2e
BOOKTYPE:Core
ISOGL:YES
SOURCELONG:For Gold and Glory
SOURCESHORT:FGG
```

## Installation

Users copy two directories into their PCGen 6.08.00RC10 installation:

1. `system/gameModes/adnd2e/` into `<pcgen>/system/gameModes/`
2. `data/adnd2e/` into `<pcgen>/data/`

Then select "AD&D 2e Framework" as the game mode and load the source in PCGen.

## Extensibility

### Adding Content from Books

Users add entries to the LST files following the established format:

- New races: add lines to `fgg_races.lst` (or create a new LST referenced by PCC)
- New classes: add to `fgg_classes.lst`
- New spells: add to `fgg_spells.lst`
- New monsters: add to `fgg_monsters.lst`
- New equipment: add to `fgg_equipment.lst`

### Overriding FG&G Defaults

Users can create separate LST files with `.MOD` entries to override any value:

```
Dwarf.MOD    BONUS:STAT|CON|1    BONUS:STAT|CHA|-1
```

This changes the dwarf's adjustment without editing the original file.

### Future Modules

The `fgg_core/` directory structure supports adding supplemental modules:

- `data/adnd2e/fgg_supplements/` — additional source books
- `data/adnd2e/my_campaign/` — user's campaign-specific content
- Each module has its own PCC file and can depend on `fgg_core`
