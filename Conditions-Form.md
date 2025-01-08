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