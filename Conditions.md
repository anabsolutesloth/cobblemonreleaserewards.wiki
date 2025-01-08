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
    - "value_type", String - The name of the value to compare against.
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