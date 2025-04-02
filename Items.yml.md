[**HOME**](https://github.com/ShaneBeeStudios/hungergames/wiki/Home)
# __ITEMS.YML__
You can create a list of items that randomly generate in chests that you have placed in your arena.

### Ex: (Default)
<details>
  <summary>Default Items.yml Config</summary>
  
  ```yaml
# This file stores items which will appear in chests/bonus chests in your arenas
# For info on setup, check the wiki https://github.com/ShaneBeeStudios/HungerGames/wiki/Items.yml
items:
  regular:
    - id: minecraft:stone_sword
      count: 1
      weight: 5
    - id: minecraft:golden_sword
      count: 1
    - id: minecraft:mushroom_stew
      count: 1
      weight: 2
    - id: minecraft:stone_hoe
      count: 1
    - id: minecraft:leather_helmet
      count: 1
      weight: 2
    - id: minecraft:leather_chestplate
      count: 1
      weight: 2
    - id: minecraft:leather_leggings
      count: 1
      weight: 2
    - id: minecraft:iron_helmet
      count: 1
      weight: 2
    - id: minecraft:iron_chestplate
      count: 1
      weight: 2
    - id: minecraft:iron_leggings
      count: 1
      weight: 2
    - id: minecraft:iron_boots
      count: 1
      weight: 2
    - id: minecraft:bow
      count: 1
      weight: 3
    - id: minecraft:arrow
      count: 20
      weight: 2
    - id: minecraft:milk_bucket
      count: 1
      weight: 2
    - id: minecraft:fishing_rod
      count: 1
    - id: minecraft:compass
      count: 1
    - id: minecraft:stick
      count: 1
      custom_name: '<gold>TrackingStick'
      lore:
        - '<green>Uses: 5'
        - '<gray>Left click in the air'
        - '<gray>To find nearby players'
    - id: minecraft:golden_helmet
      count: 1
    - id: minecraft:golden_chestplate
      count: 1
    - id: minecraft:bone
      count: 1
      weight: 2
    - id: minecraft:golden_leggings
      count: 1
    - id: minecraft:golden_boots
      count: 1
    - id: minecraft:diamond_sword
      count: 1
      custom_name: <gold>Death Dealer
      enchantments:
        - sharpness=1
    - id: minecraft:golden_apple
      count: 1
    - id: minecraft:chainmail_chestplate
      count: 1
      weight: 1
    - id: minecraft:chainmail_leggings
      count: 1
      weight: 1
    - id: minecraft:cookie
      count: 2
      weight: 3
    - id: minecraft:melon_slice
      count: 1
      weight: 4
    - id: minecraft:cooked_beef
      count: 1
      weight: 2
    - id: minecraft:ender_pearl
      count: 1
      weight: 2
    - id: minecraft:potion
      count: 1
      custom_name: Potion of Swiftness
      potion_effects:
        - type: minecraft:speed
          duration: 3600
          amplifier: 1
      weight: 2
    - id: minecraft:potion
      count: 1
      custom_name: Potion of Healing
      potion_effects:
        - type: minecraft:instant_health
          duration: 1
          amplifier: 1
      weight: 2
    - id: minecraft:splash_potion
      count: 1
      custom_name: Splash Potion of Poison
      potion_effects:
        - type: minecraft:poison
          duration: 320
          amplifier: 2
    - id: minecraft:splash_potion
      count: 1
      custom_name: Splash Potion of Regeneration
      potion_effects:
        - type: minecraft:regeneration
          duration: 660
          amplifier: 1
      weight: 2
    - id: minecraft:tipped_arrow
      count: 1
      potion: minecraft:long_poison
    - id: minecraft:tipped_arrow
      count: 1
      potion: minecraft:strong_slowness
    - id: minecraft:lingering_potion
      count: 1
      potion: minecraft:harming
    - id: minecraft:apple
      count: 2
      weight: 5
  bonus:
    - id: minecraft:diamond_sword
      count: 1
      custom_name: <dark_aqua>Power Sword
      enchantments:
        - sharpness=5
    - id: minecraft:diamond_chestplate
      count: 1
      custom_name: <green>Life Saver
      enchantments:
        - protection=3

```

</details>

## **SETUP**:
### **ITEMS**:
- You can add items to this list, which will generate randomly in the chests within your arena.
- There are 3 sections:
  - Regular = These items will spawn in regular chests at the start of the game
  - Bonus = These items will spawn in bonus chests in the game
  - Chest Drops = These items will spawn in chests that drop
- Supported options for items:
  - `id` = The ID of the item, supports a Minecraft namespace (ex: `minecraft:diamond_sword`) or without the namespace (ex: `diamond_sword`).
  - `count` = The amount of items in one stack
  - `max_stack_size` = The max amount of items in one stack
  - `weight` = How many times this item is added to the list
  - `item_name` = The base name of an item (think vanilla name, this cannot be changed in an anvil)
  - `custom_name` = A custom name applied on top of an item name (this can be changed in an anvil)
  - `lore` = A list of lore applied to the item
  - `enchantments` = A list of enchantments applied, in the format `id=level`, ex: `minecraft:sharpness=3`
  - `max_damage` = The durability of this item
  - `damage` = The starting damage of this item
  - `potion` = The base potion of an item (think vanilla creative mode potions). You can find the IDs on [McWiki](https://minecraft.wiki/w/Potion#Item_data)
  - `potion_effects` = A list of custom potion effects, see below for more info.
  - `dyed_color` = An int color used to dye items such as leather armor

--**DATA** - You can add any NBT string, the same as you would with the Minecraft `/give` command. (spaces must be replaced with `~`) ex: `data:{Unbreakable:1b,display:{Name:'{"text":"Bob\'s~Sword"}'}}`   
  - You can also run a handy little command to get the NBT of an item. Simply hold the item you want to retrieve data for in your hand, and run `/hg nbt` ... HungerGames will print a line in console exactly how it should be used in the configs, here are a couple of examples:
```
# Here are some simple examples
[05:12:38 INFO]: NBT string from ShaneBee:
[05:12:38 INFO]: ENCHANTED_BOOK 1 data:{StoredEnchantments:[{id:"minecraft:loyalty",lvl:1s}]}
[05:18:00 INFO]: NBT string from ShaneBee:
[05:18:00 INFO]: POTION 1 data:{Potion:"minecraft:long_swiftness"}
[05:18:32 INFO]: NBT string from ShaneBee:
[05:18:32 INFO]: TIPPED_ARROW 1 data:{Potion:"minecraft:healing"}
[05:19:10 INFO]: NBT string from ShaneBee:
[05:19:10 INFO]: SUSPICIOUS_STEW 1 data:{Effects:[{EffectId:8b,EffectDuration:120}]}
# Here is a crazy one using a shulker box
[05:19:58 INFO]: NBT string from ShaneBee:
[05:19:58 INFO]: ORANGE_SHULKER_BOX 1 data:{BlockEntityTag:{Items:[{Slot:0b,id:"minecraft:potion",tag:{Potion:"minecraft:long_night_vision"},Count:1b},{Slot:1b,id:"minecraft:iron_boots",tag:{Damage:0},Count:1b},{Slot:2b,id:"minecraft:diamond_chestplate",tag:{Damage:0},Count:1b},{Slot:3b,id:"minecraft:diamond_sword",tag:{Damage:0},Count:1b}]}}
```

**EX**:
```yaml
- DIAMOND_SWORD 1 name:&3Mr_Sharpy lore:&7Super_sharp_sword:&7Be_very_careful enchant:sharpness:2 x:2
- DIAMOND_SWORD 1 data:{Unbreakable:1b,display:{Name:'{"text":"Bob\'s_Sword"}'},Damage:500}
- DIAMOND_PICKAXE 1 data:{CustomModelData:575757}
```

### **BONUS**:
- Same as the items section, except will generate randomly in trapped chests, shulker boxes and barrels.  
- Introduced in version **4.7.0**
