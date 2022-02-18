All loot tables and upgrade recipes are compatible with datapacks. So if you don't like the droprate, or the ingredient used for a specific upgrade recipe, you can change it. Just make sure that the names of the files match.
For making new loot tabels it is very important that you use one of the two functions below, as they are used to give the jewels it's rarity, effects and attributes.

`"functions": [
        {
          "function": "magicaljewelry:set_jewel_nbt_boss"
        }
      ]`

or

`"functions": [
        {
          "function": "magicaljewelry:set_jewel_nbt"
        }
      ]`

Which one you use depends on what you want to do. `magicaljewelry:set_jewel_nbt_boss` do only generate Epic and Legendary rarity, and are used for boss mobs, where as `magicaljewelry:set_jewel_nbt` generate all rarities, unless configs have been changed, and are the commonly used function of the two.

For examples, check the generated/resources/data/magicaljewelry 