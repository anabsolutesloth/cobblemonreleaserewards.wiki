A Loot Table from each of the following categories is rolled whenever a Pokemon is released, if it exists.
***
## Global
- Defined at "[`releaserewards/loot_table/rewards/global.json`](<https://github.com/anabsolutesloth/cobblemonreleaserewards/blob/main/common/src/main/resources/data/releaserewards/loot_table/rewards/global.json>)"
- Applies to every Pokemon that is released.
***
## Types
- Defined at "[`releaserewards/loot_table/rewards/type/TYPE_NAME.json`](<https://github.com/anabsolutesloth/cobblemonreleaserewards/tree/main/common/src/main/resources/data/releaserewards/loot_table/rewards/types>)", where `TYPE_NAME` is the name of the type in lowercase.
- Applies to any Pokemon of the given type.
- Pokemon with multiple types pick the table for one of their types at random.
***
## Species
- Defined at "[`releaserewards/loot_table/rewards/species/NAMESPACE/SPECIES_NAME.json`](<https://github.com/anabsolutesloth/cobblemonreleaserewards/tree/main/common/src/main/resources/data/releaserewards/loot_table/rewards/species>)", where `NAMESPACE` is the namespace the species is registed under, and `SPECIES_NAME` is the part after that.
- Example: Species table for `cobblemon:gimmighoul` is at "[`releaserewards/loot_table/rewards/species/cobblemon/gimmighoul.json`](<https://github.com/anabsolutesloth/cobblemonreleaserewards/blob/main/common/src/main/resources/data/releaserewards/loot_table/rewards/species/cobblemon/gimmighoul.json>)"
- Applies only to this Species. 
- Note that this includes all alternate Forms, such as Regional Variants. Use conditions such as "`releaserewards:pokemon_form`" on a Pool to filter it out for alternate forms.
- Compatible with Custom Species/Fakemon, as long as you use the correct namespace.