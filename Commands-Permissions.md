[**HOME**](https://github.com/ShaneBeeStudios/hungergames/wiki/Home)
# __COMMANDS & PERMISSIONS__

You can see all available permissions with the command `/hg permissions`  
This will also show permissions you have setup for kits.

When in game, you will be blocked from running non HG commands.   
To bypass this, the permission is `hg.command.bypass`   

Users will be blocked from editing the arena when the game is not running.   
Use the `hg.create` permission to be able to edit the arena.

The base command for the game is `/hg`  
Here is a list of subcommands
```
Permissions:
'hungergames.command.create':
   Description: Create a new game arena
   Default: op
'hungergames.command.debug':
   Description: Debug an arena
   Default: op
'hungergames.command.delete':
   Description: Delete a game arena
   Default: op
'hungergames.command.edit':
   Description: Edit a game arena
   Default: op
'hungergames.command.forcestart':
   Description: Force start a game arena
   Default: op
'hungergames.command.join':
   Description: Join a game
   Default: true
'hungergames.command.join_others':
   Description: Join other players to a game
   Default: op
'hungergames.command.leave':
   Description: Leave a game
   Default: true
'hungergames.command.list':
   Description: List all players in your game
   Default: true
'hungergames.command.nbt':
   Description: Get the NBT of an item from the configs
   Default: op
'hungergames.command.permissions':
   Description: List of permissions
   Default: op
'hungergames.command.refill_chests':
   Description: Refill chests in a game
   Default: op
'hungergames.command.reload':
   Description: Reload configs/arenas
   Default: op
'hungergames.command.setexit':
   Description: Set the exit of a game, all games or the global exit
   Default: op
'hungergames.command.spectate':
   Description: Spectate a game
   Default: true
'hungergames.command.status':
   Description: Show status of a game
   Default: true
'hungergames.command.stop':
   Description: Stop the game
   Default: op
'hungergames.command.stopallgames':
   Description: Stop all games
   Default: op
'hungergames.command.team':
   Description: Create/join teams in a game
   Default: true
'hungergames.command.team.teleport':
   Description: Teleport to a team member
   Default: true
'hungergames.command.toggle':
   Description: Toggle a game
   Default: op
```