---
type: map
name: Sword Coast Map
place: "[[Sword Coast]]"
cssclasses:
  - dm-map-layout
tags:
  - map
  - example
---

# Sword Coast

## Cities & Settlements

```dataview
TABLE place-type AS "Type", population AS "Pop.", description AS "Description"
FROM "Compendium/Places"
WHERE parent = [[Sword Coast]]
SORT place-type ASC, name ASC
```

## Notable NPCs

```dataview
TABLE race AS "Race", class AS "Class", home AS "Location"
FROM "Compendium/People"
WHERE contains(string(home), "Sword Coast") OR contains(string(home), "Waterdeep")
SORT name ASC
```

---

```leaflet
id: sword-coast-map
image: [[sword-coast.jpg]]
bounds: [[0,0], [6600, 10200]]
height: 100%
minZoom: -3
maxZoom: 2
defaultZoom: -1
markerTag: map/sword-coast
```
