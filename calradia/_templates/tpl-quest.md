---
type: quest
name: "{{title}}"
quest-giver:
quest-type: side # main | side | personal | faction
status: available # available | active | completed | failed | abandoned
priority: medium # low | medium | high | critical
locations: []
people: []
reward: ""
level-range: ""
description: ""
sessions: []
tags:
  - quest
---

# {{title}}

## Hook


## Objectives
- [ ]

## Key NPCs

```dataview
TABLE attitude AS "Attitude", home AS "Location"
FROM "Compendium/People"
WHERE contains(this.people, file.link)
```

## Locations

```dataview
TABLE place-type AS "Type"
FROM "Compendium/Places"
WHERE contains(this.locations, file.link)
```

## Rewards


## Complications


## DM Notes

