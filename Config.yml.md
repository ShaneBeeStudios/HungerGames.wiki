[**HOME**](https://github.com/ShaneBeeStudios/hungergames/wiki/Home)
# Config
Default config with notes 
```yaml
# Helpful Links:
# Bukkit Material Enums: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
# Bukkit Tags: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Tag.html

settings:
    # When enabled, more informative debug messages will be sent when errors occur
    debug: false
    # If mobs will spawn in the arena, and their interval
    spawn-mobs: true
    spawn-mobs-interval: 35
    # The time once the game starts, how long they are safe from PvP (In seconds)
    free-roam: 25
    # Whether or not to show a countdown bossbar in game
    bossbar-countdown: true
    # The amount of uses a tracking stick will have
    trackingstick-uses: 8
    # Minimum amount of players required in a game for a tracking stick to work
    players-for-trackingstick: 5
    # Maximum/Minimum amount of items that will spawn in chests
    max-chestcontent: 5
    min-chestcontent: 1
    # Maximum/Minimum amount of items that will spawn in bonus chests
    max-bonus-chestcontent: 5
    min-bonus-chestcontent: 1
    # When the game has x seconds left, teleport the players back to their starting point
    teleport-at-end: false
    # The time in seconds to teleport players back to their starting point
    # (note: increments of 30, ex: 30, 60, 90, 120, etc)
    teleport-at-end-time: 30
    # When enabled, if a player joins a game via command, when they leave they will
    # be teleported back to their previous location (ie: where they ran the command)
    # This value will be ignored when clicking lobby signs
    save-previous-location: true
    # Blocks that will be represented as bonus chests
    # Supports Bukkit material enums and block tags
    # `tag:shulker_boxes` was added in 1.15, for versions below this use `SHULKER_BOX` instead (which will cover all shulker boxes)
    bonus-block-types:
        - TRAPPED_CHEST
        - BARREL
        - tag:shulker_boxes
    # When enabled, name tags will be hidden from all players in the game
    hide-nametags: true
team:
    # When enabled, players will see nametags of other players on their team
    # if 'hide-nametags' is disabled, this option is ignored and names will show regardless
    show-team-nametags: true
    # Maximum amount of players allowed on a team
    max-team-size: 3
    # When enabled, teammates can hurt each other
    allow-friendly-fire: false
    # When enabled, teammates can see each other if using invisibility potion
    can-see-friendly-invisibles: true
reward:
    # Whether players get a reward when the game is done!
    enabled: true
    # The cash prize the winner receives. (Set to 0 if you would prefer to use commands instead of money)
    cash: 500
    # You can have the game run commands when a player wins
    # Can be used for things like vote crate keys, GriefPrevention claim blocks, etc.
    # Examples:     <player> will be replaced by winner
    #commands:
    #  - 'say Hi <player>'
    #  - 'crates key give <player> vote 1'
    commands:
        - none
    # You can send messages to the winner when they win
    #Examples:     <player> will be replaced by winner, supports color codes
    #messages:
    #  - '&7Congrats &b<player> &7you won a vote key for winning &3Hunger&bGames'
    messages:
        - none
random-chest:
    enabled: false
    interval: 30
    max-chestcontent: 9
rollback:
    # Let players break blocks in the arena, and restore when the game is done
    allow-block-break: false
    # Allow players to take items out of item frames (will be rolled back)
    allow-itemframe-take: false
    # The amount of blocks that will be restored during rollback per second (this number is actually divided by 10 and restored in 2 tick intervals)
    blocks-per-second: 500
    # When enabled, will not allow players to break blocks during the free-roam time
    protect-during-cooldown: true
    # If allow-block-break is true, this will fix leaves that decay if a tree is broken
    fix-leaves: true
    # Prevent players from trampling crops in your arenas
    prevent-trampling: true
    # List of blocks players can break (use ALL for all blocks)
    editable-blocks:
        - GRASS
        - TALL_GRASS
        - GRASS_BLOCK
        - DIRT
        - COBBLESTONE
        - OAK_PLANKS
        - SANDSTONE
        - WHITE_WOOL
        - STONE_BRICKS
        - GLASS_PANE

## WORLD BORDER
# (Note) ONLY use this if you have a world dedicated to 1 arena.
# - Will not work if more than 1 arena is in a world, will screw up other arenas
# - Will not work if the world is used for other purposes - Will kill players outside of the arena
world-border:
    # Enable the world borders for arenas
    enabled: false
    # If true, when the game starts a world border will start just outside of the arena
    # It will count down based on the time of the arena
    initiate-on-start: true
    # When the countdown for the arena will start
    # If `initiate-on-start` is true, the border will just countdown quicker at this time
    # (ex: 60 = 60 seconds left in the game)(needs to be in increments of 30)
    countdown-start: 60
    # The time left for the border to stop (any amount, must be less than countdown-start)
    # (ex: if countdown-start = 60 and countdown-end = 30, once the border starts, the border will shrink to the centre in 30 seconds)
    # (ex: if countdown-start = 60 and countdown-end = 55, once the border starts, the border will shrink to the centre in 5 seconds)
    countdown-end: 30
    # Final border size from the centre outward
    final-border-size: 30
    # If true, the centre of the arena will be based on the first spawn location you set
    # If false, the centre will be calculated by the centre of the arena
    center-on-first-spawn: true
## SPECTATE
# When enabled players can spectate games without interfering with players in the game
spectate:
    # Disabled by default
    enabled: false
    # When a player dies, they will automatically be put into spectator
    death-to-spectate: true
    # Hide spectating players from other players
    hide-spectators: true
    # Allow spectators to fly in the arena
    fly: true
    # Allow spectators to chat
    chat: false

mcmmo:
    # If players in game can use mcMMO skills in game
    use-skills: false
    # If players can gain mcMMO experience ing ame
    gain-experience: false

## KITS
# Create new ones, rename the current ones, delete them, go nuts
# See KITS section in wiki for more info (https://github.com/ShaneBeeStudios/HungerGames/wiki/Config.yml#kits)
kits:
    # the name of the kit, change to whatever you would like
    bowman:
        # whether or not this kit requires a permission
        permission: none
        # armor, support color (leather only), name, lore and enchantments
        helmet: LEATHER_HELMET color:red
        chestplate: LEATHER_CHESTPLATE color:red
        leggings: LEATHER_LEGGINGS color:red
        boots: LEATHER_BOOTS color:red
        # Items player's will receive in the kit, supports amount, name, lore and enchantments
        # In MC 1.16+ HEX color codes are supported in names/lore, ex: <#08BA6C>
        items:
            - BOW name:&2Lucky_Bow
            - ARROW 64 name:&aLucky_Arrow
            - POTION potion-type:HEAL:60:0 2 name:&bHealing
            - POTION potion-type:HEAL:80:1;LUCK:100:1 name:&3Lucky_Healing
            - POTION potion-base:LONG_STRENGTH
            - TIPPED_ARROW potion-base:HARMING:true:false
        # Potion effects to be applied to the player, supports timed and "forever"
        potion-effects:
            - FIRE_RESISTANCE:2:forever
    survivor:
        permission: none
        helmet: LEATHER_HELMET
        chestplate: LEATHER_CHESTPLATE color:green
        leggings: LEATHER_LEGGINGS color:green
        boots: LEATHER_BOOTS
        items:
            - STONE_SWORD 1 name:&7Survival_Sword
            - BREAD 4 name:&6Peasant's_Bread
            - POTION potion-type:HEAL:60:0 2 name:&bHealing
        potion-effects:
    pro:
        permission: none
        helmet: TURTLE_HELMET name:&2Turtle_Shell
        chestplate:
        leggings:
        boots:
        items:
            - IRON_SWORD 1
            - BREAD 4 name:&8Pro_Bread
            - POTION potion-type:HEAL:60:1 2 name:&bSuper_Healing
        potion-effects:
    ninja:
        permission: none
        helmet: LEATHER_HELMET color:black
        chestplate: LEATHER_CHESTPLATE color:black name:&7Ninja-Jacket lore:&6Ninja-Stealth-Suit:&4------------- enchant:fire_protection
        leggings: LEATHER_LEGGINGS color:black
        boots: LEATHER_BOOTS color:black enchant:feather_falling
        items:
            - POTION potion-type:HEAL:60:1 2 name:&bSuper_Healing
        potion-effects:
            - SPEED:1:forever
    stupidclass:
        permission: hg.vip
        helmet:
        chestplate:
        leggings:
        boots:
        items:
            - IRON_SWORD 1 enchant:sharpness:2 enchant:smite:2 name:&bOP_&6Sword?
            - BREAD 4
            - POTION potion-type:HEAL:60:2 2 name:&bSuper_Duper_Healing
            - POTION potion-base:STRONG_TURTLE_MASTER
        potion-effects:
            - FIRE_RESISTANCE:2:forever

```

## **KITS**:
- When a player starts the game, they have a choice of a kit they can choose to receive, they only get one.  
They receive this by using the command `/hg kit <name of kit>`
### PERMISSION:
- If this kit requires a permission

### ITEMS:
- For items, you can include an item, color (leather only), a custom name, lore and enchantments:level
(Names and lore can not have spaces in them, to use spaces, use an underscore) as well as player heads with an owner.   
--**ITEM** - Items must be SpigotAPI enum names found [**HERE**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) these are also the same names that show up when you are holding the item, in the items lore     
--**STACK SIZE** - This will be the amount in each stack (This is just a number value by itself)   
--**NAME** - Supports color codes. Use underscores for spaces.  
--**LORE** - Supports color codes. Use underscores for spaces. Use colons to separate new lines of lore.   
--**ENCHANT** - You can use Minecraft enchantment namespaces here, check out our [**Enchantment Cheat Sheet**](https://bitbucket.org/ShaneBeeStudios/hungergames/wiki/Enchantments), you can also add the level of the enchantment.  
--**OWNER-NAME** - You can add an owner of a PLAYER_HEAD using `ownerName:playerNameHere`  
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
items:
    - STONE_SWORD 1 name:&7Survival_Sword lore:&eKill_your_enemies enchant:sharpness:2
    - BREAD 8 name:&6Peasant's_Bread lore:&7nom_nom_nom
    - PLAYER_HEAD 1 ownerName:ShaneBee name:&3Shane's_Head lore:&7Ooo_look_a_head
    - DIAMOND_SWORD 1 data:{Unbreakable:1b,display:{Name:'{"text":"Bob\'s_Sword"}'},Damage:500}
    - DIAMOND_PICKAXE 1 data:{CustomModelData:575757}
```
### ARMOR:
--Same as items, with the exception of amount.   
--Leather armour supports color. Use the [**Bukkit Dye Colors**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) or RGB color codes. You can use these websites to get [**potion color codes**](https://minecraft.tools/en/potion.php) or [**leather armor color codes**](https://minecraft.tools/en/armor.php)      
**EX**:
```yaml
chestplate: LEATHER_CHESTPLATE color:red
leggings: DIAMOND_LEGGINGS name:&7Fancy_Pants lore:&eKeeps_your_legs_warm enchant:fire_protection
```



### **POTIONS** (as items):
- You can add potions to your item list. There are two options:
1) Custom potions using potion effect types, duration and amplifiers
2) Using base vanilla Minecraft potions (the ones seen in creative mode)
They are done in the following fashion:
```yaml
POTION_ITEM potion-type:POTION_EFFECT_TYPE:DURATION:AMPLIFIER
POTION_ITEM potion-base:POTION_BASE
POTION_ITEM potion-base:POTION_BASE:UPGRADED(boolean):EXTENDED(boolean)
```
--**POTION ITEM**: You can use **POTION**, **SPLASH_POTION**, **LINGERING_POTION** or **TIPPED_ARROW**     
--**POTION_EFFECT_TYPE**: Represents potion effect types, used to create custom potions. You can use either [**Bukkit PotionEffectType Enums**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) or [**Minecraft Effect Namespaces**](https://minecraft.gamepedia.com/Status_effect#Effect_IDs)  
--**POTION_BASE**: Represents the base vanilla potions in Minecraft, used to get an exact vanilla potion. You can use [**Bukkit PotionType Enums**](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionType.html) or the [**Minecraft Potion Namespaces**](https://minecraft.gamepedia.com/Potion#Java_Edition). Can include "strong_" or "long_" to distinguish upgraded/extended potions, or you just use the upgraded/extended boolean options (see below).   
--**UPGRADED/EXTENDED(booleans)**: Used with potion-base to determine if the potion is the upgraded/extended version    
--**DURATION**: Time in ticks the potion will apply to the player  
--**AMPLIFIER**: 0 = normal potion (Strength 1), 1 = stronger potion (Strength 2), 2 = strongest (Strength 3) (I dunno what happens when it goes higher)  
--**COLOR**: Add different colours to your potions using RGB color codes or [**Bukkit Dye Colors**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html). You can use [**THIS**](https://minecraft.tools/en/potion.php) website to get potion color codes.   
--**MULTIPLE EFFECTS**: You can add multiple effects, separated by a semi-colon `;`   
\- ex: `potion-type:HEAL:60:2;LUCK:50:1`    

**EXAMPLES:**
```yaml
- POTION potion-type:HEAL:60:2
- SPLASH_POTION potion-type:HARM:20:1
- POTION potion-type:HEAL:60:0 2 name:&bHealing_Potion color:1213666
- POTION potion-type:HEAL:60:0;LUCK:50:1 2 name:&bLucky_Healing_Potion color:1213666
- TIPPED_ARROW potion-type:POISON:320:2 1 name:&aPoisonous_Arrow color:green
- TIPPED_ARROW potion-base:long_poison
- TIPPED_ARROW potion-base:strong_slowness
- POTION potion-base:harming:true:false #represents a 'strong_harming' potion
- SPLASH_POTION potion-base:poison:false:true #represents a 'long_poison' potion
```

### POTION EFFECTS:
- You can apply a potion effect to the player when they receive the kit.
- Done like so:
```yaml
POTION_EFFECT_TYPE:AMPLIFIER:DURATION
```
--**POTION_EFFECT_TYPE**: You can use either [**Bukkit enums**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) or [**Minecraft Effect Namespaces**](https://minecraft.gamepedia.com/Status_effect#Effect_IDs)     
--**AMPLIFIER**: 0 = normal potion (Strength 1), 1 = stronger potion (Strength 2), 2 = strongest (Strength 3) (I dunno what happens when it goes higher)   
--**DURATION**: Time in ticks the potion will apply to the player  (supports "forever")    
EX:
```yaml
potion-effects:
    - FIRE_RESISTANCE:2:forever
    - SPEED:1:forever
```