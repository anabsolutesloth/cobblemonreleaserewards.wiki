## List of added Loot Modifiers/Functions

### Level Bonus
- ID "releaserewards:level_bonus"

- Increases the amount of Items given when releasing Pokemon, based on their Level.
  - Ex. Use: improve quantity of rewards when releasing Pokemon of higher level.

- Fields:
  - Required
    - "levels_per", Integer - Applies Y every X levels. Where Y is the value of "count"
  - Optional
    - "starting_at", Integer - Baseline level for calculation. Defaults to 0.
    - "count", Integer - Increases amount by this much when applied. Defaults to 1.

Example Usage: Increases item Amount by 1 every 5 Levels over Level 50.
```json
          "functions": [
            {
              "function": "releaserewards:level_bonus",
              "starting_at": 50,
              "levels_per": 5
            }
          ]
```