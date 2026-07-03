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
| `item.lore` | list of lists of text-component strings | Each inner list is one lore line; each string in it is one text segment on that line (this is why lore lines with multiple colors are written as `["seg1", "seg2"]` rather than one combined string). |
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

Any menu that lists a variable, potentially-paginated set of things — the permission list, the biome picker, the members list — uses a filler with an `event` class instead of (or alongside) a fixed `item`. That class must extend `yorickbm.guilibrary.events.GuiDrawFillerEvent` and is backed by a `SkyblockAddonRegistry` implementation that supplies one item per underlying data object (a `Permission`, a biome entry, a member, etc.) — see `RegistryEvents` (and its nested `PermissionsRegistry`, `GroupsRegistry`, `BiomeRegistry`, `MembersRegistry`, `IslandRegistry` variants) for the built-in ones. This is also the mechanism that automatically substitutes `%data_group_name%`, `%data_status%`, and any other `%data_<key>%` placeholder in an item's `display_name`/`lore` — see [Permission System](Permission-System) for a concrete example of how that's used.

You will not normally need to write a new one of these — the built-in registries already cover permissions, groups, group members, biomes, and islands. It's mentioned here so the `"event"` field in `guis/permissions.json`, `guis/biomes.json`, etc. doesn't look mysterious when you're reading them.

## Text component strings

Every place that takes "text-component JSON strings" in this schema (`display_name`, `title`, `lore` segments) is a raw Minecraft text component, serialized as a string:

```json
"{\"text\": \"Status: \", \"color\": \"dark_gray\"}"
```

Multiple segments on the same line are written as separate strings in the same inner list, so they can each have their own color:

```json
["{\"text\": \"♦ Status: \", \"color\": \"dark_gray\"}", "{\"text\": \"Enabled\", \"color\": \"green\"}"]
```

> Note: this generic `lore` field only supports static, always-shown text. Permission entries specifically also support a separate, mod-aware `"contains"` field that generates a filtered "Contains: ..." line dynamically at render time — that's a permission-specific mechanism, not part of this general GUI schema. See [Permission System](Configuration-‐-Permission-System#dynamic-contains-lore-mod-aware) for how it works.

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
