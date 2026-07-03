Every menu SkyblockAddon shows (`/island`, the permission screens, the biome picker, ...) is defined entirely in a `guis/*.json` file and rendered by the shared `yorickbm.guilibrary` framework — there is no per-menu Java class to write. This page documents that JSON schema.

For where these files live and how they get extracted/reloaded, see [Data & Storage](Configuration-‐-Data-&-Storage) and [Admin Commands](Commands-‐-Admin) (`/island admin reload`). For how another mod can intercept a menu before it opens, see [Hooking a Custom Client GUI](Developer-GUI-‐-Custom-Client-GUI). For what happens when a button is clicked, see [Island Event System & Hooks](Developer-GUI-‐-Island-Event-System-&-Hooks).

## Top-level structure

```json
{
  "key": "skyblockaddon:overview",
  "title": ["{\"text\": \"My Island\", \"color\": \"yellow\", \"bold\": \"true\"}"],
  "rows": 6,
  "items": [ ... ],
  "fillers": [ ... ]
}
```

| Field | Type | Meaning |
|---|---|---|
| `key` | string | The unique identifier used to open this menu (e.g. from `OpenMenuEvent`, or as an `onClick` target's `data` when opening a submenu). |
| `title` | list of text-component JSON strings | The inventory title. |
| `rows` | int | Number of inventory rows (1-6, standard chest GUI sizing). |
| `items` | list of `GUIItemJson` | Statically placed items, each pinned to an exact slot. |
| `fillers` | list of `GUIFillerJson` | Repeating patterns (backgrounds, borders) or dynamic, registry-driven content grids. |

## Static items (`items`)

```json
{
  "item": { "display_name": [...], "item": "minecraft:compass", "amount": 1, "lore": [...], "data": { "target_menu": "skyblockaddon:groups" } },
  "slot": 40,
  "action": {
    "onClick": "yorickbm.guilibrary.events.ItemOpenMenuEvent",
    "data": { "menu_key": "skyblockaddon:groups" }
  },
  "conditions": ["is_admin"]
}
```

| Field | Type | Meaning |
|---|---|---|
| `item.display_name` | list of text-component strings | Only the first entry is used as the actual item name. |
| `item.item` | string | Registry id of the item/block used as the icon. |
| `item.amount` | int | Stack size shown (purely visual). |
| `item.lore` | list of lore lines | See "Lore segments, conditions & the join builder" below — this is a structured, conditional format, not raw strings. |
| `item.data` | map of string→string | Written into the item's own NBT under a `"skyblockaddon"` compound tag. This is how, for example, the permission menu bakes a `permission_id` into each permission's icon — see the `SetGroupPermission` example in [Island Event System & Hooks](Developer-GUI-‐-Island-Event-System-&-Hooks). |
| `slot` | int | Exact inventory slot index (0-based, row-major) this item is pinned to. |
| `action.onClick` / `action.onSecondClick` | fully-qualified class name | The event class to construct and post on left-click / right-click. Must be a `GuiClickItemEvent` subclass (see [Island Event System & Hooks](Developer-GUI-‐-Island-Event-System-&-Hooks) for the built-in action classes, or your own — see [Hooking a Custom Client GUI](Developer-GUI-‐-Custom-Client-GUI)). |
| `action.data` | map of string→string | Carried forward as session data for whatever this action does — most commonly used when `onClick` opens another menu (`ItemOpenMenuEvent`), so the next menu's `ServerInterface.getData()` already has the right context (e.g. which `group_id` is being edited). |
| `conditions` | list of strings | Visibility rules — see below. Omit entirely if the item should always show. |

### Conditions

Evaluated per item, per viewer, right before rendering (`GuiDrawItemEvent`); a failing condition hides the item entirely rather than just disabling it. Known values:

| Condition | True when... |
|---|---|
| `is_admin` | The island's owner/admin is viewing. |
| `is_op` | The viewing player has server op permissions. |
| `is_part` | The viewing player is a member of the island being viewed. |

Prefix any of these with `!` to negate it (e.g. `"!is_admin"` — only show to non-admins). Multiple conditions on one item are combined; check `GuiEvents` in the mod source if you need the exact combination logic for a specific case, but in practice most items only ever use one condition.

## Fillers (`fillers`)

Fillers cover repeating regions instead of a single slot:

```json
{
  "item": { "item": "minecraft:gray_stained_glass_pane", "display_name": [" "] },
  "pattern": "EDGES"
}
```

| Field | Type | Meaning |
|---|---|---|
| `item` | `GUIItemStackJson` | Same shape as a static item's `item` field. |
| `pattern` | `EMPTY` \| `EDGES` \| `INSIDE` | Which slots this filler applies to: `EMPTY` = every currently-unused slot, `EDGES` = the border row/columns, `INSIDE` = every slot that isn't a border. |
| `action` | `GUIActionJson` | Same shape as a static item's `action` — useful for `INSIDE` fillers that are meant to be clickable (e.g. paginated entries). |
| `conditions` | list of strings | Same visibility rules as static items. |
| `event` | fully-qualified class name | Makes this an **dynamic, registry-driven filler** instead of a static repeating pattern — see below. |

### Dynamic fillers (pagination)

Any menu that lists a variable, potentially-paginated set of things — the permission list, the biome picker, the members list — uses a filler with an `event` class instead of (or alongside) a fixed `item`. That class must extend `yorickbm.guilibrary.events.GuiDrawFillerEvent` and is backed by a `SkyblockAddonRegistry` implementation that supplies one item per underlying data object (a `Permission`, a biome entry, a member, etc.) — see `RegistryEvents` (and its nested `PermissionsRegistry`, `GroupsRegistry`, `BiomeRegistry`, `MembersRegistry`, `IslandRegistry` variants) for the built-in ones. This is also the mechanism that automatically substitutes `%data_group_name%`, `%data_status%`, and any other `%data_<key>%` placeholder in an item's `display_name`/`lore` — see [Permission System](Configuration-‐-Permission-System) for a concrete example of how that's used.

You will not normally need to write a new one of these — the built-in registries already cover permissions, groups, group members, biomes, and islands. It's mentioned here so the `"event"` field in `guis/permissions.json`, `guis/biomes.json`, etc. doesn't look mysterious when you're reading them.

## Lore segments, conditions & the join builder

Lore is not just static text — every line is either a **plain segment list** or a **join** (a filtered, comma-joined list built from a set of candidate entries). Both are driven entirely by JSON; there is no lore-building code left anywhere in the mod's Java.

### Plain lines

```json
[
  {"text": "♦ Status: ", "color": "dark_gray"},
  {"text": "%data_status% ", "color": "white"}
]
```

Each segment is an object, not a raw text-component string:

| Field | Type | Meaning |
|---|---|---|
| `text` | string | The text itself (can include `%data_x%` placeholders, see [Permission System](Configuration-‐-Permission-System)). |
| `color` | string | Standard Minecraft color name. |
| `bold` / `italic` | boolean | Optional styling. |
| `conditions` | list of strings | Optional — hide just this segment unless met (see below). |

### Conditions

Any segment (in a plain line, or inside a `join`) can carry a `conditions` list. A condition that fails hides just that segment — not the whole item, unless every segment on the line fails. Recognised conditions (all negatable with a leading `!`):

| Condition | True when... |
|---|---|
| `is_admin` | The viewer is the island's owner/admin. |
| `is_op` | The viewer has server op permissions. |
| `is_part` | The viewer is a member of the island being viewed. |
| `mod:<id>` | The given mod id is currently loaded on this server. |

This is the same condition vocabulary used by whole-item/filler `"conditions"` fields (see the static items section above) — one shared evaluator, so `is_admin`/`is_op`/`is_part`/`mod:<id>` behave identically everywhere you can write a `conditions` list, whether that's a whole item, a filler, or a single lore segment.

### The `join` builder

A `join` line builds itself from a filtered, comma-separated list of candidate entries — this is the generic replacement for ever hand-writing a "Contains: X, Y, Z" style line:

```json
{
  "join": {
    "prefix": {"text": "♦ Contains: ", "color": "dark_gray"},
    "separator": {"text": ", ", "color": "gray"},
    "entries": [
      {"text": "Repeater", "color": "white", "conditions": ["mod:minecraft"]},
      {"text": "Comparator", "color": "white", "conditions": ["mod:minecraft"]},
      {"text": "Create Repeater/Extender variants", "color": "white", "conditions": ["mod:create"]}
    ],
    "conditions": ["is_op"]
  }
}
```

| Field | Type | Meaning |
|---|---|---|
| `prefix` | segment (optional) | Shown once, before the joined entries. |
| `separator` | segment (optional) | Inserted between surviving entries (never trailing, never leading). |
| `entries` | list of segments | Each filtered independently by its own `conditions`. |
| `conditions` | list of strings (optional) | Hides the *entire* line, checked before `entries` are even considered. |

Entries whose conditions fail are dropped silently; if every entry fails, the whole line disappears rather than showing an empty "Contains: " line. This is exactly what powers the permission system's mod-aware "Contains" lines — see [Permission System](Configuration-‐-Permission-System#dynamic-contains-lore-mod-aware) for a permission-flavored example, but the mechanism itself lives here and works in any `guis/*.json` file, not just permissions.

### Text component styling

Under the hood, each rendered segment still becomes a standard Minecraft text component; `text`/`color`/`bold`/`italic` map directly to that. If you need styling this schema doesn't expose (e.g. `obfuscated`, hover events), that's a sign the segment model needs extending — it's a small, generic class (`LoreSegmentJson`), not something baked into any specific menu.

## Putting it together: a minimal example

```json
{
  "key": "mymod:example",
  "title": ["{\"text\": \"Example Menu\", \"color\": \"gold\", \"bold\": \"true\"}"],
  "rows": 3,
  "items": [
    {
      "item": {
        "display_name": ["{\"text\": \"Close\", \"color\": \"red\"}"],
        "item": "minecraft:barrier"
      },
      "slot": 22,
      "action": { "onClick": "yorickbm.guilibrary.events.ItemCloseMenuEvent" }
    }
  ],
  "fillers": [
    {
      "item": { "item": "minecraft:black_stained_glass_pane", "display_name": [" "] },
      "pattern": "EDGES"
    }
  ]
}
```

## Testing changes

Edit the file under `config/skyblockaddon/guis/`, then run `/island admin reload` (see [Admin Commands](Commands-‐-Admin)) — no restart needed. If a menu doesn't show a change, double-check the file parsed at all (malformed JSON fails silently into a warning in the log rather than crashing the server) and that any `conditions` on the item you're expecting to see actually apply to you.
