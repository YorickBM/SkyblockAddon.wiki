Two small, separate systems, both driven by a simple JSON config file.

## Void Protection

**File:** `config/skyblockaddon/void_protection.json`
**Class:** `core/configs/VoidProtectionConfig`

```json
{
  "entities": [
    "minecraft:player",
    "the_vault:doll_mini_me",
    "the_vault:spirit"
  ]
}
```

### What it does

`PlayerEvents.onVoidFall` listens for `LivingDamageEvent`. When:
1. the damage source is `DamageSource.OUT_OF_WORLD` (void damage), **and**
2. the entity's registry name matches one of the patterns in `entities` (regex, case-insensitive), **and**
3. the entity is in the Overworld, **and**
4. the position lies on a known island,

then:
- the damage is cancelled (`setCanceled(true)`),
- the entity's fall state is reset,
- the entity is teleported back to the island via `ForgeIsland.teleportTo(entity)`.

In other words: players (and the listed the_vault entities) don't die from falling into the void — they get placed back on their island instead.

### Adding patterns

`entities` entries are regexes, so you can use both exact names (`minecraft:player`) and patterns (`mymod:.*_familiar`) to also protect, say, a tamed pet or companion entity.

> Note: this only works in the Overworld, and only on a known island position — falling into the void outside any island isn't caught by this.

## Biome Registry

**File:** `config/skyblockaddon/registries/BiomeRegistry.json`
**Class:** `core/registries/BiomeRegistry`

```json
{
  "biomes": {
    "minecraft:badlands": "minecraft:DEAD_BUSH",
    "minecraft:desert": "minecraft:DEAD_BUSH",
    "minecraft:forest": "minecraft:DEAD_BUSH"
  }
}
```

### What it does

A simple `biome registry name → item icon` mapping. This feeds the biome-picker menu (`guis/biomes.json`), where players can change their island's biome — each entry here decides which item represents a biome in that menu.

### Editing

Want a biome to show a different icon, or to add/remove a biome from the picker? Just edit the entry, or add a new `"minecraft:biome_name": "minecraft:ICON"` line. No separate permission wiring is needed — this file purely decides which biomes are selectable and how they look in the menu.
