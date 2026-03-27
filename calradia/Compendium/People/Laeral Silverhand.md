---
type: person
name: "Laeral Silverhand"
aliases:
  - "The Open Lord"
  - "Lady Silverhand"
location: [1650, 1100]
mapmarker: npc
home: "[[Waterdeep]]"
faction:
attitude: friendly
relationships:
  - person: "[[Durnan]]"
    relation: "ally and friend"
description: "The Open Lord of Waterdeep, one of the Seven Sisters, and a Chosen of Mystra."
portrait: "_assets/portraits/laeral.png"
player-visible: true
status: alive
cssclasses:
  - dm-person-layout
tags:
  - person
  - npc
  - map/waterdeep
  - example
---

# Laeral Silverhand

```statblock
name: Laeral Silverhand
size: Medium
type: humanoid
subtype: human
alignment: Chaotic Good
ac: 15
hp: 228
hit_dice: 24d8+72
speed: 30 ft.
stats: [13, 17, 16, 20, 18, 19]
saves:
  - Int: 11
  - Wis: 10
skillsaves:
  - Arcana: 17
  - History: 11
  - Insight: 10
  - Persuasion: 10
senses: truesight 60 ft., passive Perception 14
languages: Common, Draconic, Dwarvish, Elvish, Giant, Infernal
cr: "17"
traits:
  - name: Magic Resistance
    desc: Laeral has advantage on saving throws against spells and other magical effects.
  - name: Spellcasting
    desc: "Laeral is a 20th-level spellcaster. Her spellcasting ability is Intelligence (spell save DC 19, +11 to hit with spell attacks). She has the following wizard spells prepared: Cantrips (at will): fire bolt, light, mage hand, minor illusion, prestidigitation. 1st level (4 slots): detect magic, mage armor, magic missile, shield. 2nd level (3 slots): detect thoughts, mirror image, misty step. 3rd level (3 slots): counterspell, fly, lightning bolt. 4th level (3 slots): banishment, greater invisibility, stoneskin. 5th level (3 slots): cone of cold, scrying, wall of force. 6th level (2 slots): globe of invulnerability, true seeing. 7th level (2 slots): prismatic spray, teleport. 8th level (1 slot): feeblemind, power word stun. 9th level (1 slot): power word kill."
actions:
  - name: Silverhand
    desc: "Melee Spell Attack: +11 to hit, reach 5 ft., one target. Hit: 18 (4d8) force damage."
  - name: Spellfire (Recharge 5-6)
    desc: "Laeral channels raw magical energy in a 30-foot cone. Each creature in the area must make a DC 19 Dexterity saving throw, taking 45 (10d8) force damage on a failed save, or half as much on a successful one."
```

---

## Portrait
![[laeral.png]]

## Description
Laeral Silverhand is an ageless, silver-haired woman of striking beauty and commanding presence. As the Open Lord of Waterdeep, she is the public face of the city's government. She is one of the legendary Seven Sisters, all daughters of the goddess Mystra.

## Personality
**Ideal:** "Waterdeep must remain free and strong — a beacon for all."
**Bond:** The city of Waterdeep and its people.
**Flaw:** Can be imperious and secretive, even with allies.

## Background
Laeral has lived for centuries, surviving the Spellplague and the Sundering. She returned to public life to serve as Open Lord after Dagult Neverember was exposed as corrupt.

## Details

| | |
|---|---|
| **Home** | `=this.home` |
| **Faction** | `=this.faction` |
| **Attitude** | `=this.attitude` |
| **Status** | `=this.status` |

## DM Notes
- Laeral is aware of most major plots in Waterdeep but chooses when to intervene carefully.
- She can be a powerful ally or a terrifying enemy.
