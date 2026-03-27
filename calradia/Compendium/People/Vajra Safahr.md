---
type: person
name: "Vajra Safahr"
aliases:
  - "The Blackstaff"
location: [1800, 1350]
mapmarker: npc
home: "[[Waterdeep]]"
faction:
attitude: neutral
relationships:
  - person: "[[Laeral Silverhand]]"
    relation: "political ally"
description: "The current Blackstaff of Waterdeep, wielder of the Blackstaff artifact and protector of the city's magical defenses."
portrait:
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

# Vajra Safahr

```statblock
name: Vajra Safahr
size: Medium
type: humanoid
subtype: human
alignment: Lawful Neutral
ac: 14
hp: 126
hit_dice: 18d8+18
speed: 30 ft.
stats: [10, 14, 12, 20, 16, 13]
saves:
  - Int: 11
  - Wis: 9
skillsaves:
  - Arcana: 15
  - History: 11
  - Investigation: 11
senses: passive Perception 13
languages: Common, Dwarvish, Elvish, Draconic, Celestial
cr: "13"
traits:
  - name: The Blackstaff
    desc: "Vajra wields the Blackstaff, a sentient artifact that grants her access to the memories and spells of all previous Blackstaffs. The staff has 50 charges and regains 1d6+4 charges daily at dawn."
  - name: Magic Resistance
    desc: Vajra has advantage on saving throws against spells and other magical effects while holding the Blackstaff.
  - name: Spellcasting
    desc: "Vajra is an 18th-level spellcaster. Her spellcasting ability is Intelligence (spell save DC 19, +11 to hit with spell attacks). She has the following wizard spells prepared: Cantrips (at will): fire bolt, mage hand, message, prestidigitation. 1st level (4 slots): shield, magic missile, detect magic. 2nd level (3 slots): misty step, hold person. 3rd level (3 slots): counterspell, fireball, fly. 4th level (3 slots): dimension door, polymorph. 5th level (3 slots): wall of force, telekinesis. 6th level (1 slot): chain lightning. 7th level (1 slot): forcecage. 8th level (1 slot): maze. 9th level (1 slot): wish."
actions:
  - name: Blackstaff Strike
    desc: "Melee Weapon Attack: +11 to hit, reach 5 ft., one target. Hit: 9 (1d6 + 5) bludgeoning damage plus 9 (2d8) force damage."
```

---

## Portrait


## Description
Vajra is a young, intense woman who carries the immense weight of being the Blackstaff — the archmage responsible for Waterdeep's magical defenses. She inherited the role and the sentient Blackstaff artifact, which contains the spirits of all previous Blackstaffs.

## Personality
**Ideal:** "Knowledge is the greatest shield."
**Bond:** The Blackstaff and the magical heritage of Waterdeep.
**Flaw:** Overwhelmed by the voices of past Blackstaffs; sometimes struggles to maintain her own identity.

## Details

| | |
|---|---|
| **Home** | `=this.home` |
| **Faction** | `=this.faction` |
| **Attitude** | `=this.attitude` |
| **Status** | `=this.status` |

## DM Notes
- The Blackstaff can grant her access to the memories and spells of all previous wielders.
- She is young for the role and sometimes uncertain, but fiercely determined.
