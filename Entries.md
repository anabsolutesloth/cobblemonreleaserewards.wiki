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
  - **NOTE**: Due to apparent weirdness between Java and Kotlin, providing a low range to this Entry may prevent drops specified later in a species' drop list from showing up. Not providing a range should mimic behavior from defeating Pokemon.

- Fields: 
  - Optional
    - "min_amount", Integer - Minimum amount of items that can be dropped. Defaults to 1.
    - "max_amount", Integer - Maximum amount of items that can be dropped. Defaults to 1.

Example Usage: Grants Items the Pokemon would drop when defeated.
```json
      "entries": [
        {
          "type": "releaserewards:pokemon_drops",
          "weight": 1
        }
      ]
```
***

### Type Rewards
- ID "releaserewards:type_rewards"

- Rolls the Type Reward table for a Type, either specified, or one of the released Pokemon's Types (chosen at random)
  - Ex. Use: Always Roll the Fire Type Rewards when releasing a specific species of Pokemon who is not a Fire-type.

- Fields
  - Optional:
    - "pokemon_type", String - The Type to roll the Reward Table for. If unspecified, chooses one of the Types of the released Pokemon, at random.

Example Usage: Rolls the Reward Table for one of the released Pokemon's Types.
```json
      "entries": [
        {
          "type": "releaserewards:type_rewards"
        }
      ]
```
***

### Species Rewards
- ID "releaserewards:species_rewards"

- Rolls the Species Reward Table for a Pokemon Species, either specified, or for the Species of the released Pokemon.
  - Assumes the species is under the `cobblemon` namespace if unspecified. Species under custom namespaces must have it specified.
  - Ex. Use: Roll Species Rewards for a Not Fully Evolved Species when releasing its Fully Evolved form.

- Fields
  - Optional:
    - "species", String - The ID of the Species to roll the Reward Table of. If unspecified, rolls the Reward Table for the released Pokemon's Species.

Example Usage: Rolls the Gimmighoul species table.
```json
      "entries": [
        {
          "type": "releaserewards:species_rewards",
          "species": "gimmighoul"
        }
      ]
```