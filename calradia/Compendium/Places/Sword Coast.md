---
type: place
name: "Sword Coast"
aliases:
  - "The Sword Coast North"
place-type: region
parent: "[[Faerun]]"
map-image: "_assets/maps/sword-coast.jpg"
map-note: "[[Sword Coast Map]]"
map-bounds: [0, 0, 6600, 10200]
location: [2100, 1200]
mapmarker: poi
population:
government:
description: "A narrow band of territory along the western coast of Faerun, stretching from Waterdeep to Baldur's Gate."
factions:
  - "[[Harpers]]"
  - "[[Lords' Alliance]]"
inhabitants: []
connected-places: []
player-visible: true
status: active
tags:
  - place
  - region
  - map/faerun
  - example
---

# Sword Coast

## Description
The Sword Coast is a narrow band of territory on the western coast of Faerun. It is a frontier land, dotted with city-states and plagued by monsters, pirates, and worse. Despite the dangers, it is one of the most traveled and traded regions in all of Faerun.

## History
Named for the white cliffs that line much of the coast, the Sword Coast has been home to wave after wave of settlers. The great cities of Waterdeep, Baldur's Gate, and Neverwinter stand as beacons of civilization amid the wilds.

## Notable Features
- **The High Road** — The main trade route connecting Waterdeep to Baldur's Gate
- **The Mere of Dead Men** — A vast, haunted swamp north of Waterdeep
- **The Trollclaws** — Dangerous hills between Baldur's Gate and Waterdeep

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

## DM Notes

