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

### /Island Teleport [playername]  
> A player can teleport to their own island by using the command `/island teleport`. If you wish to teleport to the island of another player you may add their in-game name after teleport `/island teleport <playername>`. This will send a request to given player to accept your teleportation request to their island.  
> _**Note:** By using this command, you are not required to leave your island if you wish to coop or interact with other players._

### /Island Invite \<playername>  
> You can invite a player to your island by using the command `/island invite <playername>`. This will send the given in-game name a request to join your island. This can only be done if the player is not part of an island yet.

## Admin Commands
These commands are only accessible for players with permission level 3 or higher. All these commands start with the prefix `/island admin` and can only be executed within the overworld.

### /island admin getId \<playername>
> Allows you to get the island Id for a specific user in-game.

### /island admin where
> Retrieve the island Id you are currently standing on. 

### /island admin addmember \<playername> \<islandId>
> Add the player as a member to the island with the given islandId.

### /island admin kick \<playername>
> Kick a player from their island, this will instantly remove the player from the island no matter what rank.

### /island admin demote \<playername>
> Demote a player within their island, such as an owner -> admin, admin -> member. A new owner will be automatically set.

### /island admin promote \<playername>
> Promote a player within the island, such as an member -> admin, admin -> owner. The active owner will be replaced!

### /island admin setowner [islandId] \<playername>
> Set the owner of an island to be your player, it can be either the player's own island if no [islandId] is given. Or as an owner of the given [islandId]. Active owners will be replaced, and the player is removed from their island if they are to be made owner of a different island.