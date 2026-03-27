---
type: faction
name: "Zhentarim"
color: "#2E2E2E"
aliases:
  - "The Black Network"
leader:
headquarters:
alignment: Lawful Evil
goals:
  - "Amass wealth and power"
  - "Control trade routes across Faerun"
allies: []
enemies:
  - "[[Harpers]]"
description: "An unscrupulous shadow network that seeks to expand its influence through commerce and subterfuge."
status: active
tags:
  - faction
  - example
---

# Zhentarim

## Description
The Zhentarim, or Black Network, is an unscrupulous shadow network that seeks to expand its influence and power throughout Faerun. They deal in mercenaries, smuggling, and information brokering.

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
