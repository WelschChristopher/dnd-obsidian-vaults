---
type: place
name: "{{title}}"
aliases: []
place-type: # world | continent | region | city | district | building | dungeon | room | wilderness
parent:
map-image:
map-note:
map-bounds:
location:
mapmarker: # city | town | village | building | dungeon | poi | quest
population:
government:
description: ""
factions: []
inhabitants: []
connected-places: []
player-visible: false
status: active # active | ruined | hidden | unknown
tags:
  - place
---

# {{title}}

## Description


## History


## Notable Features


## Current Events


## Locations

```dataview
TABLE place-type AS "Type", description AS "Description"
FROM "Compendium/Places"
WHERE parent = this.file.link
SORT place-type ASC, name ASC
```

## Inhabitants

```dataview
TABLE race AS "Race", class AS "Class", attitude AS "Attitude"
FROM "Compendium/People"
WHERE home = this.file.link
SORT attitude ASC, name ASC
```

## Active Quests

```dataview
TABLE quest-type AS "Type", status AS "Status", priority AS "Priority"
FROM "Compendium/Quests"
WHERE contains(locations, this.file.link) AND status != "completed"
SORT priority DESC
```

## DM Notes

