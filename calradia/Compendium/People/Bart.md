---
type: person
name: Bart
race: Half-Orc
class: Fighter
level: 5
home: "[[Waterdeep]]"
faction: "[[Zhentarim]]"
attitude: hostile
portrait: "[[bart.jpeg]]"
image: "_assets/portraits/bart.jpeg"
player-visible: false
statblock: true
size: Medium
creature_type: humanoid (half-orc)
alignment: Neutral Evil
ac: 16
hp: 52
hit_dice: 8d8+16
speed: 30 ft.
stats:
  - 18
  - 12
  - 14
  - 10
  - 11
  - 8
saves:
  - Str: 6
  - Con: 4
skillsaves:
  - Athletics: 6
  - Intimidation: 3
senses: darkvision 60 ft., passive Perception 10
languages: Common, Orc
cr: 3
traits:
  - name: Relentless Endurance
    desc: When Bart is reduced to 0 hit points but not killed outright, he can drop to 1 hit point instead. He can't use this feature again until he finishes a long rest.
  - name: Savage Attacks
    desc: When Bart scores a critical hit with a melee weapon attack, he can roll one of the weapon's damage dice one additional time and add it to the extra damage of the critical hit.
actions:
  - name: Multiattack
    desc: Bart makes two greataxe attacks.
  - name: Greataxe
    desc: "Melee Weapon Attack: +6 to hit, reach 5 ft., one target. Hit: 10 (1d12 + 4) slashing damage."
  - name: Handaxe
    desc: "Melee or Ranged Weapon Attack: +6 to hit, reach 5 ft. or range 20/60 ft., one target. Hit: 7 (1d6 + 4) slashing damage."
reactions:
  - name: Parry
    desc: Bart adds 2 to his AC against one melee attack that would hit him. To do so, he must see the attacker and be wielding a melee weapon.
status: alive
cssclasses:
  - dm-person-layout
tags:
  - person
  - example
---

# Bart

```statblock
name: Bart
size: Medium
type: humanoid (half-orc)
alignment: Neutral Evil
ac: 16 (chain mail)
hp: 52
hit_dice: 8d8+16
speed: 30 ft.
stats: [18, 12, 14, 10, 11, 8]
saves:
  - Str: 6
  - Con: 4
skillsaves:
  - Athletics: 6
  - Intimidation: 3
senses: darkvision 60 ft., passive Perception 10
languages: Common, Orc
cr: 3
traits:
  - name: Relentless Endurance
    desc: "When Bart is reduced to 0 hit points but not killed outright, he can drop to 1 hit point instead. He can't use this feature again until he finishes a long rest."
  - name: Savage Attacks
    desc: "When Bart scores a critical hit with a melee weapon attack, he can roll one of the weapon's damage dice one additional time and add it to the extra damage of the critical hit."
actions:
  - name: Multiattack
    desc: "Bart makes two greataxe attacks."
  - name: Greataxe
    desc: "Melee Weapon Attack: +6 to hit, reach 5 ft., one target. Hit: 10 (1d12 + 4) slashing damage."
  - name: Handaxe
    desc: "Melee or Ranged Weapon Attack: +6 to hit, reach 5 ft. or range 20/60 ft., one target. Hit: 7 (1d6 + 4) slashing damage."
reactions:
  - name: Parry
    desc: "Bart adds 2 to his AC against one melee attack that would hit him. To do so, he must see the attacker and be wielding a melee weapon."
```

---

![[bart.jpeg]]

## Description
A scarred half-orc enforcer who works for the Zhentarim in Waterdeep's dock ward. Known for his short temper and his fondness for his greataxe, which he calls "Kindness."

## Personality
**Ideal:** Power — respect is earned through fear.
**Bond:** His greataxe "Kindness" — never lets it out of his sight.
**Flaw:** Short temper; escalates situations unnecessarily.

## Details

| | |
|---|---|
| **Race** | Half-Orc |
| **Class** | Fighter 5 |
| **Home** | `=this.home` |
| **Faction** | `=this.faction` |
| **Attitude** | `=this.attitude` |
| **Status** | `=this.status` |

## DM Notes
- Bart runs a protection racket on the docks
- Reports to a Zhentarim lieutenant in Baldur's Gate
- Has a soft spot for stray cats (potential leverage)
