This is the core page for anyone configuring permissions for a (new) mod. Read this before starting on [Adding Support for a New Mod](Configuration-‐-Adding-Support-for-a-New-Mod).

## Two kinds of files

Each mod can have two separate, optional JSON files:

- `registries/groups/<mod>.json` — defines reusable **groups** of blocks/items/entities.
- `registries/permissions/<mod>.json` — defines the **permissions** themselves: when they fire (triggers) and what they match (data).

A mod doesn't need a groups file if a simple inline regex is enough (see "Groups are optional" below).

### Groups file

```json
{
  "mod": "create",
  "groups": {
    "create_machines": {
      "block": ["create:mechanical_arm", "create:deployer", "..."]
    }
  }
}
```

- `"mod"` determines whether this file is loaded at all — if that mod isn't installed on the server, the file is skipped.
- Each key under `"groups"` is a group name with a list of patterns per context (`block`, `item`, `entity`, `dimension`, `gui`). Patterns are **regexes**, case-insensitive.
- Patterns starting with `!` are an **explicit exclusion** (see "Negation" below).

### Permissions file

```json
{
  "mod": "create",
  "permissions": [
    {
      "id": "create_machines",
      "priority": 15,
      "item": { "display_name": [...], "item": "create:mechanical_arm", "lore": [...] },
      "category": "Create",
      "triggers": ["onRightClickBlock", "onLeftClickBlock"],
      "data": { "block": ["#create_machines"] }
    }
  ]
}
```

- `"id"` is the unique key a group uses to toggle this permission on/off.
- `"item"` is purely presentational (icon + text) for the `set_permission.json` menu.
- `"triggers"` lists the events this permission gets checked on. See the trigger catalog below.
- `"data"` decides what this permission matches, per context type (`block`, `item`, `entity`, `dimension`).

## `#groupname` references

A value starting with `#` in a `"data"` field refers to a group from **any** groups file — not just the one for the same mod.

### Groups merge across mod files

If two mod files both define a group with the same name, their pattern lists get **merged** (union), not overwritten. This is intentional design: `groups/minecraft.json` defines, for example:

```json
"redstone_delays": { "block": [".*:repeater", ".*:.*_comparator"] }
```

and `groups/create.json` extends that same group with Create's own equivalents:

```json
"redstone_delays": { "block": ["create:pulse_repeater", "create:pulse_extender", "..."] }
```

A single permission in `minecraft.json` (`redstone_delays`) therefore automatically also covers the Create variants, without Create needing its own duplicate permission. Use this pattern when a new mod adds a functional equivalent of an existing vanilla concept (its own door, its own button, its own repeater).

### Generic cross-mod patterns

Several groups in `groups/minecraft.json` are deliberately written to be **namespace-agnostic**, for example:

```json
"doors": { "block": [".*:.*_door", ".*:.*_trapdoor"] },
"redstone_switches": { "block": [".*:lever", ".*:.*_button", ".*:.*_pressure_plate"] }
```

Thanks to the `.*:` prefix, these automatically match **any** mod that registers a block named like `xxx_door` or `xxx_button` — no extra work needed. Always check this first before creating a new group for something that's probably already covered generically.

## ⚠️ Known pitfall: a non-existent group matches EVERYTHING

This is the single most important lesson from real-world use, so it bears repeating:

**If a permission's `data.block` (or `item`/`entity`) consists entirely of `#groupname` references, and none of those groups exist (typo, deleted, misspelled), that permission doesn't "never match" — it matches ALWAYS.**

Cause: when a group reference fails to resolve, that context key is internally treated as "no restriction" rather than "never applicable". Concrete example we hit in production: a group was accidentally named `anivals` instead of `anvils` (and the patterns themselves also contained the typo `anival` instead of `anvil`). The permission `use_anvils` referenced `#anvils`, which therefore resolved to nothing — with the result that this permission started blocking **every single block right-click on the entire server** for any group that hadn't explicitly enabled it, including blocks from completely unrelated mods.

**So always check, after adding or renaming a group:** does the group referenced by `#name` actually exist, spelled exactly that way, in at least one `groups/*.json` file?

## Negation (`!pattern`)

A pattern starting with `!` explicitly excludes. If a context key's list contains **only** negation patterns, the rule is: anything that doesn't match one of those patterns counts as a match (blacklist behavior). As soon as a matching negation pattern is found, that permission is fully ignored for that block/item/entity (regardless of other permissions in the list).

## Trigger catalog

### Generic (via `PermissionEvents`, works for blocks/items/entities from any mod)
`onRightClickBlock`, `onRightClickEmpty`, `onRightClickItem`, `onRightClickEntity`, `onLeftClickBlock`, `onLeftClickEmpty`, `onPlaceBlock`, `onEnderPearl`, `onChorusFruit`, `onSleepInBed`, `onXp`, `onBonemeal`, `onPickup`, `onDrop`, `onBucket`, `onMount`, `onAttack`, `onUse`, `onPlayerChangedDimension`, `onTrample`, `onMobSpawn`, `onPortalIgnition`.

### Mixin-specific (only fire on interaction with a specific class/method)
| Trigger | Source |
|---|---|
| `onEnterPortal` | `VaultPortalMixinConfig` (the_vault:vault_portal) and `NetherPortalMixinConfig` (minecraft:nether_portal) — a shared trigger, the block decides which permission matches |
| `onEVBlockInteract` | Easy Villagers block interaction |
| `onPickupVillager` | Easy Villagers pickup action |
| `onEPBlockInteract` | Easy Piglins block interaction (Barterer) |
| `onPickupPiglin` | Easy Piglins pickup action |

See [Mixin Reference](Developer-‐-Mixin-Reference) for the full list including which class/method each mixin targets.

## Priority & evaluation order

Permissions for the same trigger are checked **in order** (in practice, lower `priority` is evaluated first — verify this locally using the debug log, see [Reading PermCheck Debug Logs](Developer-‐-Reading-PermCheck-Debug-Logs)). As soon as the **first applicable** (non-ignored) permission is found, it alone decides the result — permissions further down the list are never checked. This is exactly why an accidental "matches everything" permission with a low priority (like the `anvils` example) can cause so much damage: it gets found first and blocks everything listed after it, for blocks it actually has nothing to do with.

## Dynamic "Contains" lore (mod-aware)

Instead of hand-writing a "Contains: X, Y, Z" lore line — which is how every permission used to look, and the source of a lot of inconsistency — a permission's `item.lore` can use a `join` line: a declarative, filtered, comma-joined list, built entirely in JSON.

```json
{
  "id": "redstone_delays",
  ...
  "item": {
    ...
    "lore": [
      [{"text": "» Click to toggle the status of this permission for %data_group_name%.", "color": "dark_gray"}],
      [{"text": " ", "color": "dark_gray"}],
      [{"text": "♦ Status: ", "color": "dark_gray"}, {"text": "%data_status% ", "color": "white"}],
      {
        "join": {
          "prefix": {"text": "♦ Contains: ", "color": "dark_gray"},
          "separator": {"text": ", ", "color": "gray"},
          "entries": [
            {"text": "Repeater", "color": "white", "conditions": ["mod:minecraft"]},
            {"text": "Comparator", "color": "white", "conditions": ["mod:minecraft"]},
            {"text": "Create Repeater/Extender variants", "color": "white", "conditions": ["mod:create"]}
          ]
        }
      }
    ]
  }
}
```

Each entry is filtered by its own `conditions` at render time; entries whose mod isn't loaded simply don't appear, and if none of them survive, the whole line is omitted rather than showing up empty. This is what replaced the old "Contains: All fence gate variants. If Macaw's Fences is installed: all railing gates." style of hand-written conditional text on `interact_fence_gates` — now:

```json
"entries": [
  {"text": "Fence Gates", "color": "white", "conditions": ["mod:minecraft"]},
  {"text": "Railing Gates", "color": "white", "conditions": ["mod:mcwfences"]}
]
```

This isn't a permission-specific feature — it's part of the general lore schema every `guis/*.json` file and every permission's `item.lore` shares. See [Configuring GUIs via JSON](Configuration-‐-Configuring-GUIs-Via-JSON) for the full mechanism (the `LoreSegmentJson`/`LoreJoinJson` schema, and the complete condition vocabulary, which now also includes `is_admin`/`is_op`/`is_part` on individual lore segments — not just whole items). This page just shows the permission-flavored example.

Use a `join` line instead of writing "Contains: ..." as static text whenever a permission covers more than one item, especially when some of those items only exist if an optional companion mod is also installed. Reserve a plain static "Allows: ..." lore line for a single behavioral description rather than a list of things (see `create_seats` or `vh_enter_vault` for examples) — a plain line doesn't need the `join` builder since it's just one segment.

## Checklist for a new permission

1. Does a generic group (`doors`, `redstone_switches`, etc.) already cover this block anyway? If so, do nothing.
2. If not: is there a logically related existing group worth extending (like extending `redstone_delays`)?
3. If not: create a new group, or use an inline regex directly in `data.block` (no `#` reference needed for simple, unique patterns).
4. Pick the right trigger(s) — usually `onRightClickBlock`. Only if the interaction doesn't go through the normal `Block.use()` path (e.g. entity collision like portals) is a mixin needed — see [Mixin Reference](Developer-‐-Mixin-Reference).
5. Validate the JSON and test with `/island admin debug true` + `/island admin reload`.
