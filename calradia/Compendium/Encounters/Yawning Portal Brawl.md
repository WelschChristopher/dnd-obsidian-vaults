---
type: encounter
name: "Yawning Portal Brawl"
location: "[[The Yawning Portal]]"
difficulty: easy
environment: "Tavern interior, tables, chairs, fireplace, the pit"
description: "A drunken argument in the Yawning Portal escalates into a full tavern brawl."
tags:
  - encounter
  - example
---

# Yawning Portal Brawl

## Setup
**Difficulty:** `=this.difficulty`
**Environment:** `=this.environment`
**Location:** `=this.location`

## Description
A group of thugs picks a fight with a nervous-looking scholar. When the party intervenes (or doesn't), the situation spirals into a full brawl. Durnan watches from behind the bar, ready to step in only if things get truly out of hand.

## Initiative Tracker

```encounter
name: Yawning Portal Brawl
creatures:
  - 3: Thug
  - 1: Spy
  - 2: Commoner
```

## Tactics
- **Thugs:** Focus on whoever hit them last. Use Pack Tactics when adjacent to an ally.
- **Spy:** Hangs back, uses Sneak Attack on distracted targets. Tries to pickpocket during the chaos.
- **Commoners:** Panicked bystanders. Run for the door on their turn (opportunity attack bait).
- **Durnan** steps in if anyone draws a weapon that could kill — "No killing in my tavern!"

## Terrain & Hazards
- **Tables:** Can be flipped for half cover (bonus action, DC 10 Athletics)
- **Chairs:** Improvised weapon (1d4 bludgeoning)
- **The Pit:** The open entrance to Undermountain. Anyone pushed within 5ft must DC 12 DEX save or fall in.
- **Fireplace:** Creatures shoved into it take 1d6 fire damage

## Treasure
- The Spy carries 15 gp and a coded note
- If the party helps the scholar, he rewards them with a Potion of Healing

## DM Notes
- The scholar is actually a Harper agent carrying sensitive documents
- The "thugs" were hired by the Zhentarim to grab those documents
- If the Spy escapes with the documents, it sets up a chase encounter through Waterdeep's streets
