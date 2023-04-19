The mod uses world and player capabilities to store data and information. As the data is stored inside .dat files, an NBT Editor is necessary to view and edit them.
Make sure to only change these files when the player is offline for player data and when the server is offline for world data. Also, it should be noted that the data in these files are not synchronized on load and it is presumed to be synced since the mod keeps them synchronized when it is operating and saves the data to these files.

## Contents
* [World Spawn Configuration](#World-Spawn-Configuration)
* [Player Island Configuration](#Player-Island-Configuration)
* [Island Data](#Island-Data)

## World Spawn Configuration
Every island's data is kept in the world data/configuration file, which can be located at '/world/data/capabilities.dat'.

The coordinates the mod will use when the player is transferred to the spawn and the location where the next island will be generated are both editable in this data file. The explanation for the island data within this file may be found [here](#Island-Data).

Be careful when modifying this file since if something goes wrong at the startup, the mod may not necessarily be disabled. All data may be overwritten and lost upon shutdown. Make sure to create a backup before modifying any data within this file!  
**Be advised to NOT edit this file! The mod uses these parameters to calculate island positions, if modified these calculations may be wrong and allow errors/unexpected behavior to occur.**

![World Data NBTExplorer](https://i.imgur.com/c5FJLFV.png)

## Player Island Configuration
Every player has their own player data file that can be found in '/world/playerdata/players-uuid.dat'.

Within this file, the ID of the island that the player is part of can be changed. The value will be empty if the player is not part of any island.
Make sure to create a backup before modifying any data within this file!

![Player Data NBTExplorer](https://i.imgur.com/oouG3Yk.png)

## Island Data
Each island is stored within the world file with a unique id. 

Within the island's data, the player UUID of the owner of the island is placed. If this value is not present, it means that the island is abandoned and cannot be joined by anyone. Furthermore, for each island, a list of all player UUIDs is stored which are also part of the island. 

Lastly, the file contains the location coordinates of the island's center point, which users are teleported to when teleporting to the island.

![Island Data NBTExplorer](https://i.imgur.com/rtoOBQp.png)

