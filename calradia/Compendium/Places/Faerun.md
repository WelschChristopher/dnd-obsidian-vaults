---
type: place
name: "Faerun"
aliases:
  - "The Forgotten Realms"
place-type: continent
parent:
map-image: "_assets/maps/world-map.png"
map-note: "[[World Map]]"
map-bounds: [0, 0, 4096, 4096]
location:
mapmarker:
population:
government:
description: "The western continent of Toril, home to countless kingdoms, ancient ruins, and untold adventures."
factions: []
inhabitants: []
connected-places: []
player-visible: true
status: active
tags:
  - place
  - continent
  - example
---

# Faerun

## Description
Faerun is the western continent of the world of Toril. It is a land of diverse cultures, powerful magic, and ancient mysteries. From the frozen wastes of Icewind Dale to the jungles of Chult, Faerun offers endless variety for those bold enough to explore.

## History
The history of Faerun stretches back tens of thousands of years, marked by the rise and fall of great empires: Netheril, the elven Court, the dwarven kingdoms of Deep Shanatar, and many more.

## Notable Features
- **The Sword Coast** — The most well-known stretch of western Faerun
- **The Underdark** — A vast network of caverns beneath the surface
- **The Sea of Fallen Stars** — The great inland sea at the heart of the continent

## Locations

```dataview
TABLE place-type AS "Type", description AS "Description"
FROM "Compendium/Places"
WHERE parent = this.file.link
SORT place-type ASC, name ASC
```

## DM Notes

