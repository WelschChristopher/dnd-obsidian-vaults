---
type: map
name: "Calradia Map"
place: "[[Calradia]]"
cssclasses:
  - dm-map-layout
tags:
  - map
---

# Calradia

## Factions

```dataview
TABLE color AS "Color", description AS "Description"
FROM "Compendium/Factions"
WHERE contains(tags, "calradia")
SORT name ASC
```

## Cities & Castles

```dataview
TABLE place-type AS "Type", faction AS "Faction", description AS "Description"
FROM "Compendium/Places"
WHERE parent = [[Calradia]] AND (place-type = "city" OR place-type = "castle")
SORT faction ASC, name ASC
```

## Villages

```dataview
TABLE place-type AS "Type", faction AS "Faction", bound AS "Bound to"
FROM "Compendium/Places"
WHERE parent = [[Calradia]] AND place-type = "village"
SORT faction ASC, name ASC
```

---

```leaflet
id: calradia-map
image: [[calradia-map.jpg]]
bounds: [[0,0], [3500, 4300]]
height: 100%
minZoom: -3
maxZoom: 2
defaultZoom: -1
markerTag: map/calradia
geojson:
  - [[faction-aserai.geojson]]
  - [[faction-battania.geojson]]
  - [[faction-empire.geojson]]
  - [[faction-khuzait.geojson]]
  - [[faction-sturgia.geojson]]
  - [[faction-vlandia.geojson]]
```
