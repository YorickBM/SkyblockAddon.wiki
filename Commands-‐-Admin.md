All admin commands live under `/island admin ...` and require op level (permission level 2, standard `/op` access).

| Command | Description |
|---|---|
| `/island admin reload` | Reloads every `registries/permissions/*.json` and `registries/groups/*.json`, and every `guis/*.json` file, from disk. Reports how many permissions and GUIs were loaded. Use this after manually editing a JSON file. |
| `/island admin debug <true\|false>` | Toggles `[PermCheck]` debug logging (see [Reading PermCheck Debug Logs](Developer-‐-Reading-PermCheck-Debug-Logs)). Off by default — don't leave it on permanently on a busy server, it produces a lot of log lines. |
| `/island admin getId <player>` | Looks up a player's island ID. Handy to feed into other admin commands that expect an island ID. |
| `/island admin menu <island_id>` | Opens the overview menu (`skyblockaddon:overview`) for a specific island on your behalf, without it being your own island — for moderation/inspection. |
| `/island admin tp <player>` | Teleports you to the given player's island, bypassing permissions. |
| `/island admin addMember <island_id> <player>` | Directly adds a player as a member of the given island, bypassing the normal invite flow. |
| `/island admin setSkull <island_id> <skullTexture>` | Sets a custom player-head texture (skull) as the icon for the given island. |
| `/island admin load <islanddata> <uuid>` | Reloads island data from a given file/uuid — intended for recovery/migration. |
| `/island admin purge <target> [count] [clearCache]` | Purges inactive islands. `target` selects which ones, `count` limits how many, `clearCache` also clears the internal cache. Asks for confirmation before actually running. |
| `/island admin cleanchunks [all]` | Scans and cleans up chunks tied to removed/purged islands. `all` widens the scan to every island instead of just the obvious candidates. |

## Handle with care

- **`purge`** and **`cleanchunks`** are destructive. Both log extensively (`cleanchunks: failed to ...`, `Finished purging`, etc.) — check the console output afterwards.
- **`load`** overwrites existing island data for the given uuid if it already exists.

## See also
- [Reading PermCheck Debug Logs](Developer-‐-Reading-PermCheck-Debug-Logs) for what you'll see after `/island admin debug true`.
- [Data & Storage](Configuration-‐-Data-&-Storage) for exactly what gets reloaded by `/island admin reload`.
