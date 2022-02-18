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

Which one you use depends on what you want to do. Unless configs have been changed, `magicaljewelry:set_jewel_nbt_boss` will only generate Epic and Legendary rarity, where as `magicaljewelry:set_jewel_nbt` will generate all rarities.

For examples, check the generated/resources/data/magicaljewelry