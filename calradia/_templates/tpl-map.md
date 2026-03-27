---
type: map
name: "{{title}}"
place:
cssclasses:
  - dm-map-layout
tags:
  - map
---

# {{title}}

## Locations

```dataview
TABLE place-type AS "Type", description AS "Description"
FROM "Compendium/Places"
WHERE parent = this.place
SORT place-type ASC
```

---

```leaflet
id: {{title}}
image: [[REPLACE_WITH_IMAGE]]
bounds: [[0,0], [1000, 1000]]
height: 100%
minZoom: -3
maxZoom: 2
defaultZoom: -1
markerTag: map/REPLACE_WITH_TAG
```
