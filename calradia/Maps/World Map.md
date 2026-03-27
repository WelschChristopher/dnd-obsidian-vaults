---
type: map
name: "World Map"
place: "[[Faerun]]"
cssclasses:
  - dm-map-layout
tags:
  - map
  - example
---

# World Map — Faerun

## Regions

```dataview
TABLE place-type AS "Type", description AS "Description"
FROM "Compendium/Places"
WHERE parent = [[Faerun]]
SORT place-type ASC, name ASC
```

---

```leaflet
id: world-map
image: [[world-map.png]]
bounds: [[0,0], [4096, 4096]]
height: 100%
minZoom: -3
maxZoom: 2
defaultZoom: -1
markerTag: map/faerun
```
