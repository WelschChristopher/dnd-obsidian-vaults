---
type: faction
name: "Aserai"
color: "#C4A647"
aliases: []
leader:
headquarters:
alignment:
goals: []
allies: []
enemies: []
description: ""
status: active
tags:
  - faction
  - calradia
---

# Aserai

## Description


## Members

```dataview
TABLE race AS "Race", home AS "Location", attitude AS "Attitude"
FROM "Compendium/People"
WHERE faction = this.file.link
SORT name ASC
```

## Settlements

```dataview
TABLE place-type AS "Type", location AS "Location"
FROM "Compendium/Places"
WHERE faction = this.file.link
SORT place-type ASC, name ASC
```

## DM Notes

