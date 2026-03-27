---
type: faction
name: "{{title}}"
aliases: []
leader:
headquarters:
alignment:
goals: []
allies: []
enemies: []
description: ""
status: active # active | disbanded | hidden | destroyed
tags:
  - faction
---

# {{title}}

## Description


## Goals


## Members

```dataview
TABLE race AS "Race", home AS "Location", attitude AS "Attitude"
FROM "Compendium/People"
WHERE faction = this.file.link
SORT name ASC
```

## Influence

```dataview
TABLE place-type AS "Type"
FROM "Compendium/Places"
WHERE contains(factions, this.file.link)
SORT name ASC
```

## Allies & Enemies


## DM Notes

