### Pokemon Label
- ID "releaserewards:pokemon_label"

- Checks if the species has any of specified labels assigned to it.

- Ex. Use: grant greater or unique rewards for releasing Legendary, Mythical, Ultra Beast, or Paradox Pokemon.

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
