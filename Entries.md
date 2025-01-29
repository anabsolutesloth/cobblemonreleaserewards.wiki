## List of added Loot Entries

### Stats Weighted
- ID "releaserewards:stats_weighted"

- Rolls a table where Items are associated to Stats, using the specified Stat Subset from the Pokemon as the Weights.
  - Uses Stat Subsets
  - Ex. Use: grant more of EV-affecting items for the higher stats of a Pokemon's species.

- Fields:
  - Required
    - "subset", String - Stat Subset to use as Weights for items.
    - "items", String-Itemstack map - Short name of Stat, associated with a result Itemstack.
  - Optional
    - "added_weight", Integer - extra Weight to add to all entries. Useful for equalizing "ev_yield" or "iv" Subsets, as they can contain 0.

Example Usage: Grant EV-Reducing Berries, weighted to the Pokemon's Base Stats.
```json
      "entries": [
        {
          "type": "releaserewards:stats_weighted",
          "subset": "base",
          "items": {
            "hp": {"id": "cobblemon:pomeg_berry"},
            "atk": {"id": "cobblemon:kelpsy_berry"},
            "def": {"id": "cobblemon:qualot_berry"},
            "spa": {"id": "cobblemon:hondew_berry"},
            "spd": {"id": "cobblemon:grepa_berry"},
            "spe": {"id": "cobblemon:tamato_berry"}
          }
        }
      ]
```
***

### Pokemon Drops
- ID "releaserewards:pokemon_drops"

- Grants Items the Pokemon would drop when Defeated.
  - Ex. Use: See above.

- Fields: 
  - Optional
    - "min_amount", Integer - Minimum amount of items that can be dropped. Defaults to 1.
    - "max_amount", Integer - Maximum amount of items that can be dropped. Defaults to 1.

Example Usage: Grants between 1 and 3 Items the Pokemon would drop when defeated.
```json
      "entries": [
        {
          "type": "releaserewards:pokemon_drops",
          "weight": 1,
          "min_amount": 1,
          "max_amount": 3
        }
      ]
```