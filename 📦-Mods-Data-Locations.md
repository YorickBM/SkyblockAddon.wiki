This page outlines where and how the mod stores data in your server files. You'll learn where each type of data is located, what it contains, how it can be modified, and some hidden tips to enhance your server setup!

---

## Starter Island

The starter island is defined using a `.NBT` structure file located at:

```plaintext
/config/skyblockaddon/island.NBT
```

**Customizing the Starter Island**

You can create and use your own custom island by exporting a structure using Minecraft’s **Structure Blocks**:

1. In-game, use a **Structure Block** to save the desired island as a `.NBT` file.
2. Place the file in the above config folder.
3. Name the file exactly:
   ```plaintext
   island.NBT
   ```
4. Restart your server to apply changes.

> ⚠️ **Important:** The island is cached during server startup. You must restart the server after replacing the file for the new island to take effect.

---

## GUIs

> ⚙️ *Work in Progress*  
This section will detail how GUI menus are defined and configured in a future update.

---

## Registries

> ⚙️ *Work in Progress*  
More information on custom registries and how the mod handles them will be added soon.

---

## Mod Language / Localization

The mod supports full customization of all user-facing messages through a language file located at:

```plaintext
/config/skyblockaddon/language.json
```

**Editing Language Strings**
- This file contains all player-visible messages used in commands, prompts, and feedback.
- You can modify any string to match your server's theme or language.
- To reload the language file without restarting, use:
  ```
  /island admin reload
  ```

> 🗣️ The default language provided is English (`en_us`), but this file can be translated or customized freely.

---

## World Data

The mod stores world-specific metadata used for island generation in the following file:

```plaintext
/WORLD/data/capabilities.dat
```

**Stored Information Includes:**
- The last generated island position
- A list of purged island locations available for reuse
- The internal NBT format version for compatibility

> ⚠️ **Important:**  
Do not modify this file while the server is running! Changes made while the server is active will be **overwritten** on the next save.  
Always shut down the server before editing this file manually.

---

## Island Data

Each island is stored individually in its own `.NBT` file within:

```plaintext
/WORLD/islanddata/<island_id>.NBT
```

**Island File Contents:**
- World center coordinates of the island
- List of owned/affected chunks
- Island group associations
- Member UUIDs and roles
- Spawn/teleport location
- Island biome
- Owner UUID
- Public/private status
- Unique island ID

These files are:
- **Loaded** into memory when the world loads
- **Saved** during each world save or with the `/save-all` command
- **Compatible** with automated backup systems

> ⚠️ **Important:**  
Do not manually edit these files while the server is running. Always ensure the server is completely shut down before making changes.  
For safer management, use in-game admin commands to manipulate island data.
