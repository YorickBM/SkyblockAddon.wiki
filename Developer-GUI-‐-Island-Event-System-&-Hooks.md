SkyblockAddon's own menus never call internal island logic directly from a click handler. Instead, every button click builds a small **action event**, posts it on the normal Forge event bus, and a single internal listener (`IslandGuiEvents`) does the actual "look up the island, mutate it" work. This page documents that system so another mod can trigger the same actions, or react to them, without ever calling SkyblockAddon's internal classes directly.

There are two separate families of events here — don't confuse them:

| Family | Package | Purpose |
|---|---|---|
| **Action events** | `yorickbm.skyblockaddon.events.IslandEvents` (nested classes) | *Triggers* a change (set spawn, kick a member, toggle a permission, ...). Posted on the Forge bus, processed by `IslandGuiEvents`. Cancelable. |
| **Notification events** | `yorickbm.skyblockaddon.events.api.Forge*Event` | Fired *after* something already happened, purely for other mods to react to. Read-only wrappers, posted on the Forge bus. |

## Action events: how a click becomes a data change

Every action class extends `yorickbm.skyblockaddon.events.IslandEvents`, which itself extends guilibrary's `GuiClickItemEvent` (a normal, `Event.Result`-capable Forge event). All of them share the exact same constructor shape:

```java
new IslandEvents.SetSpawnPoint(serverInterface, serverPlayer, slot, guiItem);
```

- `serverInterface` — the guilibrary abstraction over the currently-open menu (`ServerInterface`). Its `getData()` returns a `CompoundTag` holding session context (e.g. which group is currently being edited).
- `serverPlayer` — the player performing the action.
- `slot` / `guiItem` — the clicked inventory slot and the guilibrary item wrapper. `getClickedItem()` (inherited from `GuiClickItemEvent`) reads the actual `ItemStack`, whose own NBT (under the `"skyblockaddon"` compound tag) can carry additional per-item data.

Once posted, `IslandGuiEvents` has exactly one `@SubscribeEvent` handler per action class (`onSetSpawnPointEvent`, `onKickMemberEvent`, `onSetGroupPermissionEvent`, etc.). Each of these:
1. Returns immediately if `event.isCanceled()` is true.
2. Reads whatever context it needs from `event.getIsland()`, `event.getTarget()`, the clicked item's NBT, and/or the `ServerInterface`'s session data.
3. Performs the actual mutation.
4. Fires the matching internal `core.events.*` event (which in turn gets mirrored to the public `Forge*Event` notification, see below).
5. Calls `event.getHolder().update()` to refresh whatever menu is open.

Because these are standard Forge events, **any mod can also listen to them** with `@SubscribeEvent` at a priority before `IslandGuiEvents`, inspect them, and call `event.setResult(Event.Result.DENY)` (or `setCanceled(true)`) to veto the action before SkyblockAddon's own handler runs.

### Worked example: `SetSpawnPoint`

Fully decoded from `IslandGuiEvents.onSetSpawnPointEvent`:

```java
public void onSetSpawnPointEvent(IslandEvents.SetSpawnPoint event) {
    if (event.isCanceled()) return;

    ForgeIsland island = event.getIsland();
    ServerPlayer player = event.getTarget();

    if (!island.getIslandBoundingBox().isInside(toInternal(player.blockPosition()))) {
        player.sendMessage(new TextComponent(getLocalizedString("island.setspawn.outside"))
                .withStyle(ChatFormatting.RED), player.getUUID());
        event.setResult(Event.Result.DENY);
        return;
    }

    Vec3i oldSpawn = island.getSpawn();
    island.setSpawnPoint(toInternal(player.blockPosition()));

    IslandEventBus.fire(new IslandDataUpdateEvent(island, IslandDataUpdateEvent.Field.SPAWNPOINT, oldSpawn, island.getSpawn()));
    event.getHolder().update();
}
```

Notable: this action needs **no extra data at all** beyond the player's own current position — it sets the spawn to wherever the player is standing, and denies (with a translated chat message) if that's outside the island's bounding box. So to trigger this from another mod:

```java
IslandEvents.SetSpawnPoint event = new IslandEvents.SetSpawnPoint(serverInterface, player, slot, guiItem);
MinecraftForge.EVENT_BUS.post(event);
```

The only real requirement here is a valid `ServerInterface` (since `getHolder().update()` is called unconditionally at the end) — `slot`/`guiItem` aren't read by this particular handler at all.

### Worked example: `SetGroupPermission` (uses item + session data)

Not every action is as simple. `onSetGroupPermissionEvent` reads:
- `permission_id` (a `String`) from the **clicked item's own NBT**, under its `"skyblockaddon"` compound tag — i.e. `event.getClickedItem().getTagElement("skyblockaddon").getString("permission_id")`.
- `group_id` (a `UUID`) from the **menu session's data** — i.e. `event.getHolder().getData().getUUID("group_id")`.

If either key is missing, the event is denied outright (`setResult(Event.Result.DENY)`). This is the same NBT-driven context mechanism described in [Hooking a Custom Client GUI](Developer-GUI-‐-Custom-Client-GUI) — the permission menu's `guis/set_permission.json` bakes `permission_id` into each permission's icon item, and the `group_id` is carried on the `ServerInterface` for as long as that group's permission screen is open.

**Practical implication:** to trigger this kind of action from outside a real GUI session, you need to construct a `ServerInterface` whose `getData()` already contains the right session keys, and/or an `ItemStack` with the right `"skyblockaddon"` NBT — not just plain constructor arguments. For most third-party use cases, it's simpler and more robust to just **listen** to the resulting notification event (see below) than to try to synthesize one of these action events from scratch.

### All action classes

| Class | Effect |
|---|---|
| `SetSpawnPoint` | Sets the island's spawn to the acting player's current position (must be inside the island's bounding box). |
| `TeleportToIsland` | Teleports the acting player to an island. |
| `TravelToIsland` | Opens/executes a travel-menu selection. |
| `LeaveIsland` | Removes the acting player from their current island. |
| `InviteNewMember` | Invites a player to the island. |
| `KickMember` | Removes a member from the island. |
| `ChangeVisibility` | Toggles the island's public/private visibility. |
| `CreateNewGroup` | Creates a new permission group on the island. |
| `RemoveGroup` | Deletes a permission group. |
| `SetPlayerGroup` | Moves a member into a different permission group. |
| `SetGroupPermission` | Toggles a single permission on/off for a group. |
| `UpdateBiome` | Changes the island's biome. |

## Notification events: reacting to changes

For simply **reacting** to something that already happened, listen to the public `Forge*Event` classes in `yorickbm.skyblockaddon.events.api`. These are plain, read-only Forge events (no action needed, no session context to construct):

```java
@SubscribeEvent
public static void onIslandDataUpdate(ForgeIslandDataUpdateEvent event) {
    if (event.getField() == IslandDataUpdateEvent.Field.SPAWNPOINT) {
        // event.getIsland(), event.getOldValue(), event.getNewValue()
    }
}
```

| Event | Fields |
|---|---|
| `ForgeIslandCreatedEvent` | `getIsland()`, `getOwner()`, `getOwnerUUID()` |
| `ForgeIslandDeletedEvent` | `getIsland()`, `getOwner()`, `getOwnerUUID()` |
| `ForgeIslandDataUpdateEvent` | `getIsland()`, `getField()` (enum, e.g. `SPAWNPOINT`), `getOldValue()`, `getNewValue()` |
| `ForgeIslandGroupUpdateEvent` | `getIsland()`, `getGroupId()`, `getGroupName()`, `getAction()` (enum) |
| `ForgeIslandMemberUpdateEvent` | `getIsland()`, `getMemberUUID()`, `getAction()` (enum) |
| `ForgeTeleportToIslandEvent` | `getIsland()`, `getPlayer()` |
| `ForgeIslandGuiOpenEvent` | `getIsland()`, `getGuiType()` (enum), `getPlayer()` |
| `ForgePermissionUpdateEvent` | `getIsland()`, `getGroupId()`, `getPermissionId()`, `getPlayer()`, **`isEnabled()` / `setEnabled(boolean)`** |

`ForgePermissionUpdateEvent` is the one exception worth calling out: unlike the others, it exposes a **setter** (`setEnabled(boolean)`), meaning a listener can actually override whether the permission ends up enabled or disabled — not just observe it. Every other notification event here is purely informational.

## What NOT to hook into: `IslandEventBus`

You may also come across `yorickbm.skyblockaddon.core.events.IslandEventBus` and its `core.events.*` event classes (`IslandCreatedEvent`, `IslandDataUpdateEvent`, etc.). This is SkyblockAddon's **internal** plumbing, not a public API: `IslandEventBus.register(Bus)` only accepts a single handler implementation (it's how the mod wires its own internal Forge-event mirroring, not a multi-listener pub/sub system), and `IslandEventBus.fire(...)` is only ever called from within SkyblockAddon itself. Every `core.events.*` event you'd actually want to react to already has a corresponding public `Forge*Event` wrapper listed above — use those instead.

## Summary

- Want to **trigger** something a player could do from a menu? Post the matching `IslandEvents.$Action` on `MinecraftForge.EVENT_BUS` — but check what context it reads first (player position vs. item NBT vs. session data) so you supply a valid `ServerInterface`/item where needed.
- Want to **react** to something that happened (including from other players' menus)? Just `@SubscribeEvent` one of the `events.api.Forge*Event` classes — no session context needed.
- Want to **veto** an action before it happens? Listen to the `IslandEvents.$Action` itself at a priority before `IslandGuiEvents`, and call `setResult(Event.Result.DENY)`.
- Don't touch `core.events.IslandEventBus` directly — it's internal.
