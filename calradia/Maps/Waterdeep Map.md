---
type: map
name: Waterdeep Map
place: "[[Waterdeep]]"
cssclasses:
  - dm-map-layout
tags:
  - map
  - example
---

# Waterdeep — City of Splendors

## Locations

```dataview
TABLE place-type AS "Type", description AS "Description"
FROM "Compendium/Places"
WHERE parent = [[Waterdeep]]
SORT place-type ASC, name ASC
```

## Notable Inhabitants

```dataview
TABLE race AS "Race", class AS "Class", home AS "Location"
FROM "Compendium/People"
WHERE home = [[Waterdeep]] OR contains(string(home), "Waterdeep")
SORT name ASC
```

---

```leaflet
id: waterdeep-city-map
image: [[waterdeep.png]]
bounds: [[0,0], [4096, 3072]]
height: 100%
minZoom: -3
maxZoom: 2
defaultZoom: -1
markerTag: map/waterdeep
```
