---
type: encounter
name: "Ambush at the High Road"
location: "[[Sword Coast]]"
difficulty: medium
environment: "Forest road, scattered boulders, thick underbrush"
description: "A Zhentarim ambush party attacks the party on the High Road between Waterdeep and Daggerford."
tags:
  - encounter
  - example
---

# Ambush at the High Road

## Setup
**Difficulty:** `=this.difficulty`
**Environment:** `=this.environment`
**Location:** `=this.location`

## Description
As the party travels south on the High Road, they notice overturned carts blocking the road ahead. Before they can react, arrows fly from the treeline. A Zhentarim raiding party has set a trap.

## Initiative Tracker

```encounter
name: Ambush at the High Road
creatures:
  - 2: Bandit Captain
  - 4: Bandit
  - 1: Dire Wolf
```

## Tactics
- **Round 1:** Bandits open with ranged attacks from the treeline (half cover, +2 AC). Bandit Captains use Multiattack.
- **Round 2:** Dire Wolf charges the squishiest target. Bandits close to melee.
- **Retreat:** If both captains fall, remaining bandits flee into the forest.

## Terrain & Hazards
- **Overturned carts:** Provide half cover, difficult terrain to climb over
- **Treeline:** 30ft from road, provides half cover for ranged attackers
- **Thick underbrush:** Difficult terrain within the forest

## Treasure
- 45 gp in a lockbox on the cart (DC 12 Thieves' Tools)
- A sealed letter from the Zhentarim (plot hook)
- Bandit Captain carries a silver dagger worth 25 gp

## DM Notes
- If the party captures a bandit alive, DC 15 Intimidation reveals they were hired to intercept a specific shipment
- The letter is addressed to a contact in Baldur's Gate
