---
type: faction
name: "Harpers"
color: "#4169E1"
aliases:
  - "Those Who Harp"
leader: "[[Laeral Silverhand]]"
headquarters: "[[Waterdeep]]"
alignment: Chaotic Good
goals:
  - "Preserve the balance of power across Faerun"
  - "Prevent the rise of tyranny"
  - "Gather information on threats to the common folk"
allies: []
enemies: []
description: "A scattered network of spellcasters and spies who work behind the scenes to keep the balance of power."
status: active
tags:
  - faction
  - example
---

# Harpers

## Description
The Harpers are a semi-secret organization dedicated to promoting good, preserving history, and maintaining the balance of power across Faerun. They work through infiltration, persuasion, and when necessary, direct action. Their agents are found in every major city, often operating under deep cover.

## Goals
- Preserve the balance of power — no single kingdom or faction should dominate
- Prevent tyranny in all its forms
- Protect the common folk from threats they cannot face alone
- Preserve knowledge and history

## Members

```dataview
TABLE race AS "Race", home AS "Location", attitude AS "Attitude"
FROM "Compendium/People"
WHERE faction = this.file.link
SORT name ASC
```

## Influence

```dataview
TABLE place-type AS "Type"
FROM "Compendium/Places"
WHERE contains(factions, this.file.link)
SORT name ASC
```

## DM Notes
- Harper agents identify each other through a secret sign — a harp pin worn discreetly.
- The organization operates through cells, so the capture of one agent rarely compromises others.
