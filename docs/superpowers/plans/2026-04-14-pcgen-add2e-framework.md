# PCGen AD&D 2e Framework Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete PCGen 6.08.00RC10 homebrew plugin providing an AD&D 2nd Edition game mode and dataset, pre-populated with For Gold & Glory OGC mechanical data.

**Architecture:** Custom `adnd2e` game mode (10 system files) defining 2e mechanics (THAC0, 5 saves, percentile STR, descending AC display). Dataset (~25 LST files) referenced by a PCC manifest, populated with FG&G OGC data. THAC0/AC use ascending math internally with descending display conversion.

**Tech Stack:** PCGen 6.08.00RC10 LST/PCC data file format. Tab-delimited text files. No code — pure data definitions.

**References:**
- Design spec: `docs/superpowers/specs/2026-04-14-pcgen-add2e-framework-design.md`
- OSRIC game mode (structural reference): `github.com/PCGen/pcgen/tree/master/system/gameModes/OSRIC/`
- OSRIC dataset (structural reference): `github.com/PCGen/pcgen-newsources/tree/master/osric/knights_n_knaves/osric/`
- For Gold & Glory PDF (data source): freely available at DriveThruRPG/Internet Archive

**Important PCGen LST conventions:**
- Fields are TAB-separated (shown as literal tabs in code blocks)
- First field on each line is the entity name (no tag prefix)
- `#` begins a comment line
- Each `.lst` file starts with a SOURCE header line
- Pipe `|` separates list values within a tag
- Period `.` separates types within `TYPE:` tags

**Note on verification:** PCGen LST files are data, not code. The primary verification method is loading the dataset in PCGen 6.08.00RC10 and checking for parse errors in the log. Each task ends with a commit; verification against PCGen should be done at phase boundaries (after Tasks 1, 4, 8, 14, 18, 22).

---

## Phase 1: Game Mode Foundation

### Task 1: Create the adnd2e Game Mode

**Files:**
- Create: `system/gameModes/adnd2e/miscinfo.lst`
- Create: `system/gameModes/adnd2e/statsandchecks.lst`
- Create: `system/gameModes/adnd2e/level.lst`
- Create: `system/gameModes/adnd2e/load.lst`
- Create: `system/gameModes/adnd2e/equipmentslots.lst`
- Create: `system/gameModes/adnd2e/sizeAdjustment.lst`
- Create: `system/gameModes/adnd2e/rules.lst`
- Create: `system/gameModes/adnd2e/codeControl.lst`
- Create: `system/gameModes/adnd2e/pointbuymethods.lst`
- Create: `system/gameModes/adnd2e/tips.lst`

- [ ] **Step 1: Create `miscinfo.lst`**

This is the core game mode configuration. Defines AC types, weapon types, tabs, dice, roll methods, class types, and UI settings.

```
# AD&D 2e Game Mode - Core Configuration
# Based on For Gold & Glory (OGC)

LEVELMSG:Congratulations, you can advance with that much experience!
ACNAME:Armor Class
ACABREV:AC
HPNAME:Hit Points
HPABBREV:HP
BONUSSTACKS:Defense.Dodge.Circumstance.NotRanged.NotFlatFooted
CURRENCYUNIT:Gold Pieces
CURRENCYUNITABBREV:gp
DEFAULTUNITSET:Imperial
DEFAULTVARIABLEVALUE:NUMBER|0

# Tabs
TAB:SUMMARY	NAME:in_summary	CONTEXT:tabpages\tabsummary.html
TAB:RACE	NAME:in_race	CONTEXT:tabpages\tabraces.html
TAB:CLASS	NAME:in_class	CONTEXT:tabpages\tabclasses.html
TAB:SKILLS	NAME:in_skills	CONTEXT:tabpages\tabskills.html
TAB:FEATS	NAME:in_feats	CONTEXT:tabpages\tabfeatsandabilities.html
TAB:DOMAINS	NAME:in_domains	CONTEXT:tabpages\tabdomains.html
TAB:SPELLS	NAME:in_spells	CONTEXT:tabpages\tabspells.html
TAB:INVENTORY	NAME:in_inventory	CONTEXT:tabpages\tabinventory.html
TAB:PURCHASE	NAME:in_purchase	CONTEXT:tabpages\tabinventory.html
TAB:EQUIPPING	NAME:in_InfoEquipping	CONTEXT:tabpages\tabinventory.html
TAB:DESCRIPTION	NAME:in_descrip	CONTEXT:tabpages\tabdescription.html
TAB:COMPANIONS	NAME:in_companions	CONTEXT:tabpages\tabcompanions.html
TAB:TEMPMOD	NAME:in_InfoTempMod	CONTEXT:tabpages\tabtemporarybonuses.html

# Game Mode Identity
MENUENTRY:AD&D 2e
DISPLAYORDER:1
ALLOWEDMODES:adnd2e

# Combat
SHORTRANGE:30
RANGEPENALTY:-2
SQUARESIZE:5
BABMAXATT:4
BABATTCYC:5
BABMINVAL:1
WEAPONNONPROFPENALTY:-4

# Spells
SPELLBASEDC:10+SPELLLEVEL+BASESPELLSTAT
SPELLRANGE:CLOSE|floor(CASTERLEVEL/2)*5+25
SPELLRANGE:MEDIUM|(CASTERLEVEL*10)+100
SPELLRANGE:LONG|(CASTERLEVEL*40)+400

# Skills/Feats per level (NWP slots handled via ability pools, not this)
SKILLMULTIPLIER:4
BONUSFEATLEVELSTARTINTERVAL:0|0
BONUSSTATLEVELSTARTINTERVAL:0|0

# Class Types
CLASSTYPE:PC	CRFORMULA:CL	ISMONSTER:NO	XPPENALTY:YES
CLASSTYPE:NPC	CRFORMULA:max(CL-1,0)	ISMONSTER:NO	XPPENALTY:NO
CLASSTYPE:Monster	CRFORMULA:0	ISMONSTER:YES	XPPENALTY:NO

# AC Types
ACTYPE:Total	ADD:TOTAL
ACTYPE:Flatfooted	ADD:TOTAL	REMOVE:Ability|PRESTAT:1,DEX=10|!PREABILITY:1,CATEGORY=Special Ability,Uncanny Dodge	REMOVE:Dodge|!PREABILITY:1,CATEGORY=Special Ability,Uncanny Dodge
ACTYPE:Touch	ADD:TOTAL	REMOVE:Armor|ArmorEnhancement|NaturalArmor|Shield|ShieldEnhancement|NaturalArmorEnhancement
ACTYPE:Base	ADD:Base
ACTYPE:Armor	ADD:Armor|ArmorEnhancement
ACTYPE:ArmorEnhancement	ADD:ArmorEnhancement
ACTYPE:Shield	ADD:Shield|ShieldEnhancement
ACTYPE:ShieldEnhancement	ADD:ShieldEnhancement
ACTYPE:Ability	ADD:Ability
ACTYPE:Size	ADD:Size
ACTYPE:NaturalArmor	ADD:NaturalArmor|NaturalArmorEnhancement
ACTYPE:NaturalArmorEnhancement	ADD:NaturalArmorEnhancement
ACTYPE:Dodge	ADD:Dodge
ACTYPE:Deflection	ADD:Deflection
ACTYPE:Misc	ADD:TOTAL	REMOVE:Base|Armor|Shield|Ability|Size|NaturalArmor|NaturalArmorEnhancement|Dodge|Deflection|ShieldEnhancement|ArmorEnhancement
ACTYPE:Circumstance	ADD:Circumstance
ACTYPE:Enhancement	ADD:Enhancement

# Weapon Types
WEAPONTYPE:Bludgeoning|B
WEAPONTYPE:Piercing|P
WEAPONTYPE:Slashing|S

# Weapon Categories
WEAPONCATEGORY:Simple
WEAPONCATEGORY:Martial
WEAPONCATEGORY:Exotic
WEAPONCATEGORY:Natural

# Wield Categories
WIELDCATEGORY:Light	HANDS:1	FINESSABLE:Yes	SIZEDIFF:-1
WIELDCATEGORY:OneHanded	HANDS:1	SIZEDIFF:0
WIELDCATEGORY:TwoHanded	HANDS:2	SIZEDIFF:1
WIELDCATEGORY:TooSmall	HANDS:999
WIELDCATEGORY:TooLarge	HANDS:999
WIELDCATEGORY:Unusable	HANDS:999
WIELDCATEGORY:None	HANDS:0
WIELDCATEGORY:Light	PREVARLTEQ:EQUIP.SIZE.INT,PC.SIZE.INT-1	SWITCH:TooSmall
WIELDCATEGORY:Light	PREVAREQ:EQUIP.SIZE.INT,PC.SIZE.INT+1	SWITCH:OneHanded
WIELDCATEGORY:Light	PREVAREQ:EQUIP.SIZE.INT,PC.SIZE.INT+2	SWITCH:TwoHanded
WIELDCATEGORY:Light	PREVARGTEQ:EQUIP.SIZE.INT,PC.SIZE.INT+3	SWITCH:TooLarge
WIELDCATEGORY:OneHanded	PREVARLTEQ:EQUIP.SIZE.INT,PC.SIZE.INT-2	SWITCH:TooSmall
WIELDCATEGORY:OneHanded	PREVAREQ:EQUIP.SIZE.INT,PC.SIZE.INT-1	SWITCH:Light
WIELDCATEGORY:OneHanded	PREVAREQ:EQUIP.SIZE.INT,PC.SIZE.INT+1	SWITCH:TwoHanded
WIELDCATEGORY:OneHanded	PREVARGTEQ:EQUIP.SIZE.INT,PC.SIZE.INT+2	SWITCH:TooLarge
WIELDCATEGORY:TwoHanded	PREVARLTEQ:EQUIP.SIZE.INT,PC.SIZE.INT-3	SWITCH:TooSmall
WIELDCATEGORY:TwoHanded	PREVAREQ:EQUIP.SIZE.INT,PC.SIZE.INT-2	SWITCH:Light
WIELDCATEGORY:TwoHanded	PREVAREQ:EQUIP.SIZE.INT,PC.SIZE.INT-1	SWITCH:OneHanded
WIELDCATEGORY:TwoHanded	PREVARGTEQ:EQUIP.SIZE.INT,PC.SIZE.INT+1	SWITCH:TooLarge
WIELDCATEGORY:TooSmall	UP:Light|OneHanded|TwoHanded
WIELDCATEGORY:Light	UP:OneHanded|TwoHanded
WIELDCATEGORY:OneHanded	UP:TwoHanded	DOWN:Light
WIELDCATEGORY:TwoHanded	DOWN:OneHanded|Light
WIELDCATEGORY:TooLarge	DOWN:TwoHanded|OneHanded|Light

# Dice Sizes
DIESIZES:1,2,3,MIN=4,6,8,10,MAX=12,20,100,1000
BASEDICE:1d2	UP:1d3,1d4,1d6,1d8,2d6,3d6,4d6,6d6,8d6,12d6	DOWN:1,0
BASEDICE:1d3	UP:1d4,1d6,1d8,2d6,3d6,4d6,6d6,8d6,12d6	DOWN:1d2,1,0
BASEDICE:1d4	UP:1d6,1d8,2d6,3d6,4d6,6d6,8d6,12d6	DOWN:1d3,1d2,1,0
BASEDICE:1d6	UP:1d8,2d6,3d6,4d6,6d6,8d6,12d6	DOWN:1d4,1d3,1d2,1
BASEDICE:1d8	UP:2d6,3d6,4d6,6d6,8d6,12d6	DOWN:1d6,1d4,1d3,1d2
BASEDICE:1d10	UP:2d8,3d8,4d8,6d8,8d8,12d8	DOWN:1d8,1d6,1d4,1d3
BASEDICE:1d12	UP:3d6,4d6,6d6,8d6,12d6	DOWN:1d10,1d8,1d6,1d4
BASEDICE:2d4	UP:2d6,3d6,4d6,6d6,8d6,12d6	DOWN:1d6,1d4,1d3,1d2
BASEDICE:2d6	UP:3d6,4d6,6d6,8d6,12d6	DOWN:1d10,1d8,1d6,1d4
BASEDICE:2d8	UP:3d8,4d8,6d8,8d8,12d8	DOWN:2d6,1d10,1d8,1d6
BASEDICE:2d10	UP:4d8,6d8,8d8,12d8	DOWN:2d8,2d6,1d10,1d8

# Equipment Size Penalty
EQSIZEPENALTY:2e Size Penalty	BONUS:WEAPON|TOHIT|(PC.SIZE.INT-EQUIP.SIZE.INT)*-2|PREVARGT:PC.SIZE.INT,EQUIP.SIZE.INT|!PRETYPE:2,Melee,Natural|TYPE=DifferentEQSizePenalty	BONUS:WEAPON|TOHIT|(EQUIP.SIZE.INT-PC.SIZE.INT)*-2|PREVARGT:EQUIP.SIZE.INT,PC.SIZE.INT|!PRETYPE:2,Melee,Natural|TYPE=DifferentEQSizePenalty

# Roll Methods
ROLLMETHOD:3d6	SORTKEY:A1	METHOD:3d6
ROLLMETHOD:4d6 drop lowest	SORTKEY:A2	METHOD:roll(4,6,top(3))
ROLLMETHOD:3d6 (arrange to taste)	SORTKEY:A3	METHOD:3d6
ROLLMETHOD:4d6 reroll 1s drop lowest	SORTKEY:A4	METHOD:roll(4,6,top(3),reroll(1))

# Resizable Equipment
RESIZABLEEQUIPTYPE:Shield|Weapon|Armor|Ammunition|Resizable

# Weapon Reach
WEAPONREACH:(RACEREACH+(max(0,REACH-5)))*REACHMULT

# Unit Sets
UNITSET:Imperial	HEIGHTUNIT:ftin	HEIGHTFACTOR:1	HEIGHTPATTERN:#	DISTANCEUNIT:ft.	DISTANCEFACTOR:1	DISTANCEPATTERN:#.##	WEIGHTUNIT:lbs.	WEIGHTFACTOR:1	WEIGHTPATTERN:#.##
UNITSET:Metric	HEIGHTUNIT:cm	HEIGHTFACTOR:2.54	HEIGHTPATTERN:#	DISTANCEUNIT:m	DISTANCEFACTOR:0.3	DISTANCEPATTERN:#.##	WEIGHTUNIT:kg	WEIGHTFACTOR:0.5	WEIGHTPATTERN:#.###

# Ability Categories (game mode level)
ABILITYCATEGORY:FEAT	VISIBLE:YES	EDITABLE:YES	EDITPOOL:YES	FRACTIONALPOOL:NO	CATEGORY:FEAT	PLURAL:Feats	DISPLAYLOCATION:Feats
ABILITYCATEGORY:Internal	VISIBLE:NO	EDITABLE:NO	EDITPOOL:NO	FRACTIONALPOOL:NO	CATEGORY:Internal

# Output Sheets
PREVIEWDIR:d20/fantasy
PREVIEWSHEET:preview.html
INFOSHEET:SUMMARY|preview/summary/35e_info.html.ftl
INFOSHEET:SKILLS|preview/skills/35e_skills.html
```

- [ ] **Step 2: Create `statsandchecks.lst`**

Empty/minimal — stat bonuses are handled in the dataset's `fgg__stats.lst` via BONUS:VAR tags.

```
# AD&D 2e - Stats and Checks
# Stat modifier tables are defined in the dataset fgg__stats.lst
# This file left intentionally minimal - bonuses handled via BONUS:VAR in dataset
```

- [ ] **Step 3: Create `level.lst`**

Global XP formula. Per-class XP is handled via class variables in the dataset.

```
# AD&D 2e - Level Advancement
# Per-class XP tables are handled via XPRequired variables on each class
# This provides a generic fallback formula
LEVEL:LEVEL	MINXP:(LEVEL*LEVEL-LEVEL)*500	CSKILLMAX:LEVEL+3	CCSKILLMAX:(LEVEL+3)/2
```

- [ ] **Step 4: Create `load.lst`**

Carrying capacity by Strength score, from FG&G Table 1.1 Weight Allowance column.

```
# AD&D 2e - Encumbrance / Carrying Capacity
# Based on For Gold & Glory Table 1.1 Strength - Weight Allow column

SIZEMULT:F|0.125
SIZEMULT:D|0.25
SIZEMULT:T|0.5
SIZEMULT:S|0.75
SIZEMULT:L|2
SIZEMULT:H|4
SIZEMULT:G|8
SIZEMULT:C|16

# LOAD:<STR score>|<max weight in lbs>
LOAD:0|0
LOAD:1|1
LOAD:2|1
LOAD:3|5
LOAD:4|10
LOAD:5|10
LOAD:6|20
LOAD:7|20
LOAD:8|35
LOAD:9|35
LOAD:10|40
LOAD:11|40
LOAD:12|45
LOAD:13|45
LOAD:14|55
LOAD:15|55
LOAD:16|70
LOAD:17|85
LOAD:18|110
LOAD:19|485
LOAD:20|535
LOAD:21|635
LOAD:22|785
LOAD:23|935
LOAD:24|1235
LOAD:25|1535
LOAD:26|1635
LOAD:27|1735
LOAD:28|1835
LOAD:29|1935

LOADMULT:4

ENCUMBRANCE:Light|1/3||0
ENCUMBRANCE:Medium|2/3||-3
ENCUMBRANCE:Heavy|1||-6
ENCUMBRANCE:OverHead|1||-6
ENCUMBRANCE:OffGround|2||-6
ENCUMBRANCE:PushDrag|5||-6
```

- [ ] **Step 5: Create `equipmentslots.lst`**

Body slots for equipment.

```
# AD&D 2e - Equipment Slots

NUMSLOTS:DEFAULT	HEAD:1	HANDS:2	TORSO:1	LEGS:2	SHIELD:1

EQSLOT:Eyes	CONTAINS:Eyegear=1	NUMBER:HEAD
EQSLOT:Head	CONTAINS:Headgear=1	NUMBER:HEAD
EQSLOT:Neck	CONTAINS:Amulet=1	NUMBER:HEAD
EQSLOT:Body	CONTAINS:Armor,Robe=1	NUMBER:TORSO
EQSLOT:Back	CONTAINS:Cape=1	NUMBER:TORSO
EQSLOT:Chest	CONTAINS:Shirt=1	NUMBER:TORSO
EQSLOT:Torso	CONTAINS:Clothing=1	NUMBER:TORSO
EQSLOT:Waist	CONTAINS:Belt=1	NUMBER:TORSO
EQSLOT:Shield	CONTAINS:Shield=1	NUMBER:SHIELD
EQSLOT:Arm	CONTAINS:Bracer=1	NUMBER:HANDS
EQSLOT:Hand	CONTAINS:Glove=1	NUMBER:HANDS
EQSLOT:Weapon	CONTAINS:Weapon=1	NUMBER:HANDS
EQSLOT:Fingers	CONTAINS:Ring=2	NUMBER:TORSO
EQSLOT:Leg	CONTAINS:Legwear=1	NUMBER:LEGS
EQSLOT:Foot	CONTAINS:Boot=1	NUMBER:LEGS
```

- [ ] **Step 6: Create `sizeAdjustment.lst`**

Size categories with combat modifiers.

```
# AD&D 2e - Size Adjustments

SIZENAME:F	ABB:F	DISPLAYNAME:Fine	BONUS:COMBAT|AC|8|TYPE=Size	BONUS:COMBAT|TOHIT|8|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|-16|TYPE=Size	BONUS:SKILL|Hide|16|TYPE=Size	ISDEFAULTSIZE:N
SIZENAME:D	ABB:D	DISPLAYNAME:Diminutive	BONUS:COMBAT|AC|4|TYPE=Size	BONUS:COMBAT|TOHIT|4|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|-12|TYPE=Size	BONUS:SKILL|Hide|12|TYPE=Size	ISDEFAULTSIZE:N
SIZENAME:T	ABB:T	DISPLAYNAME:Tiny	BONUS:COMBAT|AC|2|TYPE=Size	BONUS:COMBAT|TOHIT|2|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|-8|TYPE=Size	BONUS:SKILL|Hide|8|TYPE=Size	ISDEFAULTSIZE:N
SIZENAME:S	ABB:S	DISPLAYNAME:Small	BONUS:COMBAT|AC|1|TYPE=Size	BONUS:COMBAT|TOHIT|1|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|-4|TYPE=Size	BONUS:SKILL|Hide|4|TYPE=Size	ISDEFAULTSIZE:N
SIZENAME:M	ABB:M	DISPLAYNAME:Medium	ISDEFAULTSIZE:Y
SIZENAME:L	ABB:L	DISPLAYNAME:Large	BONUS:COMBAT|AC|-1|TYPE=Size	BONUS:COMBAT|TOHIT|-1|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|4|TYPE=Size	BONUS:SKILL|Hide|-4|TYPE=Size	ISDEFAULTSIZE:N
SIZENAME:H	ABB:H	DISPLAYNAME:Huge	BONUS:COMBAT|AC|-2|TYPE=Size	BONUS:COMBAT|TOHIT|-2|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|8|TYPE=Size	BONUS:SKILL|Hide|-8|TYPE=Size	ISDEFAULTSIZE:N
SIZENAME:G	ABB:G	DISPLAYNAME:Gargantuan	BONUS:COMBAT|AC|-4|TYPE=Size	BONUS:COMBAT|TOHIT|-4|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|12|TYPE=Size	BONUS:SKILL|Hide|-12|TYPE=Size	ISDEFAULTSIZE:N
SIZENAME:C	ABB:C	DISPLAYNAME:Colossal	BONUS:COMBAT|AC|-8|TYPE=Size	BONUS:COMBAT|TOHIT|-8|TYPE=Size	BONUS:COMBAT|TOHIT.GRAPPLE|16|TYPE=Size	BONUS:SKILL|Hide|-16|TYPE=Size	ISDEFAULTSIZE:N
```

- [ ] **Step 7: Create `rules.lst`**

Toggleable house rules.

```
# AD&D 2e - House Rules

NAME:LoadPenaltyToAcAndSkills	VAR:SYS_LDPACSK	DEFAULT:Yes
NAME:WeightPenaltyToSkill	VAR:SYS_WTPSK	DEFAULT:Yes
NAME:WeaponSizePenalty	VAR:SYS_35WP	DEFAULT:Yes
NAME:ClericDomainBonus	VAR:SYS_DOMAIN	DEFAULT:Yes
NAME:DisplayTypeTraits	VAR:DISPLAYTYPETRAITS	DEFAULT:No
NAME:DisplayConditionalSkills	VAR:DISPLAYSKILLUSE	DEFAULT:Yes
NAME:HitPointDamage	VAR:DAMAGE_HP	DEFAULT:Yes	EXCLUDE:DAMAGE_VW
NAME:AnyRangeForAbilities	PARM:ABILRANGE	DEFAULT:No
NAME:BonusSpellsKnown	PARM:BONUSSPELLKNOWN	DEFAULT:No
NAME:bypassClassPreReqs	PARM:CLASSPRE	DEFAULT:No
NAME:bypassFeatPreReqs	PARM:FEATPRE	DEFAULT:No
NAME:bypassMaxSkillRanks	PARM:SKILLMAX	DEFAULT:No
NAME:FreeClothesAtFirst	PARM:FREECLOTHES	DEFAULT:Yes
NAME:IntBonusLang	PARM:INTBONUSLANG	DEFAULT:No
NAME:IncreaseIntBeforeLevel	PARM:INTBEFORE	DEFAULT:Yes
NAME:IgnoreLevelCap	PARM:LEVELCAP	DEFAULT:No
NAME:InHandEquipped	PARM:EQUIPATTACK	DEFAULT:No
NAME:WeaponSizebyCategory	PARM:SIZECAT	DEFAULT:Yes	EXCLUDE:SIZEOBJ
NAME:WeaponSizebyObject	PARM:SIZEOBJ	DEFAULT:No	EXCLUDE:SIZECAT
NAME:SpellAlignmentRestriction	PARM:PROHIBITSPELLS	DEFAULT:Yes
NAME:AmmoStacksWithWeapon	PARM:AMMOSTACKSWITHWEAPON	DEFAULT:No
```

- [ ] **Step 8: Create `codeControl.lst`**

Feature flags.

```
# AD&D 2e - Code Control / Feature Flags

ALIGNMENTFEATURE:YES
DOMAINFEATURE:YES
```

- [ ] **Step 9: Create `pointbuymethods.lst`**

Point buy stat generation (optional method).

```
# AD&D 2e - Point Buy Methods

STAT:3	COST:-6
STAT:4	COST:-2
STAT:5	COST:1
STAT:6	COST:4
STAT:7	COST:6
STAT:8	COST:8
STAT:9	COST:9
STAT:10	COST:10
STAT:11	COST:11
STAT:12	COST:12
STAT:13	COST:13
STAT:14	COST:15
STAT:15	COST:17
STAT:16	COST:20
STAT:17	COST:23
STAT:18	COST:27

METHOD:Standard Campaign	POINTS:80
```

- [ ] **Step 10: Create `tips.lst`**

User tips for the AD&D 2e game mode.

```
AD&D 2e uses THAC0 (To Hit Armor Class 0) instead of Base Attack Bonus. Lower THAC0 is better.
Armor Class in AD&D 2e is descending - lower AC is better. Unarmored is AC 10, full plate is AC 1.
Demi-humans (Dwarf, Elf, Gnome, Half-Elf, Halfling) may multiclass but have racial level limits.
Humans may dual-class but cannot multiclass. Dual-classing requires high ability scores in both classes.
Weapon proficiency slots are limited. Using a weapon you are not proficient with incurs a penalty to hit.
Non-weapon proficiencies represent skills and knowledge. They are checked against an ability score with a modifier.
Priests (Clerics and Druids) gain bonus spells for high Wisdom.
Wizards (Mages and Illusionists) must learn spells and are limited by Intelligence in how many they can know.
Thieves distribute percentage points among their thieving skills at each level.
Exceptional Strength (18/xx) is only available to warrior-class characters (Fighter, Paladin, Ranger) with STR 18.
This dataset is based on For Gold & Glory, an AD&D 2e retroclone published as Open Game Content.
You can override any value by creating a .MOD entry in a separate LST file.
```

- [ ] **Step 11: Commit game mode files**

```bash
git add system/gameModes/adnd2e/
git commit -m "feat: add adnd2e game mode foundation

10 game mode files defining core AD&D 2e mechanics:
miscinfo, stats, levels, load, equipment slots, size,
rules, code control, point buy, and tips."
```

---

## Phase 2: Core Dataset Infrastructure

### Task 2: Create PCC Manifest and Licensing

**Files:**
- Create: `data/adnd2e/fgg_core/fgg__campaign.pcc`
- Create: `data/adnd2e/fgg_core/OGL.txt`
- Create: `LICENSE`

- [ ] **Step 1: Create `fgg__campaign.pcc`**

The master manifest that references all LST files.

```
CAMPAIGN:AD&D 2e Framework
RANK:1
GAMEMODE:adnd2e
GENRE:Fantasy
BOOKTYPE:Core
SETTING:Fantasy
STATUS:ALPHA
TYPE:adnd2e.Core

PUBNAMELONG:pcgen-add2e-framework contributors
PUBNAMESHORT:ADD2E
PUBNAMEWEB:https://github.com/mountogdengc/pcgen-add2e-framework

SOURCELONG:For Gold and Glory
SOURCESHORT:FGG
SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory
SOURCEDATE:2015-01

ISOGL:YES
ISLICENSED:NO
ISMATURE:NO

COPYRIGHT:Open Game License v 1.0a Copyright 2000, Wizards of the Coast, Inc.
COPYRIGHT:System Reference Document Copyright 2000, Wizards of the Coast, Inc.; Authors Jonathan Tweet, Monte Cook, Skip Williams, based on original material by E. Gary Gygax and Dave Arneson.
COPYRIGHT:OSRIC Copyright 2006-08, Stuart Marshall, adapting material prepared by Matthew J. Finch.
COPYRIGHT:For Gold and Glory Copyright 2015, Justen Brown.
COPYRIGHT:PCGen AD&D 2e Framework Copyright 2026, pcgen-add2e-framework contributors.

# System-level definitions
ALIGNMENT:fgg__align.lst
STAT:fgg__stats.lst
SAVE:fgg__saves.lst

# Dataset files
ABILITY:fgg_abilities.lst
ABILITYCATEGORY:fgg_abilitycategories.lst
ARMORPROF:fgg_armorprofs.lst
BIOSET:fgg_biosettings.lst
CLASS:fgg_classes.lst
COMPANIONMOD:fgg_companionmods.lst
DEITY:fgg_deities.lst
DOMAIN:fgg_domains.lst
EQUIPMENT:fgg_equipment.lst
EQUIPMOD:fgg_equipmods.lst
KIT:fgg_kits.lst
LANGUAGE:fgg_languages.lst
RACE:fgg_races.lst
RACE:fgg_monsters.lst
SHIELDPROF:fgg_shieldprofs.lst
SKILL:fgg_skills.lst
SPELL:fgg_spells.lst
TEMPLATE:fgg_templates.lst
WEAPONPROF:fgg_weaponprofs.lst

# Companion lists
COMPANIONLIST:Mount|ANY
COMPANIONLIST:Familiar|ANY
COMPANIONLIST:Follower|ANY
COMPANIONLIST:Henchman|ANY

# Hide internal types from UI
HIDETYPE:FEAT|Supernatural|Extraordinary|SpellLike|AttackOption|ModifyAC
HIDETYPE:SKILL|AutoGain
HIDETYPE:EQUIP|Starting
```

- [ ] **Step 2: Create `OGL.txt`**

Full Open Game License v1.0a text with Section 15 notices. This is the standard OGL text — it is the license itself and must be reproduced verbatim. Write the complete OGL v1.0a text followed by the Section 15 copyright chain matching the PCC COPYRIGHT tags.

- [ ] **Step 3: Create `LICENSE`**

Copy of OGL.txt at the repo root for visibility.

- [ ] **Step 4: Commit**

```bash
git add data/adnd2e/fgg_core/fgg__campaign.pcc data/adnd2e/fgg_core/OGL.txt LICENSE
git commit -m "feat: add PCC manifest and OGL licensing"
```

### Task 3: Create Alignments, Saves, and Stats

**Files:**
- Create: `data/adnd2e/fgg_core/fgg__align.lst`
- Create: `data/adnd2e/fgg_core/fgg__saves.lst`
- Create: `data/adnd2e/fgg_core/fgg__stats.lst`

- [ ] **Step 1: Create `fgg__align.lst`**

Nine alignments plus None.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

Lawful Good	SORTKEY:1a	ABB:LG	KEY:LG
Lawful Neutral	SORTKEY:1b	ABB:LN	KEY:LN
Lawful Evil	SORTKEY:1c	ABB:LE	KEY:LE
Neutral Good	SORTKEY:2a	ABB:NG	KEY:NG
True Neutral	SORTKEY:2b	ABB:TN	KEY:TN
Neutral Evil	SORTKEY:2c	ABB:NE	KEY:NE
Chaotic Good	SORTKEY:3a	ABB:CG	KEY:CG
Chaotic Neutral	SORTKEY:3b	ABB:CN	KEY:CN
Chaotic Evil	SORTKEY:3c	ABB:CE	KEY:CE
None	SORTKEY:4	ABB:NONE	KEY:NONE	VALIDFORDEITY:N	VALIDFORFOLLOWER:N
```

- [ ] **Step 2: Create `fgg__saves.lst`**

Five AD&D 2e saving throw categories.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

Paralyzation/Poison/Death	SORTKEY:1
Rod/Staff/Wand	SORTKEY:2
Petrification/Polymorph	SORTKEY:3
Breath Weapon	SORTKEY:4
Spell	SORTKEY:5
```

- [ ] **Step 3: Create `fgg__stats.lst`**

Six ability scores with all modifier variables from FG&G Tables 1.1-1.6. Each stat defines variables and uses PRESTAT conditional bonuses to encode the lookup tables.

This is a large file. Each stat needs:
- DEFINE for each modifier variable (initialized to 0 or base value)
- BONUS:VAR entries with PRESTAT conditions for each threshold

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Strength
# Variables: StrHitAdj, StrDmgAdj, StrWeightAllow, StrMaxPress, StrOpenDoors, StrBendBars
Strength	ABB:STR	SORTKEY:1	KEY:STR	DEFINE:STRSCORE|0	DEFINE:StrHitAdj|0	DEFINE:StrDmgAdj|0	DEFINE:StrWeightAllow|0	DEFINE:StrMaxPress|0	DEFINE:StrOpenDoors|0	DEFINE:StrBendBars|0	DEFINE:THAC0|20	DEFINE:DisplayAC|10	BONUS:VAR|STRSCORE|STR	BONUS:VAR|StrHitAdj|-5|PRESTAT:1,STR=1|!PRESTAT:1,STR=2	BONUS:VAR|StrDmgAdj|-4|PRESTAT:1,STR=1|!PRESTAT:1,STR=2	BONUS:VAR|StrHitAdj|-3|PRESTAT:1,STR=2|!PRESTAT:1,STR=4	BONUS:VAR|StrDmgAdj|-2|PRESTAT:1,STR=2|!PRESTAT:1,STR=3	BONUS:VAR|StrDmgAdj|-1|PRESTAT:1,STR=3|!PRESTAT:1,STR=6	BONUS:VAR|StrHitAdj|-2|PRESTAT:1,STR=4|!PRESTAT:1,STR=6	BONUS:VAR|StrHitAdj|-1|PRESTAT:1,STR=6|!PRESTAT:1,STR=8	BONUS:VAR|StrWeightAllow|5|PRESTAT:1,STR=3|!PRESTAT:1,STR=4	BONUS:VAR|StrWeightAllow|10|PRESTAT:1,STR=4|!PRESTAT:1,STR=6	BONUS:VAR|StrWeightAllow|20|PRESTAT:1,STR=6|!PRESTAT:1,STR=8	BONUS:VAR|StrWeightAllow|35|PRESTAT:1,STR=8|!PRESTAT:1,STR=10	BONUS:VAR|StrWeightAllow|40|PRESTAT:1,STR=10|!PRESTAT:1,STR=12	BONUS:VAR|StrWeightAllow|45|PRESTAT:1,STR=12|!PRESTAT:1,STR=14	BONUS:VAR|StrWeightAllow|55|PRESTAT:1,STR=14|!PRESTAT:1,STR=16	BONUS:VAR|StrWeightAllow|70|PRESTAT:1,STR=16|!PRESTAT:1,STR=17	BONUS:VAR|StrWeightAllow|85|PRESTAT:1,STR=17|!PRESTAT:1,STR=18	BONUS:VAR|StrWeightAllow|110|PRESTAT:1,STR=18|!PRESTAT:1,STR=19	BONUS:VAR|StrDmgAdj|1|PRESTAT:1,STR=16|!PRESTAT:1,STR=17	BONUS:VAR|StrHitAdj|1|PRESTAT:1,STR=17|!PRESTAT:1,STR=19	BONUS:VAR|StrDmgAdj|1|PRESTAT:1,STR=17|!PRESTAT:1,STR=18	BONUS:VAR|StrDmgAdj|2|PRESTAT:1,STR=18|!PRESTAT:1,STR=19	BONUS:VAR|StrWeightAllow|485|PRESTAT:1,STR=19|!PRESTAT:1,STR=20	BONUS:VAR|StrHitAdj|3|PRESTAT:1,STR=19|!PRESTAT:1,STR=21	BONUS:VAR|StrDmgAdj|7|PRESTAT:1,STR=19|!PRESTAT:1,STR=20	BONUS:VAR|StrDmgAdj|8|PRESTAT:1,STR=20|!PRESTAT:1,STR=21	BONUS:VAR|StrWeightAllow|535|PRESTAT:1,STR=20|!PRESTAT:1,STR=21	BONUS:VAR|StrHitAdj|4|PRESTAT:1,STR=21|!PRESTAT:1,STR=23	BONUS:VAR|StrDmgAdj|9|PRESTAT:1,STR=21|!PRESTAT:1,STR=22	BONUS:VAR|StrDmgAdj|10|PRESTAT:1,STR=22|!PRESTAT:1,STR=23	BONUS:VAR|StrHitAdj|5|PRESTAT:1,STR=23|!PRESTAT:1,STR=24	BONUS:VAR|StrDmgAdj|11|PRESTAT:1,STR=23|!PRESTAT:1,STR=24	BONUS:VAR|StrHitAdj|6|PRESTAT:1,STR=24|!PRESTAT:1,STR=25	BONUS:VAR|StrDmgAdj|12|PRESTAT:1,STR=24|!PRESTAT:1,STR=25	BONUS:VAR|StrHitAdj|7|PRESTAT:1,STR=25	BONUS:VAR|StrDmgAdj|14|PRESTAT:1,STR=25	BONUS:COMBAT|TOHIT|StrHitAdj	BONUS:COMBAT|DAMAGE.Melee|StrDmgAdj

# Dexterity
# Variables: DexReactionAdj, DexMissileAdj, DexACAdj
Dexterity	ABB:DEX	SORTKEY:2	KEY:DEX	DEFINE:DEXSCORE|0	DEFINE:DexReactionAdj|0	DEFINE:DexMissileAdj|0	DEFINE:DexACAdj|0	BONUS:VAR|DEXSCORE|DEX	BONUS:VAR|DexReactionAdj|-6|PRESTAT:1,DEX=1|!PRESTAT:1,DEX=2	BONUS:VAR|DexMissileAdj|-6|PRESTAT:1,DEX=1|!PRESTAT:1,DEX=2	BONUS:VAR|DexACAdj|5|PRESTAT:1,DEX=1|!PRESTAT:1,DEX=3	BONUS:VAR|DexReactionAdj|-4|PRESTAT:1,DEX=2|!PRESTAT:1,DEX=3	BONUS:VAR|DexMissileAdj|-4|PRESTAT:1,DEX=2|!PRESTAT:1,DEX=3	BONUS:VAR|DexReactionAdj|-3|PRESTAT:1,DEX=3|!PRESTAT:1,DEX=4	BONUS:VAR|DexMissileAdj|-3|PRESTAT:1,DEX=3|!PRESTAT:1,DEX=4	BONUS:VAR|DexACAdj|4|PRESTAT:1,DEX=3|!PRESTAT:1,DEX=4	BONUS:VAR|DexReactionAdj|-2|PRESTAT:1,DEX=4|!PRESTAT:1,DEX=5	BONUS:VAR|DexMissileAdj|-2|PRESTAT:1,DEX=4|!PRESTAT:1,DEX=5	BONUS:VAR|DexACAdj|3|PRESTAT:1,DEX=4|!PRESTAT:1,DEX=5	BONUS:VAR|DexReactionAdj|-1|PRESTAT:1,DEX=5|!PRESTAT:1,DEX=6	BONUS:VAR|DexMissileAdj|-1|PRESTAT:1,DEX=5|!PRESTAT:1,DEX=6	BONUS:VAR|DexACAdj|2|PRESTAT:1,DEX=5|!PRESTAT:1,DEX=6	BONUS:VAR|DexACAdj|1|PRESTAT:1,DEX=6|!PRESTAT:1,DEX=7	BONUS:VAR|DexReactionAdj|1|PRESTAT:1,DEX=16|!PRESTAT:1,DEX=17	BONUS:VAR|DexMissileAdj|1|PRESTAT:1,DEX=16|!PRESTAT:1,DEX=17	BONUS:VAR|DexACAdj|-2|PRESTAT:1,DEX=16|!PRESTAT:1,DEX=17	BONUS:VAR|DexReactionAdj|2|PRESTAT:1,DEX=17|!PRESTAT:1,DEX=19	BONUS:VAR|DexMissileAdj|2|PRESTAT:1,DEX=17|!PRESTAT:1,DEX=19	BONUS:VAR|DexACAdj|-3|PRESTAT:1,DEX=17|!PRESTAT:1,DEX=18	BONUS:VAR|DexACAdj|-4|PRESTAT:1,DEX=18|!PRESTAT:1,DEX=21	BONUS:VAR|DexReactionAdj|3|PRESTAT:1,DEX=19|!PRESTAT:1,DEX=21	BONUS:VAR|DexMissileAdj|3|PRESTAT:1,DEX=19|!PRESTAT:1,DEX=21	BONUS:VAR|DexReactionAdj|4|PRESTAT:1,DEX=21|!PRESTAT:1,DEX=24	BONUS:VAR|DexMissileAdj|4|PRESTAT:1,DEX=21|!PRESTAT:1,DEX=24	BONUS:VAR|DexACAdj|-5|PRESTAT:1,DEX=21|!PRESTAT:1,DEX=24	BONUS:VAR|DexReactionAdj|5|PRESTAT:1,DEX=24	BONUS:VAR|DexMissileAdj|5|PRESTAT:1,DEX=24	BONUS:VAR|DexACAdj|-6|PRESTAT:1,DEX=24	BONUS:COMBAT|AC|DexACAdj|TYPE=Ability

# Constitution
# Variables: ConHPAdj (per die), ConSystemShock, ConResurrection, ConPoisonSave
Constitution	ABB:CON	SORTKEY:3	KEY:CON	DEFINE:CONSCORE|0	DEFINE:ConHPAdj|0	DEFINE:ConSystemShock|0	DEFINE:ConResurrection|0	DEFINE:ConPoisonSave|0	BONUS:VAR|CONSCORE|CON	BONUS:VAR|ConHPAdj|-3|PRESTAT:1,CON=1|!PRESTAT:1,CON=2	BONUS:VAR|ConHPAdj|-2|PRESTAT:1,CON=2|!PRESTAT:1,CON=4	BONUS:VAR|ConHPAdj|-1|PRESTAT:1,CON=4|!PRESTAT:1,CON=7	BONUS:VAR|ConHPAdj|1|PRESTAT:1,CON=15|!PRESTAT:1,CON=16	BONUS:VAR|ConHPAdj|2|PRESTAT:1,CON=16|!PRESTAT:1,CON=20	BONUS:VAR|ConSystemShock|25|PRESTAT:1,CON=1|!PRESTAT:1,CON=2	BONUS:VAR|ConSystemShock|30|PRESTAT:1,CON=2|!PRESTAT:1,CON=3	BONUS:VAR|ConSystemShock|35|PRESTAT:1,CON=3|!PRESTAT:1,CON=4	BONUS:VAR|ConSystemShock|40|PRESTAT:1,CON=4|!PRESTAT:1,CON=5	BONUS:VAR|ConSystemShock|45|PRESTAT:1,CON=5|!PRESTAT:1,CON=6	BONUS:VAR|ConSystemShock|50|PRESTAT:1,CON=6|!PRESTAT:1,CON=7	BONUS:VAR|ConSystemShock|55|PRESTAT:1,CON=7|!PRESTAT:1,CON=8	BONUS:VAR|ConSystemShock|60|PRESTAT:1,CON=8|!PRESTAT:1,CON=9	BONUS:VAR|ConSystemShock|65|PRESTAT:1,CON=9|!PRESTAT:1,CON=10	BONUS:VAR|ConSystemShock|70|PRESTAT:1,CON=10|!PRESTAT:1,CON=11	BONUS:VAR|ConSystemShock|75|PRESTAT:1,CON=11|!PRESTAT:1,CON=12	BONUS:VAR|ConSystemShock|80|PRESTAT:1,CON=12|!PRESTAT:1,CON=13	BONUS:VAR|ConSystemShock|85|PRESTAT:1,CON=13|!PRESTAT:1,CON=14	BONUS:VAR|ConSystemShock|88|PRESTAT:1,CON=14|!PRESTAT:1,CON=15	BONUS:VAR|ConSystemShock|90|PRESTAT:1,CON=15|!PRESTAT:1,CON=16	BONUS:VAR|ConSystemShock|95|PRESTAT:1,CON=16|!PRESTAT:1,CON=17	BONUS:VAR|ConSystemShock|97|PRESTAT:1,CON=17|!PRESTAT:1,CON=18	BONUS:VAR|ConSystemShock|99|PRESTAT:1,CON=18	BONUS:VAR|ConResurrection|30|PRESTAT:1,CON=1|!PRESTAT:1,CON=2	BONUS:VAR|ConResurrection|35|PRESTAT:1,CON=2|!PRESTAT:1,CON=3	BONUS:VAR|ConResurrection|40|PRESTAT:1,CON=3|!PRESTAT:1,CON=4	BONUS:VAR|ConResurrection|45|PRESTAT:1,CON=4|!PRESTAT:1,CON=5	BONUS:VAR|ConResurrection|50|PRESTAT:1,CON=5|!PRESTAT:1,CON=6	BONUS:VAR|ConResurrection|55|PRESTAT:1,CON=6|!PRESTAT:1,CON=7	BONUS:VAR|ConResurrection|60|PRESTAT:1,CON=7|!PRESTAT:1,CON=8	BONUS:VAR|ConResurrection|65|PRESTAT:1,CON=8|!PRESTAT:1,CON=9	BONUS:VAR|ConResurrection|70|PRESTAT:1,CON=9|!PRESTAT:1,CON=10	BONUS:VAR|ConResurrection|75|PRESTAT:1,CON=10|!PRESTAT:1,CON=11	BONUS:VAR|ConResurrection|80|PRESTAT:1,CON=11|!PRESTAT:1,CON=12	BONUS:VAR|ConResurrection|85|PRESTAT:1,CON=12|!PRESTAT:1,CON=13	BONUS:VAR|ConResurrection|90|PRESTAT:1,CON=13|!PRESTAT:1,CON=14	BONUS:VAR|ConResurrection|92|PRESTAT:1,CON=14|!PRESTAT:1,CON=15	BONUS:VAR|ConResurrection|94|PRESTAT:1,CON=15|!PRESTAT:1,CON=16	BONUS:VAR|ConResurrection|96|PRESTAT:1,CON=16|!PRESTAT:1,CON=17	BONUS:VAR|ConResurrection|98|PRESTAT:1,CON=17|!PRESTAT:1,CON=18	BONUS:VAR|ConResurrection|100|PRESTAT:1,CON=18	BONUS:VAR|ConPoisonSave|1|PRESTAT:1,CON=19|!PRESTAT:1,CON=21	BONUS:VAR|ConPoisonSave|2|PRESTAT:1,CON=21|!PRESTAT:1,CON=23	BONUS:VAR|ConPoisonSave|3|PRESTAT:1,CON=23|!PRESTAT:1,CON=25	BONUS:VAR|ConPoisonSave|4|PRESTAT:1,CON=25	BONUS:HP|CURRENTMAX|ConHPAdj*TL

# Intelligence
# Variables: IntBonusLang, IntMaxSpellLevel, IntLearnSpell, IntMaxSpellsPerLevel
Intelligence	ABB:INT	SORTKEY:4	KEY:INT	DEFINE:INTSCORE|0	DEFINE:IntBonusLang|0	DEFINE:IntMaxSpellLevel|0	DEFINE:IntLearnSpell|0	DEFINE:IntMaxSpellsPerLevel|0	BONUS:VAR|INTSCORE|INT	BONUS:VAR|IntBonusLang|1|PRESTAT:1,INT=2|!PRESTAT:1,INT=9	BONUS:VAR|IntBonusLang|2|PRESTAT:1,INT=9|!PRESTAT:1,INT=12	BONUS:VAR|IntBonusLang|3|PRESTAT:1,INT=12|!PRESTAT:1,INT=14	BONUS:VAR|IntBonusLang|4|PRESTAT:1,INT=14|!PRESTAT:1,INT=16	BONUS:VAR|IntBonusLang|5|PRESTAT:1,INT=16|!PRESTAT:1,INT=17	BONUS:VAR|IntBonusLang|6|PRESTAT:1,INT=17|!PRESTAT:1,INT=18	BONUS:VAR|IntBonusLang|7|PRESTAT:1,INT=18|!PRESTAT:1,INT=19	BONUS:VAR|IntBonusLang|8|PRESTAT:1,INT=19|!PRESTAT:1,INT=20	BONUS:VAR|IntBonusLang|9|PRESTAT:1,INT=20|!PRESTAT:1,INT=21	BONUS:VAR|IntBonusLang|10|PRESTAT:1,INT=21|!PRESTAT:1,INT=22	BONUS:VAR|IntBonusLang|11|PRESTAT:1,INT=22|!PRESTAT:1,INT=23	BONUS:VAR|IntBonusLang|12|PRESTAT:1,INT=23|!PRESTAT:1,INT=24	BONUS:VAR|IntBonusLang|15|PRESTAT:1,INT=24|!PRESTAT:1,INT=25	BONUS:VAR|IntBonusLang|20|PRESTAT:1,INT=25	BONUS:VAR|IntMaxSpellLevel|4|PRESTAT:1,INT=9|!PRESTAT:1,INT=10	BONUS:VAR|IntMaxSpellLevel|5|PRESTAT:1,INT=10|!PRESTAT:1,INT=12	BONUS:VAR|IntMaxSpellLevel|6|PRESTAT:1,INT=12|!PRESTAT:1,INT=14	BONUS:VAR|IntMaxSpellLevel|7|PRESTAT:1,INT=14|!PRESTAT:1,INT=16	BONUS:VAR|IntMaxSpellLevel|8|PRESTAT:1,INT=16|!PRESTAT:1,INT=18	BONUS:VAR|IntMaxSpellLevel|9|PRESTAT:1,INT=18	BONUS:VAR|IntLearnSpell|35|PRESTAT:1,INT=9|!PRESTAT:1,INT=10	BONUS:VAR|IntLearnSpell|40|PRESTAT:1,INT=10|!PRESTAT:1,INT=11	BONUS:VAR|IntLearnSpell|45|PRESTAT:1,INT=11|!PRESTAT:1,INT=12	BONUS:VAR|IntLearnSpell|50|PRESTAT:1,INT=12|!PRESTAT:1,INT=13	BONUS:VAR|IntLearnSpell|55|PRESTAT:1,INT=13|!PRESTAT:1,INT=14	BONUS:VAR|IntLearnSpell|60|PRESTAT:1,INT=14|!PRESTAT:1,INT=15	BONUS:VAR|IntLearnSpell|65|PRESTAT:1,INT=15|!PRESTAT:1,INT=16	BONUS:VAR|IntLearnSpell|70|PRESTAT:1,INT=16|!PRESTAT:1,INT=17	BONUS:VAR|IntLearnSpell|75|PRESTAT:1,INT=17|!PRESTAT:1,INT=18	BONUS:VAR|IntLearnSpell|85|PRESTAT:1,INT=18|!PRESTAT:1,INT=19	BONUS:VAR|IntLearnSpell|95|PRESTAT:1,INT=19|!PRESTAT:1,INT=20	BONUS:VAR|IntLearnSpell|96|PRESTAT:1,INT=20|!PRESTAT:1,INT=21	BONUS:VAR|IntLearnSpell|97|PRESTAT:1,INT=21|!PRESTAT:1,INT=22	BONUS:VAR|IntLearnSpell|98|PRESTAT:1,INT=22|!PRESTAT:1,INT=23	BONUS:VAR|IntLearnSpell|99|PRESTAT:1,INT=23|!PRESTAT:1,INT=24	BONUS:VAR|IntLearnSpell|100|PRESTAT:1,INT=24	BONUS:VAR|IntMaxSpellsPerLevel|6|PRESTAT:1,INT=9|!PRESTAT:1,INT=10	BONUS:VAR|IntMaxSpellsPerLevel|7|PRESTAT:1,INT=10|!PRESTAT:1,INT=12	BONUS:VAR|IntMaxSpellsPerLevel|9|PRESTAT:1,INT=12|!PRESTAT:1,INT=14	BONUS:VAR|IntMaxSpellsPerLevel|11|PRESTAT:1,INT=14|!PRESTAT:1,INT=16	BONUS:VAR|IntMaxSpellsPerLevel|14|PRESTAT:1,INT=16|!PRESTAT:1,INT=18	BONUS:VAR|IntMaxSpellsPerLevel|18|PRESTAT:1,INT=18|!PRESTAT:1,INT=19	BONUS:VAR|IntMaxSpellsPerLevel|99|PRESTAT:1,INT=19

# Wisdom
# Variables: WisMagicDefAdj, WisSpellFailure
Wisdom	ABB:WIS	SORTKEY:5	KEY:WIS	DEFINE:WISSCORE|0	DEFINE:WisMagicDefAdj|0	DEFINE:WisSpellFailure|0	BONUS:VAR|WISSCORE|WIS	BONUS:VAR|WisMagicDefAdj|-6|PRESTAT:1,WIS=1|!PRESTAT:1,WIS=2	BONUS:VAR|WisMagicDefAdj|-4|PRESTAT:1,WIS=2|!PRESTAT:1,WIS=3	BONUS:VAR|WisMagicDefAdj|-3|PRESTAT:1,WIS=3|!PRESTAT:1,WIS=4	BONUS:VAR|WisMagicDefAdj|-2|PRESTAT:1,WIS=4|!PRESTAT:1,WIS=5	BONUS:VAR|WisMagicDefAdj|-1|PRESTAT:1,WIS=5|!PRESTAT:1,WIS=8	BONUS:VAR|WisMagicDefAdj|1|PRESTAT:1,WIS=15|!PRESTAT:1,WIS=16	BONUS:VAR|WisMagicDefAdj|2|PRESTAT:1,WIS=16|!PRESTAT:1,WIS=17	BONUS:VAR|WisMagicDefAdj|3|PRESTAT:1,WIS=17|!PRESTAT:1,WIS=18	BONUS:VAR|WisMagicDefAdj|4|PRESTAT:1,WIS=18	BONUS:VAR|WisSpellFailure|80|PRESTAT:1,WIS=1|!PRESTAT:1,WIS=2	BONUS:VAR|WisSpellFailure|60|PRESTAT:1,WIS=2|!PRESTAT:1,WIS=3	BONUS:VAR|WisSpellFailure|50|PRESTAT:1,WIS=3|!PRESTAT:1,WIS=4	BONUS:VAR|WisSpellFailure|45|PRESTAT:1,WIS=4|!PRESTAT:1,WIS=5	BONUS:VAR|WisSpellFailure|40|PRESTAT:1,WIS=5|!PRESTAT:1,WIS=6	BONUS:VAR|WisSpellFailure|35|PRESTAT:1,WIS=6|!PRESTAT:1,WIS=7	BONUS:VAR|WisSpellFailure|30|PRESTAT:1,WIS=7|!PRESTAT:1,WIS=8	BONUS:VAR|WisSpellFailure|25|PRESTAT:1,WIS=8|!PRESTAT:1,WIS=9	BONUS:VAR|WisSpellFailure|20|PRESTAT:1,WIS=9|!PRESTAT:1,WIS=10	BONUS:VAR|WisSpellFailure|15|PRESTAT:1,WIS=10|!PRESTAT:1,WIS=11	BONUS:VAR|WisSpellFailure|10|PRESTAT:1,WIS=11|!PRESTAT:1,WIS=12	BONUS:VAR|WisSpellFailure|5|PRESTAT:1,WIS=12|!PRESTAT:1,WIS=13	BONUS:VAR|WisSpellFailure|1|PRESTAT:1,WIS=12|!PRESTAT:1,WIS=13	BONUS:SAVE|Spell|WisMagicDefAdj

# Charisma
# Variables: ChaMaxHenchmen, ChaLoyaltyAdj, ChaReactionAdj
Charisma	ABB:CHA	SORTKEY:6	KEY:CHA	DEFINE:CHASCORE|0	DEFINE:ChaMaxHenchmen|0	DEFINE:ChaLoyaltyAdj|0	DEFINE:ChaReactionAdj|0	BONUS:VAR|CHASCORE|CHA	BONUS:VAR|ChaMaxHenchmen|1|PRESTAT:1,CHA=2|!PRESTAT:1,CHA=5	BONUS:VAR|ChaMaxHenchmen|2|PRESTAT:1,CHA=5|!PRESTAT:1,CHA=7	BONUS:VAR|ChaMaxHenchmen|3|PRESTAT:1,CHA=7|!PRESTAT:1,CHA=9	BONUS:VAR|ChaMaxHenchmen|4|PRESTAT:1,CHA=9|!PRESTAT:1,CHA=12	BONUS:VAR|ChaMaxHenchmen|5|PRESTAT:1,CHA=12|!PRESTAT:1,CHA=14	BONUS:VAR|ChaMaxHenchmen|6|PRESTAT:1,CHA=14|!PRESTAT:1,CHA=15	BONUS:VAR|ChaMaxHenchmen|7|PRESTAT:1,CHA=15|!PRESTAT:1,CHA=16	BONUS:VAR|ChaMaxHenchmen|8|PRESTAT:1,CHA=16|!PRESTAT:1,CHA=17	BONUS:VAR|ChaMaxHenchmen|10|PRESTAT:1,CHA=17|!PRESTAT:1,CHA=18	BONUS:VAR|ChaMaxHenchmen|15|PRESTAT:1,CHA=18|!PRESTAT:1,CHA=19	BONUS:VAR|ChaMaxHenchmen|20|PRESTAT:1,CHA=19|!PRESTAT:1,CHA=20	BONUS:VAR|ChaMaxHenchmen|25|PRESTAT:1,CHA=20|!PRESTAT:1,CHA=21	BONUS:VAR|ChaMaxHenchmen|30|PRESTAT:1,CHA=21|!PRESTAT:1,CHA=22	BONUS:VAR|ChaMaxHenchmen|35|PRESTAT:1,CHA=22|!PRESTAT:1,CHA=23	BONUS:VAR|ChaMaxHenchmen|40|PRESTAT:1,CHA=23|!PRESTAT:1,CHA=24	BONUS:VAR|ChaMaxHenchmen|45|PRESTAT:1,CHA=24|!PRESTAT:1,CHA=25	BONUS:VAR|ChaMaxHenchmen|50|PRESTAT:1,CHA=25	BONUS:VAR|ChaLoyaltyAdj|-8|PRESTAT:1,CHA=1|!PRESTAT:1,CHA=2	BONUS:VAR|ChaLoyaltyAdj|-7|PRESTAT:1,CHA=2|!PRESTAT:1,CHA=3	BONUS:VAR|ChaLoyaltyAdj|-6|PRESTAT:1,CHA=3|!PRESTAT:1,CHA=4	BONUS:VAR|ChaLoyaltyAdj|-5|PRESTAT:1,CHA=4|!PRESTAT:1,CHA=5	BONUS:VAR|ChaLoyaltyAdj|-4|PRESTAT:1,CHA=5|!PRESTAT:1,CHA=6	BONUS:VAR|ChaLoyaltyAdj|-3|PRESTAT:1,CHA=6|!PRESTAT:1,CHA=7	BONUS:VAR|ChaLoyaltyAdj|-2|PRESTAT:1,CHA=7|!PRESTAT:1,CHA=8	BONUS:VAR|ChaLoyaltyAdj|-1|PRESTAT:1,CHA=8|!PRESTAT:1,CHA=9	BONUS:VAR|ChaLoyaltyAdj|1|PRESTAT:1,CHA=14|!PRESTAT:1,CHA=15	BONUS:VAR|ChaLoyaltyAdj|3|PRESTAT:1,CHA=15|!PRESTAT:1,CHA=16	BONUS:VAR|ChaLoyaltyAdj|4|PRESTAT:1,CHA=16|!PRESTAT:1,CHA=17	BONUS:VAR|ChaLoyaltyAdj|6|PRESTAT:1,CHA=17|!PRESTAT:1,CHA=18	BONUS:VAR|ChaLoyaltyAdj|8|PRESTAT:1,CHA=18|!PRESTAT:1,CHA=19	BONUS:VAR|ChaLoyaltyAdj|10|PRESTAT:1,CHA=19|!PRESTAT:1,CHA=20	BONUS:VAR|ChaLoyaltyAdj|12|PRESTAT:1,CHA=20|!PRESTAT:1,CHA=21	BONUS:VAR|ChaLoyaltyAdj|14|PRESTAT:1,CHA=21|!PRESTAT:1,CHA=22	BONUS:VAR|ChaLoyaltyAdj|16|PRESTAT:1,CHA=22|!PRESTAT:1,CHA=23	BONUS:VAR|ChaLoyaltyAdj|18|PRESTAT:1,CHA=23|!PRESTAT:1,CHA=24	BONUS:VAR|ChaLoyaltyAdj|20|PRESTAT:1,CHA=24	BONUS:VAR|ChaReactionAdj|-7|PRESTAT:1,CHA=1|!PRESTAT:1,CHA=2	BONUS:VAR|ChaReactionAdj|-6|PRESTAT:1,CHA=2|!PRESTAT:1,CHA=3	BONUS:VAR|ChaReactionAdj|-5|PRESTAT:1,CHA=3|!PRESTAT:1,CHA=4	BONUS:VAR|ChaReactionAdj|-4|PRESTAT:1,CHA=4|!PRESTAT:1,CHA=5	BONUS:VAR|ChaReactionAdj|-3|PRESTAT:1,CHA=5|!PRESTAT:1,CHA=6	BONUS:VAR|ChaReactionAdj|-2|PRESTAT:1,CHA=6|!PRESTAT:1,CHA=7	BONUS:VAR|ChaReactionAdj|-1|PRESTAT:1,CHA=7|!PRESTAT:1,CHA=8	BONUS:VAR|ChaReactionAdj|1|PRESTAT:1,CHA=13|!PRESTAT:1,CHA=14	BONUS:VAR|ChaReactionAdj|2|PRESTAT:1,CHA=14|!PRESTAT:1,CHA=15	BONUS:VAR|ChaReactionAdj|3|PRESTAT:1,CHA=15|!PRESTAT:1,CHA=16	BONUS:VAR|ChaReactionAdj|5|PRESTAT:1,CHA=16|!PRESTAT:1,CHA=17	BONUS:VAR|ChaReactionAdj|6|PRESTAT:1,CHA=17|!PRESTAT:1,CHA=18	BONUS:VAR|ChaReactionAdj|7|PRESTAT:1,CHA=18|!PRESTAT:1,CHA=19	BONUS:VAR|ChaReactionAdj|8|PRESTAT:1,CHA=19|!PRESTAT:1,CHA=20	BONUS:VAR|ChaReactionAdj|9|PRESTAT:1,CHA=20|!PRESTAT:1,CHA=21	BONUS:VAR|ChaReactionAdj|10|PRESTAT:1,CHA=21|!PRESTAT:1,CHA=22	BONUS:VAR|ChaReactionAdj|11|PRESTAT:1,CHA=22|!PRESTAT:1,CHA=23	BONUS:VAR|ChaReactionAdj|12|PRESTAT:1,CHA=23|!PRESTAT:1,CHA=24	BONUS:VAR|ChaReactionAdj|13|PRESTAT:1,CHA=24|!PRESTAT:1,CHA=25	BONUS:VAR|ChaReactionAdj|14|PRESTAT:1,CHA=25
```

- [ ] **Step 4: Commit**

```bash
git add data/adnd2e/fgg_core/fgg__align.lst data/adnd2e/fgg_core/fgg__saves.lst data/adnd2e/fgg_core/fgg__stats.lst
git commit -m "feat: add alignments, saving throws, and ability scores with FG&G modifier tables"
```

### Task 4: Create Ability Categories and Stub Files

**Files:**
- Create: `data/adnd2e/fgg_core/fgg_abilitycategories.lst`
- Create: `data/adnd2e/fgg_core/fgg_abilities.lst` (header + internal defaults only)
- Create stub files for all remaining LST files referenced by PCC

- [ ] **Step 1: Create `fgg_abilitycategories.lst`**

Defines the UI pools for weapon profs, NWPs, thief skills, percentile strength, and psionics.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Core categories
ABILITYCATEGORY:Special Ability	VISIBLE:NO	EDITABLE:NO	EDITPOOL:NO	FRACTIONALPOOL:NO	CATEGORY:Special Ability

# Percentile Strength (warrior with STR 18 only)
ABILITYCATEGORY:Exceptional Strength	CATEGORY:Special Ability	TYPE:ExceptionalStrength	DISPLAYLOCATION:Character Creation	PLURAL:Exceptional Strength	EDITABLE:YES	EDITPOOL:YES	VISIBLE:QUALIFY

# Weapon Proficiencies
ABILITYCATEGORY:Weapon Proficiencies	CATEGORY:Special Ability	TYPE:WeaponProf	DISPLAYLOCATION:Character Creation	PLURAL:Weapon Proficiencies	EDITABLE:YES	EDITPOOL:YES

# Non-Weapon Proficiencies
ABILITYCATEGORY:Non-Weapon Proficiencies	CATEGORY:Special Ability	TYPE:NonWeaponProf	DISPLAYLOCATION:Character Creation	PLURAL:Non-Weapon Proficiencies	EDITABLE:YES	EDITPOOL:YES

# Thief Skills (distributable points)
ABILITYCATEGORY:Thief Skill Points	CATEGORY:Special Ability	TYPE:ThiefSkillPoints	DISPLAYLOCATION:Class Abilities	PLURAL:Thief Skill Points	EDITABLE:YES	EDITPOOL:YES	VISIBLE:QUALIFY

# Psionics (scaffolding)
ABILITYCATEGORY:Psionic Sciences	CATEGORY:Special Ability	TYPE:PsionicScience	DISPLAYLOCATION:Class Abilities	PLURAL:Psionic Sciences	EDITABLE:YES	EDITPOOL:YES	VISIBLE:QUALIFY
ABILITYCATEGORY:Psionic Devotions	CATEGORY:Special Ability	TYPE:PsionicDevotion	DISPLAYLOCATION:Class Abilities	PLURAL:Psionic Devotions	EDITABLE:YES	EDITPOOL:YES	VISIBLE:QUALIFY
```

- [ ] **Step 2: Create stub files for all remaining LST files**

Each stub file contains just the SOURCE header line. This ensures the PCC can load without errors while we build out each file in subsequent tasks. Create these files with just the source header:

- `fgg_abilities.lst`
- `fgg_armorprofs.lst`
- `fgg_biosettings.lst`
- `fgg_classes.lst`
- `fgg_companionmods.lst`
- `fgg_deities.lst`
- `fgg_domains.lst`
- `fgg_equipment.lst`
- `fgg_equipmods.lst`
- `fgg_kits.lst`
- `fgg_languages.lst`
- `fgg_monsters.lst`
- `fgg_races.lst`
- `fgg_shieldprofs.lst`
- `fgg_skills.lst`
- `fgg_spells.lst`
- `fgg_templates.lst`
- `fgg_weaponprofs.lst`

Each stub file has this content (same SOURCE line):
```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01
```

- [ ] **Step 3: Commit**

```bash
git add data/adnd2e/fgg_core/
git commit -m "feat: add ability categories and stub LST files for all dataset components"
```

- [ ] **Step 4: Verify in PCGen**

At this point, install PCGen 6.08.00RC10, copy `system/gameModes/adnd2e/` and `data/adnd2e/` into the PCGen directory. Launch PCGen, select "AD&D 2e" game mode, and load the "AD&D 2e Framework" source. Check the log for parse errors. Fix any issues before proceeding.

---

## Phase 3: Races and Languages

### Task 5: Create Languages

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_languages.lst`

- [ ] **Step 1: Populate `fgg_languages.lst`**

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

Common	TYPE:Spoken
Dwarvish	TYPE:Spoken.Racial
Elvish	TYPE:Spoken.Racial
Gnomish	TYPE:Spoken.Racial
Halfling	TYPE:Spoken.Racial
Goblin	TYPE:Spoken
Kobold	TYPE:Spoken
Orcish	TYPE:Spoken
Gnoll	TYPE:Spoken
Draconic	TYPE:Spoken
Giant	TYPE:Spoken
Ogre	TYPE:Spoken
Troll	TYPE:Spoken
Hobgoblin	TYPE:Spoken
Bugbear	TYPE:Spoken
Thieves Cant	TYPE:Spoken.Class
Druidic	TYPE:Spoken.Class
```

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_languages.lst
git commit -m "feat: add languages"
```

### Task 6: Create Races

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_races.lst`

- [ ] **Step 1: Populate `fgg_races.lst` with all seven PC races**

Each race needs: ability adjustments, size, movement, vision, languages, racial abilities, and level limit variables. Level limits are warnings only (no PRERACE blocks). The racial level limit variables are defined here and used by class level-line prerequisites.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Human
Human	SIZE:M	MOVE:Walk,120	STARTFEATS:0	LANGAUTO:Common	LANGBONUS:ALL	RACETYPE:Humanoid	DEFINE:FighterMaxLVL|99	DEFINE:PaladinMaxLVL|99	DEFINE:RangerMaxLVL|99	DEFINE:MageMaxLVL|99	DEFINE:IllusionistMaxLVL|99	DEFINE:ClericMaxLVL|99	DEFINE:DruidMaxLVL|99	DEFINE:ThiefMaxLVL|99	DEFINE:BardMaxLVL|99	DEFINE:PsionicistMaxLVL|99	SOURCEPAGE:p.11

# Dwarf - +1 CON, -1 CHA (FG&G Table 2.2)
Dwarf	SIZE:S	MOVE:Walk,60	STARTFEATS:0	VISION:Infravision (60')	LANGAUTO:Common|Dwarvish	LANGBONUS:Gnomish|Goblin|Kobold|Orcish	RACETYPE:Demihuman	BONUS:STAT|CON|1	BONUS:STAT|CHA|-1	DEFINE:FighterMaxLVL|15	DEFINE:PaladinMaxLVL|0	DEFINE:RangerMaxLVL|0	DEFINE:MageMaxLVL|0	DEFINE:IllusionistMaxLVL|0	DEFINE:ClericMaxLVL|10	DEFINE:DruidMaxLVL|0	DEFINE:ThiefMaxLVL|12	DEFINE:BardMaxLVL|0	DEFINE:PsionicistMaxLVL|0	SOURCEPAGE:p.12

# Elf - +1 DEX, -1 CON (FG&G Table 2.2)
Elf	SIZE:M	MOVE:Walk,120	STARTFEATS:0	VISION:Infravision (60')	LANGAUTO:Common|Elvish	LANGBONUS:Gnomish|Halfling|Goblin|Hobgoblin|Orcish|Gnoll	RACETYPE:Demihuman	BONUS:STAT|DEX|1	BONUS:STAT|CON|-1	DEFINE:FighterMaxLVL|12	DEFINE:PaladinMaxLVL|0	DEFINE:RangerMaxLVL|15	DEFINE:MageMaxLVL|15	DEFINE:IllusionistMaxLVL|0	DEFINE:ClericMaxLVL|12	DEFINE:DruidMaxLVL|0	DEFINE:ThiefMaxLVL|12	DEFINE:BardMaxLVL|0	DEFINE:PsionicistMaxLVL|0	SOURCEPAGE:p.13

# Gnome - +1 INT, -1 WIS (FG&G Table 2.2)
Gnome	SIZE:S	MOVE:Walk,60	STARTFEATS:0	VISION:Infravision (60')	LANGAUTO:Common|Gnomish	LANGBONUS:Dwarvish|Halfling|Goblin|Kobold	RACETYPE:Demihuman	BONUS:STAT|INT|1	BONUS:STAT|WIS|-1	DEFINE:FighterMaxLVL|11	DEFINE:PaladinMaxLVL|0	DEFINE:RangerMaxLVL|0	DEFINE:MageMaxLVL|0	DEFINE:IllusionistMaxLVL|15	DEFINE:ClericMaxLVL|9	DEFINE:DruidMaxLVL|0	DEFINE:ThiefMaxLVL|13	DEFINE:BardMaxLVL|0	DEFINE:PsionicistMaxLVL|0	SOURCEPAGE:p.14

# Half-Elf - No adjustments
Half-Elf	SIZE:M	MOVE:Walk,120	STARTFEATS:0	VISION:Infravision (30')	LANGAUTO:Common|Elvish	LANGBONUS:Gnomish|Halfling|Goblin|Hobgoblin|Orcish|Gnoll	RACETYPE:Demihuman	DEFINE:FighterMaxLVL|14	DEFINE:PaladinMaxLVL|0	DEFINE:RangerMaxLVL|16	DEFINE:MageMaxLVL|12	DEFINE:IllusionistMaxLVL|0	DEFINE:ClericMaxLVL|14	DEFINE:DruidMaxLVL|9	DEFINE:ThiefMaxLVL|12	DEFINE:BardMaxLVL|99	DEFINE:PsionicistMaxLVL|0	SOURCEPAGE:p.14

# Halfling - +1 DEX, -1 STR (FG&G Table 2.2)
Halfling	SIZE:S	MOVE:Walk,60	STARTFEATS:0	VISION:Infravision (30')	LANGAUTO:Common|Halfling	LANGBONUS:Dwarvish|Elvish|Gnomish|Goblin|Orcish	RACETYPE:Demihuman	BONUS:STAT|DEX|1	BONUS:STAT|STR|-1	DEFINE:FighterMaxLVL|9	DEFINE:PaladinMaxLVL|0	DEFINE:RangerMaxLVL|0	DEFINE:MageMaxLVL|0	DEFINE:IllusionistMaxLVL|0	DEFINE:ClericMaxLVL|8	DEFINE:DruidMaxLVL|0	DEFINE:ThiefMaxLVL|15	DEFINE:BardMaxLVL|0	DEFINE:PsionicistMaxLVL|0	SOURCEPAGE:p.15

# Half-Orc - +1 STR, +1 CON, -2 CHA (FG&G)
Half-Orc	SIZE:M	MOVE:Walk,120	STARTFEATS:0	VISION:Infravision (60')	LANGAUTO:Common|Orcish	LANGBONUS:Dwarvish|Goblin|Hobgoblin|Ogre	RACETYPE:Demihuman	BONUS:STAT|STR|1	BONUS:STAT|CON|1	BONUS:STAT|CHA|-2	DEFINE:FighterMaxLVL|12	DEFINE:PaladinMaxLVL|0	DEFINE:RangerMaxLVL|0	DEFINE:MageMaxLVL|0	DEFINE:IllusionistMaxLVL|0	DEFINE:ClericMaxLVL|4	DEFINE:DruidMaxLVL|0	DEFINE:ThiefMaxLVL|8	DEFINE:BardMaxLVL|0	DEFINE:PsionicistMaxLVL|0	SOURCEPAGE:p.16
```

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_races.lst
git commit -m "feat: add PC races with FG&G ability adjustments and level limits"
```

---

## Phase 4: Classes

### Task 7: Create Proficiency Definitions

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_weaponprofs.lst`
- Modify: `data/adnd2e/fgg_core/fgg_armorprofs.lst`
- Modify: `data/adnd2e/fgg_core/fgg_shieldprofs.lst`

- [ ] **Step 1: Populate `fgg_weaponprofs.lst`**

All weapons from FG&G Chapter 7, categorized by type.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Axes
Battle Axe	TYPE:Martial
Hand Axe	TYPE:Simple

# Bows
Composite Long Bow	TYPE:Martial	HANDS:2
Composite Short Bow	TYPE:Martial	HANDS:2
Long Bow	TYPE:Martial	HANDS:2
Short Bow	TYPE:Simple	HANDS:2

# Crossbows
Hand Crossbow	TYPE:Martial
Heavy Crossbow	TYPE:Martial	HANDS:2
Light Crossbow	TYPE:Simple	HANDS:2

# Blunt
Club	TYPE:Simple
Footman's Flail	TYPE:Martial
Footman's Mace	TYPE:Martial
Horseman's Flail	TYPE:Martial
Horseman's Mace	TYPE:Martial
Morning Star	TYPE:Martial
Quarterstaff	TYPE:Simple	HANDS:2
Warhammer	TYPE:Martial

# Picks
Footman's Pick	TYPE:Martial
Horseman's Pick	TYPE:Martial

# Daggers
Dagger	TYPE:Simple
Knife	TYPE:Simple
Sickle	TYPE:Simple

# Swords
Bastard Sword	TYPE:Martial
Broad Sword	TYPE:Martial
Khopesh	TYPE:Exotic
Long Sword	TYPE:Martial
Scimitar	TYPE:Martial
Short Sword	TYPE:Martial
Two-Handed Sword	TYPE:Martial	HANDS:2

# Polearms
Awl Pike	TYPE:Martial	HANDS:2
Bardiche	TYPE:Martial	HANDS:2
Bec de Corbin	TYPE:Martial	HANDS:2
Bill-Guisarme	TYPE:Martial	HANDS:2
Fauchard	TYPE:Martial	HANDS:2
Fauchard-Fork	TYPE:Martial	HANDS:2
Glaive	TYPE:Martial	HANDS:2
Glaive-Guisarme	TYPE:Martial	HANDS:2
Guisarme	TYPE:Martial	HANDS:2
Guisarme-Voulge	TYPE:Martial	HANDS:2
Halberd	TYPE:Martial	HANDS:2
Hook Fauchard	TYPE:Martial	HANDS:2
Lucern Hammer	TYPE:Martial	HANDS:2
Military Fork	TYPE:Martial	HANDS:2
Partisan	TYPE:Martial	HANDS:2
Ranseur	TYPE:Martial	HANDS:2
Spetum	TYPE:Martial	HANDS:2
Voulge	TYPE:Martial	HANDS:2

# Spears/Lances
Heavy Horse Lance	TYPE:Martial
Jousting Lance	TYPE:Martial
Medium Horse Lance	TYPE:Martial
Spear	TYPE:Simple
Trident	TYPE:Martial

# Thrown/Misc
Dart	TYPE:Simple
Harpoon	TYPE:Martial
Javelin	TYPE:Simple
Sling	TYPE:Simple
Staff Sling	TYPE:Simple	HANDS:2
Whip	TYPE:Exotic
Arquebus	TYPE:Exotic
```

- [ ] **Step 2: Populate `fgg_armorprofs.lst`**

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

Leather	TYPE:Light
Padded	TYPE:Light
Studded Leather	TYPE:Light
Brigandine	TYPE:Medium
Scale Mail	TYPE:Medium
Chain Mail	TYPE:Medium
Splint Mail	TYPE:Heavy
Banded Mail	TYPE:Heavy
Bronze Plate Mail	TYPE:Heavy
Plate Mail	TYPE:Heavy
Field Plate	TYPE:Heavy
Full Plate	TYPE:Heavy
```

- [ ] **Step 3: Populate `fgg_shieldprofs.lst`**

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

Buckler	TYPE:Shield
Small Shield	TYPE:Shield
Medium Shield	TYPE:Shield
Body Shield	TYPE:Shield
```

- [ ] **Step 4: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_weaponprofs.lst data/adnd2e/fgg_core/fgg_armorprofs.lst data/adnd2e/fgg_core/fgg_shieldprofs.lst
git commit -m "feat: add weapon, armor, and shield proficiency definitions from FG&G"
```

### Task 8: Create Base Classes — Warriors

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_classes.lst`

- [ ] **Step 1: Add Fighter, Paladin, and Ranger**

Each warrior class needs: HD, THAC0/BAB progression (via BONUS:COMBAT|BAB), saving throw progression, WP/NWP slot pools, armor/weapon proficiencies, XP variables per level, and class features at appropriate levels.

Write the complete Fighter, Paladin, and Ranger class entries with:
- Header line: `CLASS:<Name>	HD:<die>	TYPE:PC.Base	ABB:<abbr>	MAXLEVEL:20	SOURCEPAGE:p.xx`
- Skill points line: `CLASS:<Name>	STARTSKILLPTS:2`
- Armor/weapon proficiencies via AUTO: tags
- Level lines (1-20) with:
  - `BONUS:COMBAT|BAB|<value>|TYPE=Base.REPLACE` (Warrior: +1/level, so BAB=CL)
  - Save values at level breakpoints via `BONUS:SAVE|BASE.<save>|<value>`
  - WP pool grants: 4 at L1, +1 every 3 levels
  - NWP pool grants: 3 at L1, +1 every 3 levels
  - XP required variable: `BONUS:VAR|XPRequired|<value>`
  - Class features (Fighter: multiple attacks at 7 and 13; Paladin: lay on hands, detect evil, turn undead at L3; Ranger: tracking, two-weapon at L1)

Warrior THAC0 progression (BAB): Level 1=1, 2=2, 3=3... 20=20 (i.e., BAB=CL).
So `BONUS:COMBAT|BAB|CL|TYPE=Base.REPLACE` on each class.

Warrior saving throws (FG&G):
- L1-2: PP/D 14, RSW 16, P/P 15, BW 17, Sp 17
- L3-4: PP/D 13, RSW 15, P/P 14, BW 16, Sp 16
- L5-6: PP/D 11, RSW 13, P/P 12, BW 13, Sp 14
- L7-8: PP/D 10, RSW 12, P/P 11, BW 12, Sp 13
- L9-10: PP/D 8, RSW 10, P/P 9, BW 9, Sp 11
- L11-12: PP/D 7, RSW 9, P/P 8, BW 8, Sp 10
- L13-14: PP/D 5, RSW 7, P/P 6, BW 5, Sp 8
- L15-16: PP/D 4, RSW 6, P/P 5, BW 4, Sp 7
- L17+: PP/D 3, RSW 5, P/P 4, BW 4, Sp 6

Fighter XP: 0, 2000, 4000, 8000, 16000, 32000, 64000, 125000, 250000, 500000, 750000, 1000000, 1250000, 1500000, 1750000, 2000000, 2250000, 2500000, 2750000, 3000000
Paladin/Ranger XP: 0, 2250, 4500, 9000, 18000, 36000, 75000, 150000, 300000, 600000, 900000, 1200000, 1500000, 1800000, 2100000, 2400000, 2700000, 3000000, 3300000, 3600000

Due to file size, the implementor should write these as complete class entries following the patterns shown in the OSRIC dataset reference. The key template for a warrior class header is:

```
CLASS:Fighter	HD:10	TYPE:PC.Base	ABB:Ftr	MAXLEVEL:20	SOURCEPAGE:p.17
CLASS:Fighter	STARTSKILLPTS:2
CLASS:Fighter	AUTO:ARMORPROF|TYPE=Light|TYPE=Medium|TYPE=Heavy
CLASS:Fighter	AUTO:SHIELDPROF|TYPE=Shield
1	BONUS:COMBAT|BAB|CL|TYPE=Base.REPLACE	BONUS:SAVE|BASE.Paralyzation/Poison/Death|14	BONUS:SAVE|BASE.Rod/Staff/Wand|16	BONUS:SAVE|BASE.Petrification/Polymorph|15	BONUS:SAVE|BASE.Breath Weapon|17	BONUS:SAVE|BASE.Spell|17	BONUS:VAR|XPRequired|0	BONUS:ABILITYPOOL|Weapon Proficiencies|4	BONUS:ABILITYPOOL|Non-Weapon Proficiencies|3
2	BONUS:VAR|XPRequired|2000
3	BONUS:SAVE|BASE.Paralyzation/Poison/Death|13	BONUS:SAVE|BASE.Rod/Staff/Wand|15	BONUS:SAVE|BASE.Petrification/Polymorph|14	BONUS:SAVE|BASE.Breath Weapon|16	BONUS:SAVE|BASE.Spell|16	BONUS:VAR|XPRequired|4000
4	BONUS:VAR|XPRequired|8000	BONUS:ABILITYPOOL|Weapon Proficiencies|1	BONUS:ABILITYPOOL|Non-Weapon Proficiencies|1
# ... continue for all 20 levels with saves changing at breakpoints, WP every 3 levels, NWP every 3 levels
7	BONUS:SAVE|BASE.Paralyzation/Poison/Death|10	BONUS:SAVE|BASE.Rod/Staff/Wand|12	BONUS:SAVE|BASE.Petrification/Polymorph|11	BONUS:SAVE|BASE.Breath Weapon|12	BONUS:SAVE|BASE.Spell|13	BONUS:VAR|XPRequired|64000	BONUS:ABILITYPOOL|Weapon Proficiencies|1	BONUS:ABILITYPOOL|Non-Weapon Proficiencies|1	ABILITY:Special Ability|AUTOMATIC|Fighter ~ Multiple Attacks 3/2
13	BONUS:SAVE|BASE.Paralyzation/Poison/Death|5	BONUS:SAVE|BASE.Rod/Staff/Wand|7	BONUS:SAVE|BASE.Petrification/Polymorph|6	BONUS:SAVE|BASE.Breath Weapon|5	BONUS:SAVE|BASE.Spell|8	BONUS:VAR|XPRequired|1250000	BONUS:ABILITYPOOL|Weapon Proficiencies|1	BONUS:ABILITYPOOL|Non-Weapon Proficiencies|1	ABILITY:Special Ability|AUTOMATIC|Fighter ~ Multiple Attacks 2/1
```

Write the complete 20-level entries for Fighter, Paladin, and Ranger.

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_classes.lst
git commit -m "feat: add warrior classes (Fighter, Paladin, Ranger) with FG&G progression tables"
```

### Task 9: Create Base Classes — Priests

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_classes.lst`

- [ ] **Step 1: Add Cleric and Druid**

Priest THAC0/BAB progression: improves by 2 every 3 levels.
- L1-3: BAB 0 (THAC0 20)
- L4-6: BAB 2 (THAC0 18)
- L7-9: BAB 4 (THAC0 16)
- L10-12: BAB 6 (THAC0 14)
- L13-15: BAB 8 (THAC0 12)
- L16-18: BAB 10 (THAC0 10)
- L19-20: BAB 12 (THAC0 8)

Priest saving throws (FG&G):
- L1-3: PP/D 10, RSW 14, P/P 13, BW 16, Sp 15
- L4-6: PP/D 9, RSW 13, P/P 12, BW 15, Sp 14
- L7-9: PP/D 7, RSW 11, P/P 10, BW 13, Sp 12
- L10-12: PP/D 6, RSW 10, P/P 9, BW 12, Sp 11
- L13-15: PP/D 5, RSW 9, P/P 8, BW 11, Sp 10
- L16-18: PP/D 4, RSW 8, P/P 7, BW 10, Sp 9
- L19+: PP/D 2, RSW 6, P/P 5, BW 8, Sp 7

Priest spell slots (CAST tag): Cleric progression from FG&G.
Cleric CAST: 1=1, 2=2, 3=2,1, 4=3,2, 5=3,3,1, 6=3,3,2, 7=3,3,2,1, 8=3,3,3,2, 9=4,4,3,2,1, 10=4,4,3,3,2, 11=5,4,4,3,2,1, 12=6,5,5,3,2,2, 13=6,6,6,4,2,2, 14=6,6,6,5,3,2,1, 15=6,6,6,6,4,2,1, 16=7,7,7,6,4,3,1, 17=7,7,7,7,5,3,2, 18=8,8,8,8,6,4,2, 19=9,9,8,8,6,4,2, 20=9,9,9,8,7,5,2

WP: 2 initial, +1 every 4 levels. NWP: 4 initial, +1 every 3 levels.

Cleric XP: 0, 1500, 3000, 6000, 13000, 27500, 55000, 110000, 225000, 450000, 675000, 900000, 1125000, 1350000, 1575000, 1800000, 2025000, 2250000, 2475000, 2700000
Druid XP: 0, 2000, 4000, 7500, 12500, 20000, 35000, 60000, 90000, 125000, 200000, 300000, 750000, 1500000, 3000000, 3500000 (then varies for grand druid hierarchy)

Write complete Cleric and Druid entries.

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_classes.lst
git commit -m "feat: add priest classes (Cleric, Druid) with FG&G progression and spell tables"
```

### Task 10: Create Base Classes — Wizards

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_classes.lst`

- [ ] **Step 1: Add Mage and Illusionist**

Wizard THAC0/BAB: improves by 1 every 3 levels.
- L1-3: BAB 0 (THAC0 20)
- L4-6: BAB 1 (THAC0 19)
- L7-9: BAB 2 (THAC0 18)
- L10-12: BAB 3 (THAC0 17)
- L13-15: BAB 4 (THAC0 16)
- L16-18: BAB 5 (THAC0 15)
- L19-20: BAB 6 (THAC0 14)

Wizard saving throws (FG&G):
- L1-5: PP/D 14, RSW 11, P/P 13, BW 15, Sp 12
- L6-10: PP/D 13, RSW 9, P/P 11, BW 13, Sp 10
- L11-15: PP/D 11, RSW 7, P/P 9, BW 11, Sp 8
- L16-20: PP/D 10, RSW 5, P/P 7, BW 9, Sp 6

Mage spell slots (CAST tag): 1=1, 2=2, 3=2,1, 4=3,2, 5=4,2,1, 6=4,2,2, 7=4,3,2,1, 8=4,3,3,2, 9=4,3,3,2,1, 10=4,4,3,2,2, 11=4,4,4,3,3, 12=4,4,4,4,4,1, 13=5,5,5,4,4,2, 14=5,5,5,4,4,2,1, 15=5,5,5,5,5,2,1, 16=5,5,5,5,5,3,2,1, 17=5,5,5,5,5,3,3,2, 18=5,5,5,5,5,3,3,2,1, 19=5,5,5,5,5,3,3,3,1, 20=5,5,5,5,5,4,3,3,2

WP: 1 initial, +1 every 6 levels. NWP: 4 initial, +1 every 3 levels.
Mages cannot wear armor. Limited weapon list (dagger, quarterstaff, dart, sling).

Mage XP: 0, 2500, 5000, 10000, 20000, 40000, 60000, 90000, 135000, 250000, 375000, 750000, 1125000, 1500000, 1875000, 2250000, 2625000, 3000000, 3375000, 3750000

Write complete Mage and Illusionist entries.

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_classes.lst
git commit -m "feat: add wizard classes (Mage, Illusionist) with FG&G progression and spell tables"
```

### Task 11: Create Base Classes — Rogues

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_classes.lst`

- [ ] **Step 1: Add Thief and Bard**

Rogue THAC0/BAB: improves by 1 every 2 levels.
- L1-2: BAB 0 (THAC0 20)
- L3-4: BAB 1 (THAC0 19)
- L5-6: BAB 2 (THAC0 18)
- L7-8: BAB 3 (THAC0 17)
- L9-10: BAB 4 (THAC0 16)
- L11-12: BAB 5 (THAC0 15)
- L13-14: BAB 6 (THAC0 14)
- L15-16: BAB 7 (THAC0 13)
- L17-18: BAB 8 (THAC0 12)
- L19-20: BAB 9 (THAC0 11)

Rogue saving throws (FG&G):
- L1-4: PP/D 13, RSW 14, P/P 12, BW 16, Sp 15
- L5-8: PP/D 12, RSW 12, P/P 11, BW 15, Sp 13
- L9-12: PP/D 11, RSW 10, P/P 10, BW 14, Sp 11
- L13-16: PP/D 10, RSW 8, P/P 9, BW 13, Sp 9
- L17-20: PP/D 9, RSW 6, P/P 8, BW 12, Sp 7

Thief gets: thief skill point pool (60 at L1, 30 per level), backstab multiplier, Read Languages at L4, Use Scrolls at L10.
Bard gets: subset of thief skills, wizard spells (as mage -2 levels), lore ability, inspire allies.

Thief/Bard XP: 0, 1250, 2500, 5000, 10000, 20000, 40000, 70000, 110000, 160000, 220000, 440000, 660000, 880000, 1100000, 1320000, 1540000, 1760000, 1980000, 2200000

WP: 2 initial, +1 every 4 levels. NWP: 3 initial, +1 every 4 levels.
Thieves: leather armor only. Limited weapon list.

Write complete Thief and Bard entries.

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_classes.lst
git commit -m "feat: add rogue classes (Thief, Bard) with FG&G progression tables"
```

### Task 12: Create Multiclass and Psionicist Entries

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_classes.lst`

- [ ] **Step 1: Add multiclass combo entries**

Multiclass combos from FG&G Table 2.3. Each is a separate class entry that combines features of both component classes. HD is averaged. Best saves used. BAB uses best progression.

Combos to add:
- Dwarf: Fighter/Cleric, Fighter/Thief, Cleric/Thief
- Elf: Fighter/Mage, Fighter/Thief, Mage/Thief, Fighter/Mage/Thief, Cleric/Fighter, Cleric/Mage, Cleric/Fighter/Mage
- Gnome: Fighter/Illusionist, Fighter/Cleric, Fighter/Thief, Cleric/Illusionist, Cleric/Thief, Illusionist/Thief
- Half-Elf: Cleric/Fighter, Cleric/Ranger, Cleric/Mage, Fighter/Mage, Fighter/Thief, Mage/Thief, Fighter/Mage/Cleric, Fighter/Mage/Thief
- Halfling: Cleric/Fighter, Fighter/Thief

Each combo entry has a `DESC:WARNING` tag listing which races may normally take this combo.

- [ ] **Step 2: Add Psionicist skeleton class**

```
CLASS:Psionicist	HD:6	TYPE:PC.Base	ABB:Psi	MAXLEVEL:20	SOURCEPAGE:p.0
CLASS:Psionicist	STARTSKILLPTS:2
# Psionicist class - users fill from The Complete Psionics Handbook
# THAC0 group: Wizard
# WP: 2 initial, +1 every 5 levels
# NWP: 3 initial, +1 every 3 levels
1	BONUS:VAR|XPRequired|0	DEFINE:PSP|0	DEFINE:MAC|10	DEFINE:MTHAC0|20
```

- [ ] **Step 3: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_classes.lst
git commit -m "feat: add multiclass combos and psionicist skeleton"
```

---

## Phase 5: Abilities

### Task 13: Create Racial and Class Abilities

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_abilities.lst`

- [ ] **Step 1: Add racial abilities**

Internal container abilities for each race, plus individual racial special abilities:

- Dwarf: save bonus vs. magic/poison (+CON bonus to saves vs. wands/spells/poison), detect stonework (slopes, new construction, shifting walls, traps), infravision 60'
- Elf: 90% resistance to sleep/charm, detect secret doors (1 in 6 passive, 2 in 6 active), infravision 60', surprise bonus
- Gnome: save bonus vs. magic, detect underground (slopes, unsafe walls, depth, direction), infravision 60'
- Half-Elf: 30% resistance to sleep/charm, detect secret doors (1 in 6 active), infravision 30'
- Halfling: save bonus vs. magic/poison, surprise bonus (+4 to surprise rolls when alone/halfling party), infravision 30'
- Half-Orc: infravision 60'

- [ ] **Step 2: Add class abilities**

- Fighter: Multiple Attacks 3/2 (L7), Multiple Attacks 2/1 (L13), Weapon Specialization
- Paladin: Detect Evil, Lay on Hands, Turn Undead (as cleric -2), Holy Sword bonus, Disease Immunity
- Ranger: Tracking, Two-Weapon Fighting, Animal Empathy, Hide in Shadows/Move Silently (at high level)
- Cleric: Turn Undead
- Druid: Druid's Cant, Woodland Stride, Trackless Step, Immunity to Fey Charm, Shape Change (L7)
- Mage: (spellcasting handled by CAST tags)
- Illusionist: (spellcasting handled by CAST tags)
- Thief: Backstab x2/x3/x4/x5, Read Languages (L4), Use Scrolls (L10)
- Bard: Lore, Inspire Allies, Counter Song

- [ ] **Step 3: Add thief skill abilities**

Each thief skill as a selectable ability with BONUS:VAR tracking the percentage. Base values per FG&G:
- Pick Pockets: base 15%
- Open Locks: base 10%
- Find/Remove Traps: base 5%
- Move Silently: base 10%
- Hide in Shadows: base 5%
- Detect Noise: base 15%
- Climb Walls: base 60%
- Read Languages: base 0%

Plus racial modifiers, DEX modifiers, and armor modifiers applied via BONUS:VAR with prerequisites.

- [ ] **Step 4: Add turn undead abilities**

Turn undead results table encoded as abilities with DEFINE/BONUS:VAR for each undead type vs. priest level.

- [ ] **Step 5: Add percentile strength abilities**

Five choices: 18/01-50, 18/51-75, 18/76-90, 18/91-99, 18/00. Each modifies StrHitAdj, StrDmgAdj, StrWeightAllow via BONUS:VAR.

```
# Exceptional Strength - only available to warriors with STR 18
Exceptional Strength (18/01-50)	CATEGORY:Special Ability	TYPE:ExceptionalStrength	BONUS:VAR|StrHitAdj|1	BONUS:VAR|StrDmgAdj|3	BONUS:VAR|StrWeightAllow|25	DESC:Exceptional Strength 18/01-50
Exceptional Strength (18/51-75)	CATEGORY:Special Ability	TYPE:ExceptionalStrength	BONUS:VAR|StrHitAdj|2	BONUS:VAR|StrDmgAdj|3	BONUS:VAR|StrWeightAllow|50	DESC:Exceptional Strength 18/51-75
Exceptional Strength (18/76-90)	CATEGORY:Special Ability	TYPE:ExceptionalStrength	BONUS:VAR|StrHitAdj|2	BONUS:VAR|StrDmgAdj|4	BONUS:VAR|StrWeightAllow|75	DESC:Exceptional Strength 18/76-90
Exceptional Strength (18/91-99)	CATEGORY:Special Ability	TYPE:ExceptionalStrength	BONUS:VAR|StrHitAdj|2	BONUS:VAR|StrDmgAdj|5	BONUS:VAR|StrWeightAllow|125	DESC:Exceptional Strength 18/91-99
Exceptional Strength (18/00)	CATEGORY:Special Ability	TYPE:ExceptionalStrength	BONUS:VAR|StrHitAdj|3	BONUS:VAR|StrDmgAdj|6	BONUS:VAR|StrWeightAllow|225	DESC:Exceptional Strength 18/00
```

- [ ] **Step 6: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_abilities.lst
git commit -m "feat: add racial abilities, class abilities, thief skills, turn undead, and percentile strength"
```

---

## Phase 6: Skills (Non-Weapon Proficiencies)

### Task 14: Create Non-Weapon Proficiencies

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_skills.lst`

- [ ] **Step 1: Populate with FG&G NWP list**

Each NWP as a skill entry with KEYSTAT, modifier, slots required, and group type.

Format: `<Name>	KEYSTAT:<ABB>	USEUNTRAINED:NO	TYPE:<Group>	SOURCEPAGE:p.35`

Groups: General, Warrior, Priest, Rogue, Wizard (mapped to TYPE tags).

Include all core NWPs from FG&G Chapter 6:

General (available to all): Agriculture, Animal Handling, Animal Training, Artistic Ability, Blacksmithing, Brewing, Carpentry, Cobbling, Cooking, Dancing, Direction Sense, Etiquette, Fire-building, Fishing, Gaming, Heraldry, Languages Modern, Leatherworking, Mining, Navigation, Pottery, Reading/Writing, Riding Land-based, Riding Airborne, Rope Use, Seamanship, Seamstress/Tailor, Singing, Stonemasonry, Swimming, Weather Sense, Weaving

Warrior: Animal Lore, Armorer, Blind-fighting, Bowyer/Fletcher, Charioteering, Endurance, Hunting, Mountaineering, Running, Set Snares, Survival, Tracking, Weaponsmithing

Wizard: Alchemy, Ancient History, Astrology, Engineering, Gem Cutting, Herbalism, Languages Ancient, Religion, Spellcraft

Priest: Healing, Herbalism, Local History, Musical Instrument, Religion

Rogue: Appraising, Disguise, Forgery, Gem Cutting, Jumping, Local History, Musical Instrument, Reading Lips, Set Snares, Tightrope Walking, Tumbling, Ventriloquism

(Some NWPs appear in multiple groups — use TYPE with multiple period-separated values, e.g., `TYPE:Priest.Wizard`)

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_skills.lst
git commit -m "feat: add non-weapon proficiencies from FG&G"
```

---

## Phase 7: Equipment

### Task 15: Create Weapons

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_equipment.lst`

- [ ] **Step 1: Add all weapons from FG&G Chapter 7**

Each weapon entry with: PROFICIENCY, TYPE, COST, WT, DAMAGE (S/M via DAMAGE tag), EQMOD for large damage, speed factor, SIZE, WIELD.

AD&D 2e has dual damage (vs S/M and vs L). PCGen's DAMAGE tag handles the primary damage. The vs. Large damage can be tracked via a DEFINE variable (DamageLarge) on each weapon.

Format example:
```
Long Sword	PROFICIENCY:WEAPON|Long Sword	TYPE:Weapon.Melee.Martial.Slashing	COST:15	WT:4	DAMAGE:1d8	CRITMULT:x2	CRITRANGE:1	WIELD:OneHanded	SIZE:M	DEFINE:DamageLarge|0	BONUS:VAR|DamageLarge|12	DEFINE:SpeedFactor|0	BONUS:VAR|SpeedFactor|5
```

Include all weapons from the FG&G weapon tables (axes, bows, crossbows, blunt weapons, picks, daggers, swords, polearms, spears/lances, thrown/misc). Full list with exact damage, cost, weight, speed factor, and type from the research data.

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_equipment.lst
git commit -m "feat: add weapons from FG&G equipment tables"
```

### Task 16: Create Armor and General Equipment

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_equipment.lst`

- [ ] **Step 1: Add all armor from FG&G**

Each armor entry with PROFICIENCY, TYPE, COST, WT, and AC bonus. Remember: internally ascending, so we convert FG&G's descending AC to ascending bonus.

Conversion: AC bonus = 10 - (FG&G AC value). So Plate Mail (AC 3) = bonus of 7.

```
Leather	PROFICIENCY:ARMOR|Leather	TYPE:Armor.Light	COST:5	WT:15	BONUS:COMBAT|AC|2|TYPE=Armor	SOURCEPAGE:p.43
Padded	PROFICIENCY:ARMOR|Padded	TYPE:Armor.Light	COST:4	WT:10	BONUS:COMBAT|AC|2|TYPE=Armor	SOURCEPAGE:p.43
Studded Leather	PROFICIENCY:ARMOR|Studded Leather	TYPE:Armor.Light	COST:20	WT:25	BONUS:COMBAT|AC|3|TYPE=Armor	SOURCEPAGE:p.43
Brigandine	PROFICIENCY:ARMOR|Brigandine	TYPE:Armor.Medium	COST:120	WT:35	BONUS:COMBAT|AC|4|TYPE=Armor	SOURCEPAGE:p.43
Scale Mail	PROFICIENCY:ARMOR|Scale Mail	TYPE:Armor.Medium	COST:120	WT:40	BONUS:COMBAT|AC|4|TYPE=Armor	SOURCEPAGE:p.43
Chain Mail	PROFICIENCY:ARMOR|Chain Mail	TYPE:Armor.Medium	COST:75	WT:40	BONUS:COMBAT|AC|5|TYPE=Armor	SOURCEPAGE:p.43
Splint Mail	PROFICIENCY:ARMOR|Splint Mail	TYPE:Armor.Heavy	COST:80	WT:40	BONUS:COMBAT|AC|6|TYPE=Armor	SOURCEPAGE:p.43
Banded Mail	PROFICIENCY:ARMOR|Banded Mail	TYPE:Armor.Heavy	COST:200	WT:35	BONUS:COMBAT|AC|6|TYPE=Armor	SOURCEPAGE:p.43
Bronze Plate Mail	PROFICIENCY:ARMOR|Bronze Plate Mail	TYPE:Armor.Heavy	COST:400	WT:45	BONUS:COMBAT|AC|6|TYPE=Armor	SOURCEPAGE:p.43
Plate Mail	PROFICIENCY:ARMOR|Plate Mail	TYPE:Armor.Heavy	COST:600	WT:50	BONUS:COMBAT|AC|7|TYPE=Armor	SOURCEPAGE:p.43
Field Plate	PROFICIENCY:ARMOR|Field Plate	TYPE:Armor.Heavy	COST:2000	WT:60	BONUS:COMBAT|AC|8|TYPE=Armor	SOURCEPAGE:p.43
Full Plate	PROFICIENCY:ARMOR|Full Plate	TYPE:Armor.Heavy	COST:4000	WT:70	BONUS:COMBAT|AC|9|TYPE=Armor	SOURCEPAGE:p.43
```

Shields (-1 AC bonus = +1 internally):
```
Buckler	PROFICIENCY:SHIELD|Buckler	TYPE:Shield	COST:1	WT:3	BONUS:COMBAT|AC|1|TYPE=Shield	SOURCEPAGE:p.43
Small Shield	PROFICIENCY:SHIELD|Small Shield	TYPE:Shield	COST:3	WT:5	BONUS:COMBAT|AC|1|TYPE=Shield	SOURCEPAGE:p.43
Medium Shield	PROFICIENCY:SHIELD|Medium Shield	TYPE:Shield	COST:7	WT:8	BONUS:COMBAT|AC|1|TYPE=Shield	SOURCEPAGE:p.43
Body Shield	PROFICIENCY:SHIELD|Body Shield	TYPE:Shield	COST:10	WT:15	BONUS:COMBAT|AC|1|TYPE=Shield	SOURCEPAGE:p.43
```

- [ ] **Step 2: Add general adventuring equipment**

Standard gear: rope, torches, lanterns, rations, backpack, bedroll, flint & steel, mirror, waterskin, thieves' tools, holy symbol, spell component pouch, etc. From FG&G Chapter 7.

- [ ] **Step 3: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_equipment.lst
git commit -m "feat: add armor, shields, and adventuring gear from FG&G"
```

### Task 17: Create Equipment Modifiers

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_equipmods.lst`

- [ ] **Step 1: Add magic item enhancement modifiers**

Framework for +1 through +5 weapons and armor, plus stat-modifying item templates.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Weapon enhancements
Plus 1 (Weapon)	KEY:PLUS1W	TYPE:Weapon.Enhancement	PLUS:1	BONUS:WEAPON|TOHIT|1|TYPE=Enhancement	BONUS:WEAPON|DAMAGE|1|TYPE=Enhancement	NAMEOPT:TEXT=+1	ITYPE:Magic
Plus 2 (Weapon)	KEY:PLUS2W	TYPE:Weapon.Enhancement	PLUS:2	BONUS:WEAPON|TOHIT|2|TYPE=Enhancement	BONUS:WEAPON|DAMAGE|2|TYPE=Enhancement	NAMEOPT:TEXT=+2	ITYPE:Magic
Plus 3 (Weapon)	KEY:PLUS3W	TYPE:Weapon.Enhancement	PLUS:3	BONUS:WEAPON|TOHIT|3|TYPE=Enhancement	BONUS:WEAPON|DAMAGE|3|TYPE=Enhancement	NAMEOPT:TEXT=+3	ITYPE:Magic
Plus 4 (Weapon)	KEY:PLUS4W	TYPE:Weapon.Enhancement	PLUS:4	BONUS:WEAPON|TOHIT|4|TYPE=Enhancement	BONUS:WEAPON|DAMAGE|4|TYPE=Enhancement	NAMEOPT:TEXT=+4	ITYPE:Magic
Plus 5 (Weapon)	KEY:PLUS5W	TYPE:Weapon.Enhancement	PLUS:5	BONUS:WEAPON|TOHIT|5|TYPE=Enhancement	BONUS:WEAPON|DAMAGE|5|TYPE=Enhancement	NAMEOPT:TEXT=+5	ITYPE:Magic

# Armor enhancements
Plus 1 (Armor)	KEY:PLUS1A	TYPE:Armor.Shield.Enhancement	PLUS:1	BONUS:COMBAT|AC|1|TYPE=ArmorEnhancement	NAMEOPT:TEXT=+1	ITYPE:Magic
Plus 2 (Armor)	KEY:PLUS2A	TYPE:Armor.Shield.Enhancement	PLUS:2	BONUS:COMBAT|AC|2|TYPE=ArmorEnhancement	NAMEOPT:TEXT=+2	ITYPE:Magic
Plus 3 (Armor)	KEY:PLUS3A	TYPE:Armor.Shield.Enhancement	PLUS:3	BONUS:COMBAT|AC|3|TYPE=ArmorEnhancement	NAMEOPT:TEXT=+3	ITYPE:Magic
Plus 4 (Armor)	KEY:PLUS4A	TYPE:Armor.Shield.Enhancement	PLUS:4	BONUS:COMBAT|AC|4|TYPE=ArmorEnhancement	NAMEOPT:TEXT=+4	ITYPE:Magic
Plus 5 (Armor)	KEY:PLUS5A	TYPE:Armor.Shield.Enhancement	PLUS:5	BONUS:COMBAT|AC|5|TYPE=ArmorEnhancement	NAMEOPT:TEXT=+5	ITYPE:Magic

# Stat modification templates (for items like Gauntlets of Ogre Power)
STR Enhancement	KEY:STRENH	TYPE:Misc.Enhancement	BONUS:STAT|STR|%CHOICE|TYPE=Enhancement	CHOOSE:NUMBER|MIN=1|MAX=25|TITLE=STR Value	NAMEOPT:NONAME	ITYPE:Magic
DEX Enhancement	KEY:DEXENH	TYPE:Misc.Enhancement	BONUS:STAT|DEX|%CHOICE|TYPE=Enhancement	CHOOSE:NUMBER|MIN=1|MAX=25|TITLE=DEX Value	NAMEOPT:NONAME	ITYPE:Magic
CON Enhancement	KEY:CONENH	TYPE:Misc.Enhancement	BONUS:STAT|CON|%CHOICE|TYPE=Enhancement	CHOOSE:NUMBER|MIN=1|MAX=25|TITLE=CON Value	NAMEOPT:NONAME	ITYPE:Magic
INT Enhancement	KEY:INTENH	TYPE:Misc.Enhancement	BONUS:STAT|INT|%CHOICE|TYPE=Enhancement	CHOOSE:NUMBER|MIN=1|MAX=25|TITLE=INT Value	NAMEOPT:NONAME	ITYPE:Magic
WIS Enhancement	KEY:WISENH	TYPE:Misc.Enhancement	BONUS:STAT|WIS|%CHOICE|TYPE=Enhancement	CHOOSE:NUMBER|MIN=1|MAX=25|TITLE=WIS Value	NAMEOPT:NONAME	ITYPE:Magic
CHA Enhancement	KEY:CHAENH	TYPE:Misc.Enhancement	BONUS:STAT|CHA|%CHOICE|TYPE=Enhancement	CHOOSE:NUMBER|MIN=1|MAX=25|TITLE=CHA Value	NAMEOPT:NONAME	ITYPE:Magic

# Save modifiers
Save Bonus	KEY:SAVEBONUS	TYPE:Misc.Enhancement	BONUS:SAVE|Paralyzation/Poison/Death,Rod/Staff/Wand,Petrification/Polymorph,Breath Weapon,Spell|%CHOICE|TYPE=Enhancement	CHOOSE:NUMBER|MIN=1|MAX=5|TITLE=Save Bonus	NAMEOPT:NONAME	ITYPE:Magic

# AC bonus (for rings of protection, etc.)
Deflection AC	KEY:DEFLAC	TYPE:Misc.Enhancement	BONUS:COMBAT|AC|%CHOICE|TYPE=Deflection	CHOOSE:NUMBER|MIN=1|MAX=5|TITLE=AC Bonus	NAMEOPT:NONAME	ITYPE:Magic

# Material types
STEEL	KEY:STEEL	TYPE:BaseMaterial	NAMEOPT:NONAME	ITYPE:Metal
IRON	KEY:IRON	TYPE:BaseMaterial	NAMEOPT:NONAME	ITYPE:Metal
WOOD	KEY:WOOD	TYPE:BaseMaterial	NAMEOPT:NONAME	ITYPE:Wood
LEATHER_MAT	KEY:LTHR	TYPE:BaseMaterial	NAMEOPT:NONAME	ITYPE:Leather
```

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_equipmods.lst
git commit -m "feat: add equipment modifiers for magic items and stat enhancements"
```

---

## Phase 8: Spells

### Task 18: Create Wizard Spells

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_spells.lst`

- [ ] **Step 1: Add all wizard (Mage) spells levels 1-9**

From FG&G Appendix A. Each spell needs: CLASSES, SCHOOL, TYPE, COMPS, CASTTIME, RANGE, TARGETAREA or DURATION, SAVEINFO, DESC (brief mechanical description).

Format:
```
Magic Missile	CLASSES:Mage=1	SCHOOL:Evocation	TYPE:Arcane	COMPS:V,S	CASTTIME:1	RANGE:60 ft + 10 ft/level	DURATION:Instantaneous	SAVEINFO:None	SPELLRES:No	DESC:Creates 1 missile + 1 per 2 levels above 1st (max 5), each dealing 1d4+1 damage.	SOURCEPAGE:p.120
```

Include all spells from the FG&G Mage spell list (approximately 180 spells across levels 1-9). Key spells per level include:

Level 1: Burning Hands, Charm Person, Detect Magic, Feather Fall, Grease, Identify, Light, Magic Missile, Protection from Evil, Read Magic, Shield, Sleep, etc.
Level 2: Continual Light, Darkness 15' Radius, Detect Invisibility, ESP, Invisibility, Knock, Levitate, Mirror Image, Web, etc.
Level 3: Clairvoyance, Dispel Magic, Fireball, Fly, Haste, Hold Person, Lightning Bolt, Slow, etc.
Level 4: Charm Monster, Confusion, Dimension Door, Ice Storm, Polymorph Other, Polymorph Self, Stoneskin, Wall of Fire, etc.
Level 5: Cloudkill, Cone of Cold, Feeblemind, Hold Monster, Passwall, Telekinesis, Teleport, Wall of Force, Wall of Stone, etc.
Level 6: Chain Lightning, Disintegrate, Globe of Invulnerability, Guards and Wards, Legend Lore, etc.
Level 7: Delayed Blast Fireball, Finger of Death, Mass Invisibility, Phase Door, Power Word Stun, Reverse Gravity, etc.
Level 8: Antipathy-Sympathy, Clone, Incendiary Cloud, Mass Charm, Mind Blank, Power Word Blind, etc.
Level 9: Astral Spell, Gate, Meteor Swarm, Power Word Kill, Prismatic Sphere, Shape Change, Time Stop, Wish, etc.

- [ ] **Step 2: Add Illusionist spells (levels 1-7)**

Separate spell entries for illusionist-specific spells with CLASSES:Illusionist=N.

- [ ] **Step 3: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_spells.lst
git commit -m "feat: add wizard and illusionist spells from FG&G"
```

### Task 19: Create Priest Spells

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_spells.lst`

- [ ] **Step 1: Add Cleric spells (levels 1-7)**

From FG&G Appendix A. Same format as wizard spells but TYPE:Divine and CLASSES:Cleric=N.

Key spells: Bless, Cure Light Wounds, Detect Evil, Light, Protection from Evil, Sanctuary (L1); Aid, Augury, Chant, Find Traps, Hold Person, Silence 15' Radius, Spiritual Weapon (L2); Animate Dead, Continual Light, Cure Blindness, Cure Disease, Dispel Magic, Prayer, Remove Curse (L3); Cure Serious Wounds, Divination, Neutralize Poison, Protection from Evil 10' Radius, Tongues (L4); Cure Critical Wounds, Flame Strike, Raise Dead, True Seeing (L5); Blade Barrier, Heal, Word of Recall (L6); Holy Word, Regenerate, Restoration, Resurrection (L7).

- [ ] **Step 2: Add Druid spells (levels 1-7)**

CLASSES:Druid=N with TYPE:Divine.

- [ ] **Step 3: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_spells.lst
git commit -m "feat: add priest and druid spells from FG&G"
```

---

## Phase 9: Monsters

### Task 20: Create Monster Entries

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_monsters.lst`

- [ ] **Step 1: Add monsters from FG&G Appendix C**

Each monster as a race entry. ~140+ creatures. Format:

```
Goblin	STARTFEATS:0	SIZE:S	MOVE:Walk,60	FACE:5	REACH:5	VISION:Infravision (60')	RACETYPE:Humanoid	MONSTERCLASS:Humanoid:1	CR:1	SOURCEPAGE:p.320	DEFINE:MonsterTHAC0|20	BONUS:COMBAT|BAB|0
```

Organize by creature type. Include at minimum:
- Undead (with TurnUndeadType variable): Skeleton, Zombie, Ghoul, Ghast, Shadow, Wight, Wraith, Mummy, Spectre, Vampire, Ghost, Lich
- Dragons: Red, Blue, Green, Black, White (at minimum)
- Giants: Hill, Stone, Frost, Fire, Cloud, Storm
- Humanoids: Goblin, Hobgoblin, Bugbear, Orc, Gnoll, Kobold, Ogre, Troll
- Animals: Bear, Wolf, Horse, War Horse, Mule
- Magical Beasts: Basilisk, Cockatrice, Griffon, Manticore, Owlbear, Rust Monster
- Demons/Devils: Framework entries (details user-filled)
- Classic: Beholder, Gelatinous Cube, Mimic, Rust Monster, Stirge

Each creature needs: SIZE, MOVE, RACETYPE, MONSTERCLASS for HD, AC (via BONUS:COMBAT|AC|N|TYPE=NaturalArmor), attacks, special abilities as ability references, alignment restrictions.

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_monsters.lst
git commit -m "feat: add bestiary with 140+ monsters from FG&G"
```

---

## Phase 10: Templates, Kits, and Supporting Files

### Task 21: Create Templates

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_templates.lst`

- [ ] **Step 1: Add multiclass HP templates**

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Multiclass HP averaging
Multiclass x2	BONUS:HP|CURRENTMAX|/2	TYPE:Multiclass	VISIBLE:NO
Multiclass x3	BONUS:HP|CURRENTMAX|/3	TYPE:Multiclass	VISIBLE:NO

# Dual-Class template (framework)
Dual-Class	VISIBLE:YES	DESC:Old class abilities are dormant until new class level exceeds old class level.	DEFINE:DualClassOldLevel|0	DEFINE:DualClassDormant|1

# Lycanthrope template (framework - users fill details)
Lycanthrope	VISIBLE:YES	DESC:Lycanthrope template - user fills from source book.	RACETYPE:Shapechanger

# Undead template (framework)
Undead Creature	VISIBLE:YES	DESC:Undead creature template.	RACETYPE:Undead	HITDIE:12

# Wild Talent (psionics scaffolding)
Wild Talent	VISIBLE:YES	DESC:Character has a latent psionic wild talent. Fill from Complete Psionics Handbook.	DEFINE:PSP|0	BONUS:ABILITYPOOL|Psionic Devotions|1
```

- [ ] **Step 2: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_templates.lst
git commit -m "feat: add templates for multiclass, dual-class, lycanthrope, undead, and wild talent"
```

### Task 22: Create Remaining Supporting Files

**Files:**
- Modify: `data/adnd2e/fgg_core/fgg_deities.lst`
- Modify: `data/adnd2e/fgg_core/fgg_domains.lst`
- Modify: `data/adnd2e/fgg_core/fgg_kits.lst`
- Modify: `data/adnd2e/fgg_core/fgg_biosettings.lst`
- Modify: `data/adnd2e/fgg_core/fgg_companionmods.lst`

- [ ] **Step 1: Create `fgg_deities.lst` framework**

A few example deities showing the format, with comments explaining how to add more.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Deities are campaign-specific. Add your own following this format:
# <Name>	ALIGN:<alignment>	DEITYWEAP:<weapon>	DOMAINS:<domain1>,<domain2>	DESC:<description>	SYMBOL:<holy symbol>	PANTHEON:<pantheon name>

# Example entry (remove or modify for your campaign):
The Maker	ALIGN:LG	DEITYWEAP:Warhammer	DESC:Example deity - god of creation and craft.	SYMBOL:An anvil	PANTHEON:Example
```

- [ ] **Step 2: Create `fgg_domains.lst` framework**

Priest spell spheres as domains.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Priest Spell Spheres (modeled as domains)
# Major access = full spell list; Minor access = spells up to 3rd level only
All	DESC:Universal sphere - all priests have access.
Animal	DESC:Spells relating to animals and animal behavior.
Astral	DESC:Spells involving the Astral Plane.
Charm	DESC:Spells that affect the minds of others.
Combat	DESC:Spells useful in combat situations.
Creation	DESC:Spells that create something from nothing.
Divination	DESC:Spells that reveal information.
Elemental	DESC:Spells dealing with the four elements.
Guardian	DESC:Protective and warding spells.
Healing	DESC:Spells that cure wounds and diseases.
Necromantic	DESC:Spells dealing with death and undeath.
Plant	DESC:Spells affecting plant life.
Protection	DESC:Spells that protect and defend.
Summoning	DESC:Spells that call creatures or forces.
Sun	DESC:Spells dealing with light and solar energy.
Weather	DESC:Spells affecting weather and climate.
```

- [ ] **Step 3: Create `fgg_kits.lst` framework**

Empty framework with comments showing kit format.

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Kits (2e subclasses/archetypes) are book-specific.
# Add kits from Complete Fighter's Handbook, Complete Thief's Handbook, etc.
# Format:
# STARTPACK:<Kit Name>	EQUIPBUY:0	PREMULT:1,[!PRERACE:1,%],[PRERACE:1,<Race>]	VISIBLE:QUALIFY
# RACE:<Race>	!PRERACE:1,%
# NAME:<Default Name>
# SKILL:<Skill>	RANK:<ranks>
# GEAR:<Item>	QTY:<quantity>	LOCATION:Carried
```

- [ ] **Step 4: Create `fgg_biosettings.lst`**

Age, height, weight tables for PC races from FG&G.

```
AGESET:0|Adulthood

RACENAME:Human%	CLASS:Fighter,Paladin,Ranger[BASEAGEADD:1d4]|Mage,Illusionist[BASEAGEADD:2d8]|Cleric,Druid[BASEAGEADD:1d4]|Thief,Bard[BASEAGEADD:1d6]
RACENAME:Human%	SEX:Male[BASEHT:66|HTDIEROLL:2d6|BASEWT:140|WTDIEROLL:6d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]Female[BASEHT:61|HTDIEROLL:2d6|BASEWT:100|WTDIEROLL:6d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]
RACENAME:Human%	BASEAGE:15	MAXAGE:90	AGEDIEROLL:2d20	HAIR:Black|Brown|Blond|Red	EYES:Brown|Blue|Green|Hazel	SKINTONE:Pale|Fair|Tanned|Dark

RACENAME:Dwarf%	CLASS:Fighter[BASEAGEADD:5d6]|Cleric[BASEAGEADD:10d6]|Thief[BASEAGEADD:2d6]
RACENAME:Dwarf%	SEX:Male[BASEHT:43|HTDIEROLL:1d10|BASEWT:130|WTDIEROLL:4d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]Female[BASEHT:41|HTDIEROLL:1d10|BASEWT:105|WTDIEROLL:4d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]
RACENAME:Dwarf%	BASEAGE:40	MAXAGE:350	AGEDIEROLL:4d30	HAIR:Black|Brown|Red|Gray	EYES:Brown|Blue	SKINTONE:Ruddy|Tanned|Fair

RACENAME:Elf%	CLASS:Fighter,Ranger[BASEAGEADD:5d6]|Mage[BASEAGEADD:10d6]|Cleric[BASEAGEADD:10d6]|Thief[BASEAGEADD:5d6]
RACENAME:Elf%	SEX:Male[BASEHT:55|HTDIEROLL:1d10|BASEWT:90|WTDIEROLL:3d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]Female[BASEHT:50|HTDIEROLL:1d10|BASEWT:70|WTDIEROLL:3d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]
RACENAME:Elf%	BASEAGE:100	MAXAGE:750	AGEDIEROLL:10d20	HAIR:Black|Silver|Gold|Copper	EYES:Blue|Green|Gold|Violet	SKINTONE:Fair|Pale|Bronze

RACENAME:Gnome%	CLASS:Fighter[BASEAGEADD:5d4]|Illusionist[BASEAGEADD:10d4]|Cleric[BASEAGEADD:7d4]|Thief[BASEAGEADD:3d6]
RACENAME:Gnome%	SEX:Male[BASEHT:38|HTDIEROLL:1d6|BASEWT:72|WTDIEROLL:5d4|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]Female[BASEHT:36|HTDIEROLL:1d6|BASEWT:68|WTDIEROLL:5d4|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]
RACENAME:Gnome%	BASEAGE:60	MAXAGE:500	AGEDIEROLL:6d30	HAIR:Gray|White|Brown	EYES:Blue|Brown	SKINTONE:Tan|Brown|Gray

RACENAME:Half-Elf%	CLASS:Fighter,Ranger[BASEAGEADD:3d4]|Mage[BASEAGEADD:6d6]|Cleric,Druid[BASEAGEADD:4d4]|Thief,Bard[BASEAGEADD:3d6]
RACENAME:Half-Elf%	SEX:Male[BASEHT:60|HTDIEROLL:2d6|BASEWT:110|WTDIEROLL:3d12|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]Female[BASEHT:58|HTDIEROLL:2d6|BASEWT:85|WTDIEROLL:3d12|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]
RACENAME:Half-Elf%	BASEAGE:15	MAXAGE:250	AGEDIEROLL:6d10	HAIR:Brown|Black|Blond|Red|Silver	EYES:Brown|Blue|Green|Hazel	SKINTONE:Fair|Tanned|Olive

RACENAME:Halfling%	CLASS:Fighter[BASEAGEADD:1d4]|Cleric[BASEAGEADD:2d4]|Thief[BASEAGEADD:2d4]
RACENAME:Halfling%	SEX:Male[BASEHT:32|HTDIEROLL:2d8|BASEWT:52|WTDIEROLL:5d4|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]Female[BASEHT:30|HTDIEROLL:2d8|BASEWT:48|WTDIEROLL:5d4|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]
RACENAME:Halfling%	BASEAGE:20	MAXAGE:150	AGEDIEROLL:5d10	HAIR:Brown|Sandy|Black	EYES:Brown|Blue|Hazel	SKINTONE:Ruddy|Tanned|Fair

RACENAME:Half-Orc%	CLASS:Fighter[BASEAGEADD:1d4]|Cleric[BASEAGEADD:2d4]|Thief[BASEAGEADD:1d4]
RACENAME:Half-Orc%	SEX:Male[BASEHT:60|HTDIEROLL:2d10|BASEWT:140|WTDIEROLL:6d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]Female[BASEHT:58|HTDIEROLL:2d10|BASEWT:110|WTDIEROLL:6d10|TOTALWT:BASEWT+(HTDIEROLL*WTDIEROLL)]
RACENAME:Half-Orc%	BASEAGE:12	MAXAGE:60	AGEDIEROLL:2d10	HAIR:Black|Dark Brown|Gray	EYES:Brown|Gray|Red	SKINTONE:Grayish|Green-tinged|Sallow

AGESET:1|Middle Age	BONUS:STAT|STR,CON,DEX|-1	BONUS:STAT|INT,WIS,CHA|1
AGESET:2|Old	BONUS:STAT|STR,CON,DEX|-2	BONUS:STAT|INT,WIS|1
AGESET:3|Venerable	BONUS:STAT|STR,CON,DEX|-1	BONUS:STAT|INT,WIS|1
```

- [ ] **Step 5: Create `fgg_companionmods.lst` framework**

```
SOURCELONG:For Gold and Glory	SOURCESHORT:FGG	SOURCEWEB:https://www.drivethrurpg.com/en/product/156530/for-gold-glory	SOURCEDATE:2015-01

# Wizard Familiars
FOLLOWER:Familiar=1	TYPE:Familiar	HD:1	ABILITY:Special Ability|AUTOMATIC|Familiar Bond

# Paladin War Horse
FOLLOWER:Mount=1	TYPE:Mount	HD:5

# Ranger Animal Companion (framework - details from source books)
FOLLOWER:Animal Companion=1	TYPE:Animal Companion	HD:2
```

- [ ] **Step 6: Commit**

```bash
git add data/adnd2e/fgg_core/fgg_deities.lst data/adnd2e/fgg_core/fgg_domains.lst data/adnd2e/fgg_core/fgg_kits.lst data/adnd2e/fgg_core/fgg_biosettings.lst data/adnd2e/fgg_core/fgg_companionmods.lst
git commit -m "feat: add deities, domains, kits, bio settings, and companion mods"
```

---

## Phase 11: Documentation and Final Assembly

### Task 23: Create README and Documentation

**Files:**
- Create: `docs/README.md`

- [ ] **Step 1: Write README**

Include:
- Project description (AD&D 2e framework for PCGen, based on FG&G OGC)
- Installation instructions (copy system/ and data/ to PCGen 6.08.00RC10)
- How to use (select game mode, load source)
- How to add your own content (adding races, classes, spells, equipment, monsters)
- How to override FG&G defaults (.MOD entries)
- How to add kits from Complete Handbooks
- How to add psionics content
- Attribution and licensing (OGL, FG&G, OSRIC references)
- Links to FG&G free PDF
- Contributing guidelines

- [ ] **Step 2: Commit**

```bash
git add docs/README.md
git commit -m "docs: add README with installation and usage instructions"
```

### Task 24: Create .gitignore and Initial Git Setup

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Create `.gitignore`**

```
# OS files
.DS_Store
Thumbs.db
desktop.ini

# Editor files
*.swp
*.swo
*~
.vscode/
.idea/

# PCGen runtime files
*.pcg
*.log
```

- [ ] **Step 2: Initialize git repo if needed, make initial commit structure**

```bash
git init
git add .gitignore
git commit -m "chore: add .gitignore"
```

- [ ] **Step 3: Verify complete file list**

Run `find . -name "*.lst" -o -name "*.pcc" | sort` and verify all expected files are present and tracked by git.

---

## Phase 12: Verification and Polish

### Task 25: Full PCGen Verification

- [ ] **Step 1: Install PCGen 6.08.00RC10**

Download and install if not already done.

- [ ] **Step 2: Copy files to PCGen**

```bash
cp -r system/gameModes/adnd2e/ <pcgen-install>/system/gameModes/
cp -r data/adnd2e/ <pcgen-install>/data/
```

- [ ] **Step 3: Launch PCGen and test**

1. Start PCGen
2. Select "AD&D 2e" game mode
3. Load "AD&D 2e Framework" source
4. Check log for parse errors — fix any issues
5. Create a test character:
   - Select Human race
   - Select Fighter class
   - Verify ability scores work (set STR to 18, verify percentile strength option appears)
   - Verify saving throws display correctly
   - Verify weapon proficiency pool appears with correct count
   - Verify NWP pool appears
   - Add equipment (Long Sword, Chain Mail) — verify AC calculates
6. Create a test Elf Fighter/Mage multiclass
   - Verify level limits warning appears
   - Verify spell slots display
7. Create a test Dwarf Cleric
   - Verify turn undead ability appears
   - Verify priest spell slots with Wisdom bonus
8. Create a test Human Thief
   - Verify thief skills appear with correct base percentages
   - Verify backstab multiplier displays

- [ ] **Step 4: Fix any issues found and commit**

```bash
git add -A
git commit -m "fix: resolve PCGen load errors from verification testing"
```

### Task 26: Push to Remote

- [ ] **Step 1: Push to GitHub**

```bash
git remote add origin https://github.com/mountogdengc/pcgen-add2e-framework.git
git branch -M main
git push -u origin main
```

---

## Summary of All Tasks

| Task | Phase | Description | Files |
|------|-------|-------------|-------|
| 1 | Game Mode | Create adnd2e game mode (10 files) | system/gameModes/adnd2e/* |
| 2 | Core Dataset | PCC manifest + OGL licensing | fgg__campaign.pcc, OGL.txt, LICENSE |
| 3 | Core Dataset | Alignments, saves, ability scores | fgg__align/saves/stats.lst |
| 4 | Core Dataset | Ability categories + stub files | fgg_abilitycategories.lst + 18 stubs |
| 5 | Races | Languages | fgg_languages.lst |
| 6 | Races | Seven PC races | fgg_races.lst |
| 7 | Classes | Weapon/armor/shield proficiency definitions | fgg_*profs.lst |
| 8 | Classes | Warrior classes (Fighter, Paladin, Ranger) | fgg_classes.lst |
| 9 | Classes | Priest classes (Cleric, Druid) | fgg_classes.lst |
| 10 | Classes | Wizard classes (Mage, Illusionist) | fgg_classes.lst |
| 11 | Classes | Rogue classes (Thief, Bard) | fgg_classes.lst |
| 12 | Classes | Multiclass combos + Psionicist skeleton | fgg_classes.lst |
| 13 | Abilities | Racial, class, thief skills, turn undead, percentile STR | fgg_abilities.lst |
| 14 | Skills | Non-weapon proficiencies | fgg_skills.lst |
| 15 | Equipment | Weapons | fgg_equipment.lst |
| 16 | Equipment | Armor + general gear | fgg_equipment.lst |
| 17 | Equipment | Equipment modifiers (magic items) | fgg_equipmods.lst |
| 18 | Spells | Wizard + Illusionist spells | fgg_spells.lst |
| 19 | Spells | Priest + Druid spells | fgg_spells.lst |
| 20 | Monsters | Bestiary (140+ creatures) | fgg_monsters.lst |
| 21 | Templates | Multiclass, dual-class, lycanthrope, undead, wild talent | fgg_templates.lst |
| 22 | Supporting | Deities, domains, kits, bio settings, companions | fgg_deities/domains/kits/biosettings/companionmods.lst |
| 23 | Docs | README and documentation | docs/README.md |
| 24 | Setup | .gitignore and git init | .gitignore |
| 25 | Verification | Full PCGen testing | (verification only) |
| 26 | Deploy | Push to GitHub | (git push) |
