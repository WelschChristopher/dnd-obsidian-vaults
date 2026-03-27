---
type: faction
name: "Lords' Alliance"
color: "#DAA520"
aliases:
  - "The Alliance"
leader:
headquarters: "[[Waterdeep]]"
alignment: Lawful Neutral
goals:
  - "Ensure the safety and prosperity of cities and settlements"
  - "Maintain a strong coalition against threats"
allies:
  - "[[Harpers]]"
enemies: []
description: "A coalition of rulers from cities across Faerun who band together for mutual defense and prosperity."
status: active
tags:
  - faction
  - example
---

# Lords' Alliance

## Description
A coalition of rulers from cities and towns across Faerun who band together for mutual defense and prosperity. Member cities include Waterdeep, Neverwinter, Baldur's Gate, and Silverymoon.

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
