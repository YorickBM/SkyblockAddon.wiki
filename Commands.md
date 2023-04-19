Since this mod is a sever utility all interactions within the mod are done through events and or commands.

## Contents
* [Player Commands](#Player-Commands)
* [Admin Commands](#Admin-Commands)

## Player Commands
Players can use several different commands from the mod, each command is prefixed with `/island'` and allows for different sub-commands to be executed. Each command with its input, description and result can be found. To note is that all these commands may only be executed within the overworld.

### /Island Create  
> To create an new island the command `/island create` can be used. This command requires no input, and will generate a new island template for the player whom executes the command. Once the island is generated the player will automatically be teleported to their island.

### /Island Leave  
> To leave the island you are currently part of the command `/island leave` may be used. This command required no input, and will remove the player from the island whom executes the command. Once player is removed from the island they will be teleported to spawn coodinates that are defined within the [world capability]() data.

### /Island Teleport <playername>  
> A player can teleport to their own island by using the command `/island teleport`. If you wish to teleport to the island of another player you may add their in-game name after teleport `/island teleport <playername>`. This will send a request to given player to accept your teleportation request to their island.  
> _**Note:** By using this command, you are not required to leave your island if you wish to coop or interact with other players._

### /Island Invite <playername>  
> You can invite a player to your island by using the command `/island invite <playername>`. This will send the given in-game name a request to join your island. This can only be done if the player is not part of an island yet.

### /Island Accept <playername> 
> To accept a teleportation request or island invitation request the command `/island accept <playername>` may be used. This command will only accept the last given teleportation or invitation request. 

## Admin Commands
These commands are only accessible for players with permission level 3 or higher. All these commands start with prefix `/island admin` and can only be executed within the overworld.

### /Island admin getId <playername>
> To get the id of an island the player is part of the command `/Island Admin getId <playername>` may be used. This will give you a message with the island id, when clicked the island id will be copied to your clipboard.

### /Island admin setId <playername> <id>
> TO set a players island this is done with an island Id, the command `/Island admin setId <playername> <id>` allows this to be done. The player is required to be online, and in the overworld. On completion of the command, the player will also be teleported to his/her new island. This command will override if a player is already part of an existing island. 