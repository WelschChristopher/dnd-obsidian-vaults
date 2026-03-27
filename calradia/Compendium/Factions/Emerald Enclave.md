---
type: faction
name: "Emerald Enclave"
color: "#228B22"
aliases:
  - "The Enclave"
leader:
headquarters:
alignment: Neutral
goals:
  - "Preserve the natural order"
  - "Destroy unnatural threats to the wild"
allies: []
enemies: []
description: "A far-ranging group of druids and rangers who protect the natural world from those who would destroy it."
status: active
tags:
  - faction
  - example
---

# Emerald Enclave

## Description
A widespread group of wilderness survivalists who preserve the natural order while rooting out unnatural threats. Members include druids, rangers, and barbarians.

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

## DM Notes
