A step-by-step guide for wiring up permissions for a new mod, based on how we've done this for Create, Copycats, Chestmonster, the Vault portals, and more.

## Step 0: read the mod, don't guess

Before writing any JSON: extract the mod jar and look at:
- **`assets/<modid>/lang/en_us.json`** — gives you a complete overview of every block/item/entity and its readable name. This is your starting point for figuring out what's actually interactive.
- The actual block classes (`javap -p <class>`) — a lang key alone tells you nothing about whether a block actually has a `use()` override. We've repeatedly run into a block with a promising name (e.g. "Chestmonster Hand") that turned out to be a bare `Block` with no interaction at all.

## Step 1: decide whether the normal route works

Most interactions go through `Block#use()`, which is automatically caught by the generic `onRightClickBlock` trigger — **no mixin needed here**. This covers the vast majority of cases (machines, GUIs, copycat-style blocks, etc.).

A mixin is only needed when:
- the interaction runs through the mod's **own global Forge listener** instead of the block itself (like Easy Villagers/Easy Piglins' own `BlockEvents` class), or
- the mechanism runs via **entity collision** instead of a click (like portals via `entityInside`), or
- you need to catch something **earlier** than the point where the generic check would already block it (e.g. immediately on entering, instead of only after a dimension change).

See [Mixin Reference](Developer-‐-Mixin-Reference) for existing examples and which pattern applies.

## Step 2: write the groups.json (optional)

Only needed when:
- multiple blocks/items/entities should share the same permission, **and**
- there isn't already a generic, namespace-agnostic group that covers this (check `groups/minecraft.json` first: `doors`, `redstone_switches`, `chests`, `barrels`, `fence_gates`, etc. — these use `.*:` patterns and already work automatically for any mod).

```json
{
  "mod": "mymod",
  "groups": {
    "mymod_blocks": { "block": ["mymod:.*"] }
  }
}
```

For a mod with only one or two interactive blocks, a simple wildcard group (`mymod:.*`) is often enough and future-proof — new blocks from that mod get covered automatically.

## Step 3: write the permissions.json

```json
{
  "mod": "mymod",
  "permissions": [
    {
      "id": "mymod_interact",
      "priority": 10,
      "item": {
        "display_name": ["{\"text\": \"My Mod\", \"color\":\"yellow\", \"bold\":\"true\"}"],
        "item": "mymod:mainblock",
        "lore": [
          ["{\"text\":\"» Click to toggle the status of this permission for %data_group_name%.\",\"color\":\"dark_gray\"}"],
          ["{\"text\":\" \",\"color\":\"dark_gray\"}"],
          ["{\"text\":\"♦ Status: \",\"color\":\"dark_gray\"}", "{\"text\":\"%data_status% \",\"color\":\"white\"}"]
        ]
      },
      "category": "Miscellaneous",
      "triggers": ["onRightClickBlock"],
      "data": { "block": ["#mymod_blocks"] }
    }
  ]
}
```

Notes:
- `"category"` must be a category that actually exists in `guis/permissions.json` (see [Hooking a Custom Client GUI](Developer-GUI-‐-Custom-Client-GUI) for where that file lives), otherwise the permission is active but invisible in the menu.
- If this permission's contents span multiple items, use the structured `"contains"` field (see [Permission System](Configuration-‐-Permission-System)) instead of hand-writing a "Contains: ..." lore line — it's automatically filtered by which mods are actually loaded.
- After writing it, always check: **does every `#groupname` reference actually point to a group that exists?** See the pitfall in [Permission System](Configuration-‐-Permission-System) — a dangling reference matches everything, not nothing.

## Step 4: consider whether something should be covered more broadly

Does the mod add a functional equivalent of a vanilla concept (its own door, gate, pressure plate, repeater)? Check whether that's already covered automatically by a generic group in `groups/minecraft.json` before building something new for it.

Does the mod instead add a variant of a concept already covered by another mod's permission (like Create's own `track_signal`/`track_observer`, which conceptually belong with "railways")? Consider extending the existing permission with the extra blocks instead of creating a new one.

## Step 5: test

1. Put the files in the right place (`config/skyblockaddon/registries/permissions/` and `.../groups/`).
2. `/island admin debug true`
3. `/island admin reload`
4. Interact with the block as a member of a group without the permission → should show up in the log as `BLOCKED` with your permission ID.
5. Enable the permission for that group, try again → `ALLOWED`.

See [Reading PermCheck Debug Logs](Developer-‐-Reading-PermCheck-Debug-Logs) for how to read that output, including how to spot an accidentally-matches-everything permission (it shows up as "Blocked" on blocks that clearly have nothing to do with it).
