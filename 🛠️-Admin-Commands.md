This section details all available administrative commands for managing islands. These commands are restricted to players with **Gamemaster** access or higher.

---

## Granting Access to Admin Commands

To allow a player to use these commands, you must give them operator permissions with a sufficient permission level:

1. Use `/op <player>` from the server console.
2. Open `ops.json` in your server root.
3. Set the `level` to **2** or higher.

By default, the `/op` command assigns level 4.

Example:
```json
{
  "uuid": "player-uuid",
  "name": "AdminUser",
  "level": 2,
  "bypassesPlayerLimit": false
}
```

A level 2 operator is considered a **Gamemaster**, granting access to all admin commands without full server control.

---

## `/island admin addMember <islandId> <player|uuid>`

Adds a player to an island. If the island has no current owner, this command promotes the added player to the owner role.

- Use a player’s name if they’re online.
- Use their UUID if they are offline.

This is useful for manually reassigning or restoring island ownership.

---

## `/island admin getId [player|uuid]`

Retrieves the island ID in two different ways:

- If no argument is provided, it returns the ID of the island the command sender is currently standing on.
- If a player name or UUID is provided, it returns the island ID that player belongs to.

This command is useful for tracking or debugging island ownership and structure.

---

## `/island admin menu [islandId]`

Opens the island GUI associated with the given ID.

- If no ID is specified, the GUI of the island at your current position will open.
- If an ID is provided, the corresponding island’s menu is opened remotely.

Useful for quickly reviewing or managing remote island data.

---

## `/island admin purge <islandId|amount> [clearCache]`

Permanently deletes abandoned islands, i.e., islands with **no owner or members**.

You can use this command in two ways:

- **Targeted purge:**  
  Use an exact island ID to remove a specific island.

  Example: `/island admin purge 1483`

- **Batch purge:**  
  Remove up to X abandoned islands in one operation.

  Example: `/island admin purge 20`

- Optionally, you can include `true` at the end to **clear any cached purge data**, which resets the queue and cancels currently pending purges.

⚠️ **This action is irreversible. Use with extreme caution.**

---

## `/island admin tp <islandId>`

Teleports the executor to the island identified by the given ID. This command is useful for inspecting islands, especially during moderation or troubleshooting.

---

## `/island admin reload`

Reloads all dynamic configuration files, including:

- The island and GUI registries
- The main `skyblockaddon-common.toml` configuration file

Does not require a server restart and is useful after updating config values or GUI layouts.

---

## `/island admin debug`

Toggles verbose debug logging in the server console.

When enabled, the server will log detailed information for every permission-related check, including:

- What triggered the check (e.g. block place, interaction)
- What permissions were evaluated
- Whether access was allowed or denied

This command is extremely helpful when customizing permissions or troubleshooting unexpected behaviors with access control.

---