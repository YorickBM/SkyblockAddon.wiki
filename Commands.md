Since this mod is a sever utility all interactions within the mod are done through events and or commands.

## Contents
* [Player Commands](#Player-Commands)
* [Admin Commands](#Admin-Commands)

## Player Commands
Players can use several different commands from the mod, each command is prefixed with '/island' and allows for different sub-commands to be executed. Each command with its input, description and result can be found.
To note is that all these commands may only be executed within the overworld.

> /Island Create  
> To create an new island the command '/island create' can be used. This command requires no input, and will generate a new island template for the player whom executes the command. Once the island is generated the player will automatically be teleported to their island.

> /Island Leave  
> To leave the island you are currently part of the command '/island leave' may be used. This command required no input, and will remove the player from the island whom executes the command. Once player is removed from the island they will be teleported to spawn coodinates that are defined within the [world capability]() data.

> /Island Undo  
> Once you have left an island the command '/island undo' may be executed within 60 minutes of leaving the island to undo this action. Once command is executedthe player will rejoin their previously left island and be teleported. Beware if you have joined another island within this time period, you are forcefully removed from that island to rejoin the previous one. This CANNOT be undone.

> /Island Teleport <playername>  
> A player can teleport to their own island by using the command '/island teleport'. If you wish to teleport to the island of another player you may add their in-game name after teleport '/island teleport YorickBM'. This will send a request to given player to accept your teleportation request to their island.  
> _**Note:** By using this command, you are not required to leave your island if you wish to coop or interact with other players._

> /Island Invite <playername>  
> You can invite a player to your island by using the command '/island invite <playername>'. This will send the given in-game name a request to join your island.

> /Island Accept  
> To accept a teleportation request or island invitation request the command '/island accept' may be used. This command will only accept the last given teleportation or inivtation request. 

> /Island Biome <biome>  
> To alter the biome your island is within the command '/island biome <biome>' can be executed. After the execution of this command the biome of all chunks of your island are altered, for this update to be seen on client a rejoin of the server my be required.

## Admin Commands
Currently no commands within the mod are restricted to OP players.