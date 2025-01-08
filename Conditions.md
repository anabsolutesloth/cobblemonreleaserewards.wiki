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

### Pokemon Form

- ID "releaserewards:form"

- Checks if the Aspects for Pokemon's Form includes all given Aspects. Uses full aspect IDs, same as Cobblemon's Aspects Advancement condition.

- Ex. Use: differ rewards for Regional or otherwise Cosmetic Forms of a species.

Example Usage: Only gives reward when releasing Hisui-Bias Oshawott.

```json
          "conditions": [
            {
              "condition": "releaserewards:form",
              "aspects": ["region-bias-hisui"]
            }
          ]
```
