[**HOME**](https://github.com/ShaneBeeStudios/hungergames/wiki/Home)
# __COMMANDS & PERMISSIONS__

When in game, you will be blocked from running non HG commands.   
To bypass this, the permission is `hg.command.bypass`   

Users will be blocked from editing the arena when the game is not running.   
Use the `hg.create` permission to be able to edit the arena.

The base command for the game is `/hg`  
Here is a list of subcommands

### Join:
`/hg join <arena>`  
You can join an arena of your choosing  
**Permission**: `hg.join`  
**Default**: All players

### Leave:
`/hg leave`  
You can leave your current game arena  
**Permission**: `hg.leave`  
**Default**: All players

### Spectate:
`/hg spectate <arena>`   
You can enter an arena and watch the other players without interrupting them.   
**Permission**: `hg.spectate`   
**Default**: OP   

### Stop:
`/hg stop <arena/all>`  
You can stop an active game or all active games  
**Permission**: `hg.stop`  
**Default**: OP

### Wand:
`/hg wand`  
Used to get the wand to create a new arena  
**Permission**: `hg.wand`  
**Default**: OP

### Create:
`/hg create <arena> <min-players> <max-players> <time=seconds>`  
This command is used to create a new game arena  
**Permission**: `hg.create`  
**Default**: OP

### AddSpawn:
`/hg addspawn`  
Used right after creating a new arena, to add a new spawn point for players who enter the game.    
The minimum number of spawns must be greater than or equal to the max-players you entered in the create command  
**Permission**: `hg.addspawn`  
**Default**: OP

### ChestRefill:
`/hg chestrefill <arena> <time=seconds>`   
Used to add a chest refill time to your arena. The time will equal the remaining time left in your game (in increments of 30) that chests in your arena will refill. If you would like to cancel this, set time to 0.   
**Permission**: `hg.chestrefill`   
**Default**: OP   

### ChestRefillNow:
`/hg chestrefillnow <arena>`   
Used to instantly refill chests.   
**Permission**: `hg.chestrefillnow`   
**Default**: OP 

### Debug:
`/hg debug`  
Right after creating a new arena, run this command to make sure you didn't miss anything  
**Permission**: `hg.debug`  
**Default**: OP

### SetWall:
`/hg setlobbywall <arena>`  
After you have created your new arena, you will now want to create your lobby wall for your game.    
Place 3 signs on a wall horizontally. Whilst looking at the far left one, run this command.  
**Permission**: `hg.setlobbywall`  
**Default**: OP

### BorderCenter:
`/hg bordercenter <arena>`   
After you have created your new arena, run this command to set the border center to the location of where you are standing.   
This is optional.   
**Permission**: `hg.bordercenter`    
**Default**: OP

### BorderSize:
`/hg bordersize <arena> <size=diameter>`   
After you have created your new arena, run this command to set the final border size for your arena.   
This is optional.   
**Permission**: `hg.bordersize`   
**Default**: OP

### BorderTimer:
`/hg bordertimer <arena-name> <start=seconds> <end=seconds>`   
After you have created your new arena, run this command to set the timer for your arena's border.    
Start = Time in seconds left in your game for the arena to start shrinking (must be in increments of 30)   
End = Time in seconds left in your game for the arena to stop shrinking   
**Permission**: `hg.bordertimer`   
**Default**: OP

### SetExit:
`/hg setexit`  
This will set the exit point for your arenas   
**Permission**: `hg.setexit`  
**Default**: OP

### Kit:
`/hg kit <kit-name>`  
Whilst in the game, before it starts, you can select a kit to use.  
**Permission**: `hg.kit`  
**Default**: All players

### ForceStart:
`/hg forcestart <arena>`  
This is used to force start a game, even if there's not enough players in the game  
**Permission**: `hg.forcestart`  
**Default**: OP

### Toggle:
`/hg toggle <arena>`  
Toggles and arena to locked/unlocked   
**Permission**: `hg.toggle`  
**Default**: OP

### List:
`/hg list`  
List of all players in a game   
**Permission**: `hg.list`  
**Default**: All players

### ListGames:
`/hg listgames`  
List of all active games   
**Permission**: `hg.listgames`  
**Default**: All players

### Team:
`/hg team <invite/accept/tp>`  
Use this to invite someone to team up with you and accept their invite, as well as TP to your team members.   
**Permissions**:     
`hg.team` = allows players to use the team system   
`hg.team.tp` = allows players to tp to other team members   
**Default**: OP

### Reload:
`/hg reload`  
Reloads the HungerGames configs  
**Permission**: `hg.reload`  
**Default**: OP