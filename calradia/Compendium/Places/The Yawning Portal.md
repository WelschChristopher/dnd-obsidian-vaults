---
type: place
name: "The Yawning Portal"
aliases:
  - "Yawning Portal Inn"
place-type: building
parent: "[[Waterdeep]]"
map-image:
map-note:
map-bounds:
location: [2010, 1445]
mapmarker: building
population:
government:
description: "A famous tavern built over the entrance to Undermountain. Adventurers pay to be lowered into the dungeon."
factions: []
inhabitants:
  - "[[Durnan]]"
connected-places:
  - "[[Undermountain]]"
player-visible: true
status: active
tags:
  - place
  - building
  - map/waterdeep
  - example
---

# The Yawning Portal

## Description
The Yawning Portal is the most famous tavern in all of Waterdeep, and perhaps all of Faerun. Its namesake feature is the great well in the center of the taproom — a 40-foot-diameter shaft that descends into the first level of Undermountain. Adventurers pay Durnan one gold piece to be lowered down on a rope, and the same to be hauled back up.

## History
The tavern was built by Durnan the Wanderer after he emerged from Undermountain with fabulous wealth. He constructed the inn directly over the main entrance to keep watch over what comes up — and who goes down.

## Notable Features
- **The Well** — 40ft diameter, 140ft deep, leads to Undermountain Level 1
- **The Taproom** — Large common room, always busy with adventurers and locals
- **Private Rooms** — Available for rent upstairs

## Inhabitants

```dataview
TABLE race AS "Race", class AS "Class", attitude AS "Attitude"
FROM "Compendium/People"
WHERE home = this.file.link
SORT attitude ASC, name ASC
```

## DM Notes
- Durnan keeps a close eye on the well. He'll haul up anyone in trouble — for a fee.
- The tavern is a natural meeting place for quest hooks.
