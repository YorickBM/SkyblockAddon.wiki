This page documents all available settings found in the main configuration file for the mod.

File location:  
```plaintext
/config/skyblockaddon/config.toml
```

---

## `[config.island]` – Island Configurations

This section defines settings related to island spawning, visuals, and command usage.

```toml
[config.island]

  [config.island.spawn]
  height = "110"

  [config.island.particles]
  border = "TRUE"

  [config.island.create]
  cooldown = "5"
```

### Explanation:
- `spawn.height`:  
  Determines the Y-level at which the island structure (e.g., NBT schematic) will be placed when created.

- `particles.border`:  
  Enables or disables the particle outline at the island's build boundary. Useful for visual feedback of where someone's island may end.

- `create.cooldown`:  
  Prevents users from spamming the `/island create` command. Measured in seconds. Set to `0` for no cooldown.

---

## `[config.permissions]` – Permission Debug

```toml
[config.permissions]
debug = "FALSE"
```

### Explanation:
- `permissions.debug`:  
  When `TRUE`, logs permission-related events to the console. Helpful when configuring custom permissions in the permission registry.

---

## `[config.purge]` – Purge System Settings

These settings control the performance and behavior of island purging routines.

```toml
[config.purge]

batch_time = "15"

concurrent = "1"

blocks = "800"
```

### Explanation:
- `purge.batch_time`:  
  Time delay between purge task batches, in game ticks (20 ticks = 1 second). Adjust to avoid lag spikes.

- `purge.concurrent`:  
  Limits how many chunks are processed in parallel. A higher number speeds up purging but may increase CPU load.

- `purge.blocks`:  
  Number of blocks removed in one purge task cycle. Useful for tuning large-scale purging performance.

---

## Default Config Example

Here is a complete example of the default configuration file:

```toml
[config]

  [config.island]
    [config.island.spawn]
    height = "110"

    [config.island.particles]
    border = "TRUE"

    [config.island.create]
    cooldown = "5"

  [config.permissions]
  debug = "FALSE"

  [config.purge]
  batch_time = "15"
  concurrent = "1"
  blocks = "800"
```
