## List of added Loot Conditions

### Pokemon Label
- ID "releaserewards:pokemon_label"

- Checks if the species has any of specified labels assigned to it.
  - Can be Inverted.
  - Ex. Use: grant greater or unique rewards for releasing Legendary, Mythical, Ultra Beast, or Paradox Pokemon.

- Fields:
  - Required
    - "labels", String list - Labels to match against.
  - Optional
    - "invert", boolean - inverts when this condition passes.

Example Usage:
Only gives reward if the released Pokemon is ***not*** labeled as "legendary"
```json
          "conditions": [
            {
              "condition": "releaserewards:pokemon_label",
              "labels": ["legendary"],
              "invert": true
            }
          ]
```
***

### Pokemon Form

- ID "releaserewards:form"

- Checks if the Aspects for Pokemon's Form includes all given Aspects. Uses full aspect IDs, same as Cobblemon's Aspects Advancement condition.
  - Can be Inverted.
  - Ex. Use: differ rewards for Regional or otherwise Cosmetic Forms of a species.

- Fields:
  - Required
    - "aspects", String list - List of aspects to match against.
  - Optional
    - "invert", boolean - inverts when this condition passes.

Example Usage: Only gives reward when releasing Hisui-Bias Pokemon.

```json
          "conditions": [
            {
              "condition": "releaserewards:form",
              "aspects": ["region-bias-hisui"]
            }
          ]
```
***

### Value Range
- ID "releaserewards:value_range"

- Checks if the specified value of the Pokemon is within the specified range, this is inclusive.
  - Ex. Use A: remove lesser rewards and/or add greater rewards when releasing higher level Pokemon.
  - Ex. Use B: grant additional rewards for releasing Pokemon with High, Low, or Perfect IVs or EVs.

- Fields:
  - Required
    - "value_type", String - The name of the value to compare against. Can be "level", "friendship", or a Stat Alias suffixed with "_stat", "_iv", or "_ev".
    - "range"
      - "min", Integer - the Minimum value for this condition to pass.
      - "max", Integer - the Maximum value for this condition to pass.

Example Usage: Only gives reward when Pokemon is atleast level 60.
```json
          "conditions": [
            {
              "condition": "releaserewards:value_range",
              "value_type": "level",
              "range": {
                "min": 60,
                "max": 100
              }
            }
          ]
```
***

### Pokemon Gender
- ID "releaserewards:pokemon_gender"

- Checks if the Pokemon's gender matches the specified gender.
  - Can use Single-character or Full names for Genders. Case-insensitive.
  - Ex. Use: grant additional rewards for releasing Pokemon with the rarer gender of its species.

- Fields:
  - Required
    - "gender", String list - Gender to compare against.

Example Usage: Only gives reward for releasing a Male Pokemon.
```json
          "conditions": [
            {
              "condition": "releaserewards:pokemon_gender",
              "gender": "m"
            }
          ]
```
***

### Hidden Ability
- ID "releaserewards:hidden_ability"

- Checks if the Pokemon's Ability is its Hidden Ability.
  - Ex. Use: grant additional rewards for releasing Pokemon with their Hidden Abilities.

- Fields:
  - Required
    - "has_hidden_ability", boolean - If true, pass if the Pokemon has its Hidden Ability. If false, pass if it doesn't have its Hidden Ability.

Example Usage: Only gives reward when releasing a Pokemon with its Hidden Ability.
```json
          "conditions": [
            {
              "condition": "releaserewards:hidden_ability",
              "has_hidden_ability": true
            }
          ]
```
***

### Nature Influence
- ID "releaserewards:nature_influence

- Checks if the Pokemon's original Nature influences the given stat in the specified way.
  - Ex. Use: grant additional rewards if the Pokemon's Nature increases its Attack, or decreases its Defense.

- Fields:
  - Required
    - "stat", String - defines the stat that is checked for. 'none' will check for a Neutral nature.
  - Optional
    - "positive", boolean - if true, Positive influence matches, if false, Negative influence matches. defaults to true.

Example Usage: Only gives reward when releasing a Pokemon whose Original Nature boosts its Attack stat.
```json
          "conditions": [
            {
              "condition": "releaserewards:nature_influence",
              "stat": "atk",
              "positive": true
            }
          ]
```
***

### Knows Move
- ID "releaserewards:knows_move"

- Checks of the Pokemon's known Moves include any of the specified Moves.
  - Can be Inverted.
  - Ex. Use: grant additional rewards for releasing Pokemon with Explosion moves.

- Fields
  - Required
    - "moves", String list - Move names to match.
  - Optional
    - "invert", boolean - inverts when this condition passes.

Example Usage: Only gives reward when releasing a Pokemon that knows Mach Punch, Drain Punch, or Dynamic Punch.
```json
          "conditions": [
            {
              "condition": "releaserewards:knows_move",
              "moves": ["machpunch", "drainpunch", "dynamicpunch"]
            }
          ]
```
***

### Evolution Stage
- ID "releaserewards:evolution_stage"

- Checks if the Pokemon's Stage in its Evolutionary Tree matches any provided number.
  - Can be Inverted.
  - Ex. Use: grant rewards for releasing Fully Evolved, Partially Evolved, or Unevolving Pokemon.

- Fields:
  - Required:
    - "stages", Integer list - Evolutionary Tree positions to match. 0 is considered Unevolving/Single-stage.
  - Optional
    - "invert", boolean - inverts when this condition passes.

Example Usage: Only gives reward when releasing a Second-Stage Pokemon. (ex: Linoone, Sliggoo, Floragato)
```json
          "conditions": [
            {
              "condition": "releaserewards:evolution_stage",
              "stages": [2]
            }
          ]
```
***

### Move Predicate
- ID "releaserewards:move_predicate"

- Checks if the Pokemon knows a Move that matches the specified properties.
  - Ex. Use: Only add particular rewards if the Pokemon knew a Move of a certain Type, Base Power, and/or Category.

- Fields (All Optional):
  - "move_predicate", a Move Predicate object:
      - "power", Integer - Base Power of the Move.
      - "accuracy", Integer - Base Accuracy of the Move
      - "type", String - Type of the Move.
      - "category", String - Category of the Move. Accepted: physical/phys, special/spec, status/stat
      - "priority", Integer - Priority Level of the move.
      - "target", String, Target Alias - Target type of the Move.
      - "max_pp", String - Base PP of the Move.
  - "power_calc", String, Calculation Alias - Mathematical calculation used to compare Move Power. Default: =
  - "accuracy_calc", String, Calculation Alias - Mathematical calculation used to compare Move Accuracy. Default: =

Example Usage: Only gives reward when releasing a Pokemon that knows a move with 80 Base Power, 100% Accuracy, and 10 Base PP
```json
          "conditions": [
            {
              "condition": "releaserewards:move_predicate",
              "move_predicate": {
                "power": 80,
                "accuracy": 100,
                "maxpp": 10
              },
              "power_calc": "equal"
            }
          ]
```
***

### Shiny
- ID "releaserewards:shiny"

- Checks if the Pokemon is Shiny.
  - Can be Inverted.
  - Ex. Use: Grant unique rewards for releasing Shiny Pokemon.

- Fields:
  - Optional
    - "invert", boolean - inverts when this condition passes.

Example Usage: Only grant reward when releasing a Shiny Pokemon.
```json
          "conditions": [
            {
              "condition": "releaserewards:shiny"
            }
          ]
```
***

### Pokemon Properties
- ID "releaserewards:pokemon_properties"

- Compares the provided Pokemon Properties against those of the Release Pokemon. Matches if all specified properties are equal to the Pokemon's
  - Can be inverted.
  - Ex. Use: Grant rewards if the Pokemon has a specific Ability, Nature, and/or Pokeball.
  - Not recommended for use if a dedicated condition already exists.

- Fields:
  - Required
    - "properties", String - a String of Pokemon Properties to compare against.
  - Optional
    - "invert", boolean - inverts when this condition passes.

Example Usage: Only grant reward for releasing a Pokemon with the Snow Warning ability, and a Hardy nature.
```json
          "conditions": [
            {
              "condition": "releaserewards:pokemon_properties",
              "properties": "ability=snowwarning nature=hardy"
            }
          ]
```
***
### Pokemon Type
- ID "releaserewards:type"

- Checks if the Pokemon's Type includes one of the specified Types.
  - Ex. Use: Roll only the the Dark Type reward table, when the Pokemon is Dark-type.

- Fields
  - Required:
    - "type", String - Type to compare against.

Example Usage: only grant rewards when releasing Dark-type Pokemon.
```json
          "conditions": [
            {
              "condition": "releaserewards:type",
              "type": "dark"
            }
          ]
```

# Unused in base Cobblemon
The following features are currently unused in base Cobblemon, conditions are present for modpacks where they exist, aswell as for future versions.
***

### Tera Type
- ID "releaserewards:tera_type"

- Checks if the Pokemon's Tera Type is included in the list of specified types.
  - Can be Inverted.
  - Ex. Use: grant Tera Shards of the Pokemon's Tera Type.

- Fields:
  - Required
    - "types", String list - List of Types that match.
  - Optional
    - "invert, boolean - inverts when this condition passes.

Example Usage: Only give reward when the Pokemon has Normal as its Tera Type.
```json
          "conditions": [
            {
              "condition": "releaserewards:tera_type",
              "types": ["cobblemon:normal"]
            }
          ]
```
***

### G-Max Factor
- ID "releaserewards:gmax_factor

- Checks if the Pokemon has the specified state of Gigantamax Factor.
  - Ex. Use: grant Dynamax-related items for releasing Pokemon with the GMax factor.

- Fields:
  - Required
    - "gmax", boolean - true matches if the Pokemon has the GMax factor, false matches if it does not have the GMax factor.

Example Usage: Only grant reward when releasing Pokemon with the Gigantamax Factor.
```json
          "condition": [
            {
              "condition": "releaserewards:gmax_factor",
              "gmax": true
            }
          ]
```