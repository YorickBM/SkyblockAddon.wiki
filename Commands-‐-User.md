All player commands live under `/island` (with `/is` as an alias for the root command). For admin-only commands, see [Admin Commands](Commands-‐-Admin).

| Command | Description |
|---|---|
| `/island` (or `/is`) | Opens the main menu (`skyblockaddon:overview`) for your own island. |
| `/island create` | Generates a new island for you from the `structures/island.nbt` template. Has a cooldown and reserves a location/preloads chunks before actually placing the island. |
| `/island invite <player>` | Invites a player to your island. |
| `/island leave` | Leaves the island you're currently a member of. |
| `/island tp <player>` | Teleports you to the given player's island (if permissions allow it). |
| `/island request_tp <player>` | Asks a player for permission to teleport to them/their island. |
| `/island travel` | Opens the travel menu (`skyblockaddon:travel`) — quickly navigate between known destinations. |
| `/island hub` | Teleports you back to the central hub world/location. |
| `/island group <groupname> addMember <player>` | Adds a player to a specific permission group within your island (see [Permission System](Configuration-‐-Permission-System) for what groups mean). |

## Notes

- Most of these commands are only meaningful/usable in the Overworld (`OverWorldCommandStack`) — some won't work while you're in, say, the Nether or a Vault dimension.
- `/island create` has built-in anti-spam protection: there's a cooldown check, and placement happens asynchronously with timeouts for chunk preloading and location reservation. If island creation fails, a clear error appears in the server log (`Failed to place island for ...`, `Timed out waiting for island reservation for ...`, etc.).
- `/island group ... addMember ...` only changes *group membership within* your island — changing *which permissions* that group has is done through the in-game permission menu (category → toggle permission), not a separate command.

## See also
- [Permission System](Configuration-‐-Permission-System) for the underlying logic of groups and permissions.
- [Data & Storage](Configuration-‐-Data-&-Storage) for where island and membership data is kept.
