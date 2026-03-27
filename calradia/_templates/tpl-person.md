---
type: person
name: "{{title}}"
aliases: []
location:
mapmarker: npc
home:
faction:
attitude: neutral
relationships: []
description: ""
portrait:
player-visible: false
status: alive
cssclasses:
  - dm-person-layout
tags:
  - person
---

# {{title}}

```statblock
name: {{title}}
size: Medium
type: humanoid
subtype: ""
alignment:
ac:
hp:
speed: 30 ft.
stats: [10, 10, 10, 10, 10, 10]
saves:
  - Str: 0
skillsaves:
  - Perception: 0
senses: passive Perception 10
languages: Common
cr:
traits:
  - name:
    desc: ""
actions:
  - name:
    desc: ""
reactions:
  - name:
    desc: ""
```

---

## Portrait
`=this.portrait`

## Description


## Personality
**Ideal:**
**Bond:**
**Flaw:**

## Background


## Details

| | |
|---|---|
| **Home** | `=this.home` |
| **Faction** | `=this.faction` |
| **Attitude** | `=this.attitude` |
| **Status** | `=this.status` |

## Relationships

```dataview
TABLE relationship AS "Relationship"
FROM "Compendium/People"
WHERE any(relationships, (r) => contains(meta(r.person).path, this.file.name))
```

## Inventory


## Quests Involved

```dataview
TABLE quest-type AS "Type", status AS "Status"
FROM "Compendium/Quests"
WHERE contains(people, this.file.link)
```

## DM Notes

