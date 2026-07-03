This document describes where SkyblockAddon keeps its files, and the distinction between **defaults shipped in the mod jar** and **runtime data that lives with the world save**.

## Location

Everything lives under the standard Forge config folder:

```
config/
├── skyblockaddon/
│   ├── language.json
│   ├── void_protection.json
│   ├── registries/
│   │   ├── permissions/          <- one JSON file per mod (create.json, the_vault.json, ...)
│   │   ├── groups/                <- one JSON file per mod
│   │   └── BiomeRegistry.json
│   └── guis/                      <- every GUI layout (permissions.json, members.json, overview.json, ...)
├── language.json                  <- top-level language file
└── void_protection.json           <- top-level copy, see below
```

> Some files intentionally exist at two paths (e.g. `config/void_protection.json` *and* `config/skyblockaddon/void_protection.json`). The top-level file is what `ResourceManager` extracts first; the one under `skyblockaddon/` is what the corresponding config class actually reads from afterwards. Edit the one under `skyblockaddon/` if you want to change something.

## The "generate if missing" principle

Almost every file above is managed by `ResourceManager.generateFile(...)`. The pattern is always the same:

1. Does the target file already exist on disk? → **do nothing**, your changes stay intact.
2. Doesn't it exist yet? → copy the default version bundled in the mod jar (`assets/skyblockaddon/...`) to disk.

This means:
- A manual edit to, say, `registries/permissions/create.json` survives a server restart and a mod update, as long as the file continues to exist.
- If a new mod version adds a **new** file (e.g. `registries/permissions/newmod.json`), it just gets created without touching anything else.
- Want a file reset back to the mod's default? Delete it from disk and restart (or run `/island admin reload`, see [Admin Commands](Admin-Commands)).

For entire folders (`registries/permissions/`, `registries/groups/`), the same thing happens per file inside that folder, via `extractResourceDirectory(...)`.

## What lives where

| File / folder | Contents | See also |
|---|---|---|
| `registries/permissions/<mod>.json` | Which permissions a mod has, with their triggers and block/item/entity matching | [Permission System](Permission-System) |
| `registries/groups/<mod>.json` | Reusable block/item/entity groups that permissions can reference (`#groupname`) | [Permission System](Permission-System) |
| `registries/BiomeRegistry.json` | Biome → icon mapping for the biome-picker menu | [Void Protection & Biome Registry](Void-Protection-Biome-Registry) |
| `void_protection.json` | Which entity types are protected from out-of-world damage | [Void Protection & Biome Registry](Void-Protection-Biome-Registry) |
| `guis/*.json` | The layout of every menu (items, slots, fillers, click actions) | [Hooking a Custom Client GUI](Hooking-A-Custom-Client-GUI) |
| `language.json` | Translation strings fetched via `SkyBlockAddonLanguage.getLocalizedString(...)` | — |
| `structures/island.nbt` | The NBT structure placed on `/island create` | [User Commands](User-Commands) |

## Per-island data: stored in the world save, not in `config/`

This is a different, and easy to miss, storage layer. Config files under `config/` are static *definitions* (which permissions/groups exist). Actual island data — which player owns which island, its groups, members, location — is **not** config: it lives inside the world save itself, tied to the Overworld.

### Where exactly

Each island is written to its **own file**, one per island, named by its UUID:

```
<world-save>/islanddata/<island-uuid>.nbt
```

This is handled by `NBTEncoder.saveToFile(Collection<Island>, Path)`: it iterates every loaded `Island`, and for each one resolves `<world-save>/islanddata/<uuid>.nbt` (the `<world-save>` root is resolved via vanilla's `LevelResource.ROOT`, i.e. the same folder that holds `level.dat`), deletes any existing file at that path, and writes the island's serialized NBT there. Loading back happens through the counterpart `NBTEncoder.loadFromFolder(Path, Class)` / `loadSingleFromFolder(Path, Class, UUID)`, which scan that same `islanddata/` folder.

Practically, this means:
- Island data is **per world save**. Copying/backing up a world backs up all island data with it; deleting the world deletes all islands with it.
- An individual island can be inspected, backed up, or restored by copying just its one `.nbt` file — you don't need to touch anything else.
- `/island admin load <islanddata> <uuid>` (see [Admin Commands](Admin-Commands)) reads directly from this per-island file layout to reload/restore a specific island.

### The world capability

Beyond the per-island files, SkyblockAddon also attaches a Forge **Capability** (`SkyblockAddonWorldProvider` / `SkyblockAddonWorldCapability`) to the Overworld's `ServerLevel`. This capability is `INBTSerializable`, so Forge automatically saves/loads it as part of that level's own save data (i.e., inside the world save, scoped to the Overworld dimension specifically — this is also why cross-dimension lookups like the Nether-portal permission check need to explicitly fetch the Overworld level to read this capability, rather than reading it from whichever dimension the player currently happens to be in). This capability is where island-generation bookkeeping (reserving a location for a new island, tracking which world positions are already claimed) lives, separate from the fully-formed per-island NBT files described above.

### `/island admin reload`

Reloads on demand:
- every `registries/permissions/*.json` and `registries/groups/*.json` file, back into memory,
- every `guis/*.json` file.

It does **not** reload per-island world data — that's not a config concept, it's live server state tied to the running world.
