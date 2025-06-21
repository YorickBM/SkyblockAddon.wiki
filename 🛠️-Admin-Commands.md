Admin commands allow server administrators to manage islands without needing direct access to the data files. These commands are only available to **Gamemasters or higher**.

## 🔐 Permissions

To give a player access to these commands:
- Use `/op <player>` in the server console.
- Then edit `ops.json` and set their permission level to **2 or higher**.
- Default `/op` gives **level 4**.

---

## 📜 Command List

### `/island admin addMember <islandId> <player|uuid>`
Adds a player to an existing island:
- If the island has **no owner**, the player becomes the **new owner**.
- Can accept either an **online player's name** or their **UUID**.

---

### `/island admin getId [player|uuid]`
Returns the **island ID**:
- If **no argument** is given, returns the island ID the executor is standing on.
- If a **player name or UUID** is provided, returns the island ID they are a part of.

---

### `/island admin menu [islandId]`
Opens the **island menu**:
- Without arguments: opens the menu for the island you're standing on.
- With `islandId`: opens that island’s menu.

---

### `/island admin purge <islandId|amount> [clearCache]`
Purges **abandoned islands** (those with no owner or members).

- Purge a specific island:  
  `/island admin purge 12345`

- Purge multiple islands:  
  `/island admin purge 20`

- Optionally clear the purge cache:  
  `/island admin purge 20 true`

⚠️ **Warning:** This action is **irreversible**. Purged data is permanently deleted.

---

### `/island admin tp <islandId>`
Teleports you to the **island with the given ID**.

---

### `/island admin reload`
Reloads dynamic configurations:
- Includes GUIs, registries, and the main `toml` config file.

---

### `/island admin debug`
Toggles debug mode in the console:
- Logs internal permission checks.
- Shows trigger types, evaluated permissions, and access decisions.
- Useful for troubleshooting permission registry changes.

---

## 🧙 What is a Gamemaster?
A **Gamemaster** is any player with **permission level 2 or higher** (as configured in `ops.json`).  
They can access all admin-level commands but **do not** have full server control like level 4 operators.

```json
{
  "uuid": "player-uuid",
  "name": "GamemasterName",
  "level": 2,
  "bypassesPlayerLimit": false
}
```

---