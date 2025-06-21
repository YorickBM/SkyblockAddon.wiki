These are the core commands available to regular players on your Skyblock server. Each command provides tools for island management, travel, and social interaction.

---

## `/island`

Opens your island’s main menu.

This menu provides access to essential features like island upgrades, permissions, members, and configuration. Think of it as your personal control center for managing your island.

---

## `/island create`

Creates a brand new island for the player executing the command.

Players must not already be a member of another island. This action may be restricted by a configurable cooldown to prevent spam or abuse.

⚙️ Cooldown settings can be adjusted via the mod configuration file.  
👉 See the [Mods Configuration TOML](https://github.com/YorickBM/SkyblockAddon/wiki/Mods-Configuration-TOML#island-configurations) wiki page for more info.

---

## `/island invite <player>`

Sends an invitation to another **online player** to join your island.

- The invited player **must not be part of another island**.
- The player must accept the request before being added.
- Invitations will expire after a short time if not accepted.

This command is ideal for forming a new team or growing your current island group.

---

## `/island leave`

Leaves your current island.

- If you’re **not the owner**, you will simply be removed from the member list.
- If you’re the **owner**, a random member will automatically be promoted to the new owner.
- If there are **no remaining members**, the island becomes **abandoned**.
- This action can be undone **within 15 minutes** to prevent accidental loss.

---

## `/island tp [player|uuid]`

Teleports you to your own island.  
If you provide another **player name** or **UUID**, you will request to teleport to their island.

- If their island is **private**, they must **accept the request** before the teleport will complete.
- This allows for visiting friends’ islands while preserving privacy.

This is a core social feature used frequently for cooperation.

---

## `/island request_tp <player>`

Requests that another **online player** teleport to your island.

- The player must **accept** the teleport request.
- Useful for inviting friends or guests to your island for collaboration or showcase.

This command complements `/island tp`, giving players more control over who can visit them.

---

## `/island travel`

Opens the **public travel menu**.

From here, you can view and teleport to any island that has been marked as **public** by its owner. Great for exploring other players’ creations, shops, farms, or community hubs.

- Islands are listed by name, ID, or owner.
- This is your gateway to the larger Skyblock community.

---

## `/island group <groupName> addMember <player>`

Adds a player to a specific island **group**, by group name.

Groups may have permissions tied to them, such as building rights, storage access, or interaction abilities. Useful for organizing players into roles like builders, trusted, visitors, etc.

- The target player must be online.
- Group permissions are configured per island.

---