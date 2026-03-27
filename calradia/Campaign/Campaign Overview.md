---
type: dashboard
name: "Campaign Overview"
tags:
  - dashboard
  - example
---

# Campaign Overview

## World Map
**[[World Map]]** | [[Sword Coast Map]] | [[Waterdeep Map]]

---

## Active Quests

```dataview
TABLE quest-giver AS "Quest Giver", priority AS "Priority", level-range AS "Level", status AS "Status"
FROM "Compendium/Quests"
WHERE status = "active" OR status = "available"
SORT priority DESC, name ASC
```

## Key NPCs

```dataview
TABLE race AS "Race", class AS "Class", home AS "Location", attitude AS "Attitude"
FROM "Compendium/People"
WHERE status = "alive"
SORT attitude ASC, name ASC
```

## Factions

```dataview
TABLE alignment AS "Alignment", headquarters AS "HQ", status AS "Status"
FROM "Compendium/Factions"
SORT name ASC
```

## Locations

```dataview
TABLE place-type AS "Type", parent AS "Region", population AS "Pop."
FROM "Compendium/Places"
WHERE place-type = "city" OR place-type = "town"
SORT name ASC
```

## Recent Sessions

```dataview
TABLE date AS "Date", in-game-date AS "In-Game", locations-visited AS "Locations"
FROM "Sessions"
SORT session-number DESC
LIMIT 5
```

## Magic Items

```dataview
TABLE rarity AS "Rarity", item-type AS "Type", owner AS "Owner"
FROM "Compendium/Items"
SORT rarity ASC, name ASC
```
