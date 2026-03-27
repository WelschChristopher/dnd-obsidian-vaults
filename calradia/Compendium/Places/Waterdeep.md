---
type: place
name: "Waterdeep"
aliases:
  - "City of Splendors"
  - "Crown of the North"
place-type: city
parent: "[[Sword Coast]]"
map-image: "_assets/maps/waterdeep.png"
map-note: "[[Waterdeep Map]]"
map-bounds: [0, 0, 4096, 3072]
location: [1845, 1230]
mapmarker: city
faction: "[[Harpers]]"
population: 1300000
government: "Open Lord + Masked Lords"
description: "The most famous and influential city on the Sword Coast, a bustling metropolis of trade, intrigue, and adventure."
factions:
  - "[[Harpers]]"
inhabitants:
  - "[[Laeral Silverhand]]"
  - "[[Durnan]]"
connected-places:
  - "[[Undermountain]]"
player-visible: true
status: active
tags:
  - place
  - city
  - map/sword-coast
  - example
---

# Waterdeep

## Description
Waterdeep is the most famous and influential city on the Sword Coast. Known as the City of Splendors, it is a bustling metropolis of over a million souls. The city is ruled by the Open Lord Laeral Silverhand and the mysterious Masked Lords.

## History
Founded over a thousand years ago, Waterdeep has survived invasions, plagues, and magical catastrophes. It sits atop the entrance to Undermountain, the largest dungeon in Faerun.

## Notable Features
- **Castle Waterdeep** — The fortress that guards the city, home to the city guard
- **The Yawning Portal** — Famous tavern built over the entrance to Undermountain
- **The City of the Dead** — A vast, walled cemetery that doubles as a park
- **Blackstaff Tower** — Home of the Archmage of Waterdeep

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

