| Command   | Arguments  | Descrption          | Player  | Operator |
|-----------|------------|---------------------|---------|----------|
|  /kit     | `<kitName>`  |  Give kit to player |   x     |  x       |
| /kits     | `-`          | List of available kits                                     |  x      |  x       |

You can now setup kits in **kits.json** by default there is 2 kits tools and enderchest.

You can setup default kits for all single players worlds in **default_kits.json** so every new world will use it.

You can give player kit on first join by default player receive kit tools.

You can set delay on each kit and items with nbt tags.


Single player file locations
> `.minecraft/saves/<world name>/ma-essentials/kits.json`

> `.minecraft/ma-essentials/default_kits.json`

Multiplayer file locations
> `main_catalog/ma-essentials/kits.json`

> `main_catalog/ma-essentials/default_kits.json`

Default: default_kits.json
```
{
  "kits": {
    "tools": {
      "duration": 3600,
      "items": [
        {
          "name": "minecraft:stone_sword",
          "quantity": 1,
          "nbt": "{Enchantments:[{id:\"minecraft:sharpness\",lvl:3},{id:\"minecraft:unbreaking\",lvl:2}],Tags:[\"/kit tools\"],display:{Name:\"{\\\"text\\\":\\\"/kit tools\\\"}\"}}"
        },
        {
          "name": "minecraft:stone_pickaxe",
          "quantity": 1,
          "nbt": "{Enchantments:[{id:\"minecraft:efficiency\",lvl:3},{id:\"minecraft:unbreaking\",lvl:2}],Tags:[\"/kit tools\"],display:{Name:\"{\\\"text\\\":\\\"/kit tools\\\"}\"}}"
        },
        {
          "name": "minecraft:stone_axe",
          "quantity": 1,
          "nbt": "{Enchantments:[{id:\"minecraft:efficiency\",lvl:3},{id:\"minecraft:unbreaking\",lvl:2}],Tags:[\"/kit tools\"],display:{Name:\"{\\\"text\\\":\\\"/kit tools\\\"}\"}}"
        },
        {
          "name": "minecraft:stone_shovel",
          "quantity": 1,
          "nbt": "{Enchantments:[{id:\"minecraft:efficiency\",lvl:3},{id:\"minecraft:unbreaking\",lvl:2}],Tags:[\"/kit tools\"],display:{Name:\"{\\\"text\\\":\\\"/kit tools\\\"}\"}}"
        },
        {
          "name": "minecraft:cooked_porkchop",
          "quantity": 32,
          "nbt": ""
        },
        {
          "name": "minecraft:torch",
          "quantity": 16,
          "nbt": ""
        }
      ]
    },
    "enderchest": {
      "duration": 86400,
      "items": [
        {
          "name": "minecraft:ender_chest",
          "quantity": 1,
          "nbt": ""
        }
      ]
    }
  }
}
```
