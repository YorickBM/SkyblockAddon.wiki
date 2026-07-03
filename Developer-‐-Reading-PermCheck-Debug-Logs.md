Enable debug logging with [`/island admin debug true`](Commands-‐-Admin) to see, for every interaction, exactly how the permission system arrived at its decision. Turn it back off with `/island admin debug false` — don't leave it on permanently, it produces one line per interaction.

## Anatomy of a log line

```
[PermCheck] trigger=onRightClickBlock block=the_vault:card_essence_extractor group=[Members] -> BLOCKED
  Passed permissions:             -
  Blocked permissions:            use_anvils
  Ignored permissions on trigger: vh_crystal_modification, vh_gear, vh_tools, ...
```

| Field | Meaning |
|---|---|
| `trigger` | Which trigger fired (see [Permission System](Configuration-‐-Permission-System) for the full catalog). |
| `block=` / `item=` / `entity=` | What was interacted with. |
| `group=[...]` | The player's permission group on this island. |
| `-> ALLOWED` / `-> BLOCKED` | Final result. |
| **Passed permissions** | Permissions that matched and were enabled for this group. |
| **Blocked permissions** | The permission that matched, was disabled, and therefore produced the **deciding** result. |
| **Ignored permissions on trigger** | Every other permission that also declares this trigger, but whose `data` didn't match this specific block/item/entity — these are never the reason for the outcome. |

Once something appears under **Blocked permissions**, that's the reason for `BLOCKED` — everything else in the list (Ignored) is purely informational and irrelevant to the outcome.

## Common patterns and what they mean

### 1. The expected permission shows up as "Blocked", and that's correct
```
Blocked permissions: vh_companions
```
The group simply hasn't enabled this permission. This is **not a bug** — go to the permission menu and turn it on for that group.

### 2. A permission blocks a block it clearly has nothing to do with
```
block=the_vault:card_essence_extractor ... Blocked permissions: use_anvils
```
This is the `#groupname`-matches-everything symptom from [Permission System](Configuration-‐-Permission-System). Check whether `use_anvils` (or whichever permission is showing up here incorrectly) references a `#groupname` that doesn't exist, e.g. due to a typo in `groups/*.json`. Fix the group name/spelling, not the permission itself.

### 3. The same interaction logs twice, with a different trigger
```
[PermCheck] trigger=onRightClickBlock block=easy_villagers:... -> ALLOWED
[PermCheck] trigger=onEVBlockInteract block=easy_villagers:... -> ALLOWED
```
Normal for mods with their own, extra-specific mixin trigger on top of the generic check (see [Mixin Reference](Developer-‐-Mixin-Reference)) — both checks run independently. If you see this happening for a block from a **different** mod than the one the second trigger belongs to (e.g. `onEVBlockInteract` firing on a `the_vault:` block), that mixin is missing a namespace guard.

### 4. No PermCheck line at all, despite expecting an interaction
If you expect an interaction to be checked (e.g. entering a portal) but see **no** log line whatsoever, the underlying mixin/listener probably isn't firing. Check:
- Is the mixin listed in the right `*.mixin.json` under `"server"`?
- Is the `method` value in the `@Inject` annotation the correct SRG name (see the warning in [Mixin Reference](Developer-‐-Mixin-Reference))?

### 5. Server says `BLOCKED`, but the player still sees (part of) the interaction happen
This is a client/server desync, not a bug in the permission check itself — the server correctly denied it, but the client had already shown an animation/GUI/sound locally before the server could respond. See the "Client/server desync" section in [Mixin Reference](Developer-‐-Mixin-Reference) for the generic fix already in place in `PermissionEvents.denyEvent(...)`.

## Quick diagnosis checklist

1. Is the expected permission under **Blocked**? → check whether the group has it enabled.
2. Is an unexpected/irrelevant permission under **Blocked**? → check that permission's `data` for a dangling `#groupname` reference.
3. No line shown at all? → check whether the mixin/trigger actually fires (wrong SRG name, mixin not registered).
4. Log says ALLOWED but it feels blocked to the player (or vice versa)? → check for a client/server desync.
