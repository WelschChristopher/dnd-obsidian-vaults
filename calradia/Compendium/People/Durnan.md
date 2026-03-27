---
type: person
name: Durnan
aliases:
  - The Wanderer
  - Durnan the Wanderer
location:
  - 2010
  - 1445
mapmarker: npc
home: "[[The Yawning Portal]]"
faction: "[[Harpers]]"
attitude: friendly
relationships:
  - person: "[[Laeral Silverhand]]"
    relation: ally and friend
  - person: "[[Mirt]]"
    relation: old adventuring companion
description: The grizzled owner of the Yawning Portal tavern, a legendary retired adventurer.
portrait: _assets/portraits/durnan.png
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

# Durnan

```statblock
name: Durnan
size: Medium
type: humanoid
subtype: human
alignment: Neutral Good
ac: 18
hp: 180
hit_dice: 20d10+60
speed: 30 ft.
stats: [20, 14, 16, 12, 16, 14]
saves:
  - Str: 11
  - Con: 9
skillsaves:
  - Athletics: 11
  - Perception: 9
  - Survival: 9
senses: passive Perception 19
languages: Common, Dwarvish, Elvish
cr: "12"
traits:
  - name: Indomitable (3/day)
    desc: Durnan can reroll a failed saving throw. He must use the new roll.
  - name: Second Wind (1/short rest)
    desc: Durnan regains 1d10+20 hit points as a bonus action.
actions:
  - name: Multiattack
    desc: Durnan makes three attacks with his greatsword.
  - name: Greatsword
    desc: "Melee Weapon Attack: +11 to hit, reach 5 ft., one target. Hit: 12 (2d6 + 5) slashing damage."
  - name: Action Surge (1/short rest)
    desc: Durnan takes an additional action on his turn.
reactions:
  - name: Parry
    desc: Durnan adds 4 to his AC against one melee attack that would hit him.
```

---

## Portrait
![[durnan.png]]

## Description
Durnan is a powerfully built, weathered human man who appears to be in his fifties but is actually much older, having spent time in Undermountain where aging works differently. He runs the Yawning Portal with quiet efficiency and keeps a watchful eye on everyone who enters.

## Personality
**Ideal:** "Every soul deserves a fair chance — but only one."
**Bond:** The Yawning Portal and the safety of Waterdeep.
**Flaw:** Trusts almost no one completely. Keeps his past close to his chest.

## Background
Durnan explored Undermountain extensively in his youth, amassing a fortune that he used to build the Yawning Portal directly over the main entrance. He is one of the few people alive who has been to the deepest levels and returned.

## Details

| | |
|---|---|
| **Home** | `=this.home` |
| **Faction** | `=this.faction` |
| **Attitude** | `=this.attitude` |
| **Status** | `=this.status` |

## Inventory
- Greatsword +1
- Plate armor
- Keys to the Yawning Portal
- Rope (300 ft., attached to the well winch)

## DM Notes
- Durnan is a secret Harper agent. He reports unusual activity in Undermountain.
- He will not tolerate violence in his tavern. Anyone who starts a fight gets tossed out — or down the well.
