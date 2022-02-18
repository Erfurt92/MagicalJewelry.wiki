All loot tables and upgrade recipes are compatible with datapacks. So if you don't like the droprate, or the ingredient used for a specific upgrade recipe, you can change it. Just make sure that the names of the files match.
For making new loot tabels it is very important that you use 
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
      ]` depending what you want to do. `magicaljewelry:set_jewel_nbt_boss` do only generate Epic and Legendary rarity, where as `magicaljewelry:set_jewel_nbt` generate all rarities, unless configs have been changed.