SkyblockAddon renders all of its menus server-side through its own JSON-driven GUI framework (`yorickbm.guilibrary`), which populates a normal Minecraft inventory screen based on a `guis/*.json` file. Another mod can hook into this and show its own screen instead of the default SkyblockAddon menu, without modifying SkyblockAddon's source.

## The hook point: `OpenMenuEvent`

```java
package yorickbm.guilibrary.events;

@Cancelable
public class OpenMenuEvent extends net.minecraftforge.eventbus.api.Event {
    public MenuProviderInterface getProvider();
    public ServerPlayer getTarget();
    public List<TextComponent> getTitle();
    public void setTitle(List<TextComponent> title);
    public CompoundTag getData();
}
```

This event is **`@Cancelable`** and is posted on `MinecraftForge.EVENT_BUS` right before SkyblockAddon opens its own screen. The default handler (`DefaultEventHandler.openGui`) does literally this:

```java
public void openGui(OpenMenuEvent event) {
    if (event.isCanceled()) return;   // <-- your chance to take over
    ...
    event.getTarget().openMenu(event.getProvider());
    ...
}
```

In other words: if your mod **cancels** this event before `DefaultEventHandler` processes it, SkyblockAddon doesn't open its own menu at all. From that point you're free to open something yourself for `event.getTarget()` (the `ServerPlayer` the menu was meant for).

## Basic setup

```java
@Mod.EventBusSubscriber
public class MyGuiOverride {

    @SubscribeEvent(priority = EventPriority.HIGH)
    public static void onOpenMenu(OpenMenuEvent event) {
        if (!isMenuIWantToOverride(event)) return;

        event.setCanceled(true);

        ServerPlayer player = event.getTarget();
        NetworkHooks.openScreen(player, myOwnMenuProvider, buf -> { /* extra data */ });
    }

    private static boolean isMenuIWantToOverride(OpenMenuEvent event) {
        // see below - there's no direct getKey()
        ...
    }
}
```

Use `EventPriority.HIGH` (or higher) so your listener runs before `DefaultEventHandler` (which runs at normal priority).

## Limitation: no direct "which menu is this" getter

`OpenMenuEvent` has no public `getKey()`. The constructor does take a `String` key (the GUI key, like `"permissions"` or `"skyblockaddon:overview"`) and uses it to look up the corresponding `GUIType`, but that key itself isn't exposed on the event. To figure out which menu is being opened, filter on:

- **`event.getData()`** — a `CompoundTag` with contextual data. The shipped `guis/permissions.json`, for example, has a `category_id` field per item; similar custom data may flow through here depending on the menu.
- **`event.getTitle()`** — the raw title components. Less robust (depends on translation strings), but usable as a fallback.
- **`event.getProvider()`** → `getContainer()` — gives you the underlying `ServerInterface`, which may expose more contextual info depending on the menu.

There is no ready-made, stable "menu ID" API — be explicit about that in your own mod's documentation, and re-test your filter logic after every SkyblockAddon update.

## What if you only want to tweak the appearance (no custom screen)?

If you don't need a fully custom `Screen`/`AbstractContainerMenu`, but just want to change the title, you can leave `OpenMenuEvent` **uncancelled** and instead call `event.setTitle(...)` — `DefaultEventHandler.dynamicTitle` and `DefaultEventHandler.openGui` read the (possibly modified) title only after this event has been posted.

## Other guilibrary events (for deeper integrations)

| Event | When |
|---|---|
| `ItemOpenMenuEvent` (extends `GuiClickItemEvent`) | An item in a SkyblockAddon menu with `"onClick": "yorickbm.guilibrary.events.ItemOpenMenuEvent"` is clicked — this is what eventually triggers a new `OpenMenuEvent`. |
| `GuiClickItemEvent` | A generic click on an item in a guilibrary menu. |
| `ItemCloseMenuEvent` | A menu is closed via a "close" action item. |
| `ItemNextPageEvent` / `ItemPreviousPageEvent` | Pagination within a menu. |
| `GuiDrawItemEvent` / `GuiDrawFillerEvent` | Fired right before an item/filler is rendered — a chance to tweak its appearance on the fly without touching the underlying JSON file. |

## Summary

1. Listen for `OpenMenuEvent` with `EventPriority.HIGH` or higher.
2. Filter on `event.getData()` (or `getTitle()` as a fallback) to determine whether this is "your" menu.
3. Cancel the event.
4. Open your own screen for `event.getTarget()`.

This requires no changes to SkyblockAddon itself — it's a normal Forge mod-to-mod integration via the event bus.
