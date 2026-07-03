An overview of every mixin in SkyblockAddon: which class/method it targets, which trigger it fires, and why it was needed (instead of the generic `onRightClickBlock` route).

All mixins live in `yorickbm.skyblockaddon.mixins` and are registered **server-side only** (see the `"server": [...]` list in every `*.mixin.json` file) — there is currently no client-side mixin at all.

## ⚠️ Important: SRG names with `remap = false`

Every mixin below uses `@Mixin(value = ..., remap = false)`. That means Mixin does **not** automatically translate the value of `method = "..."` into the internal (SRG) name. For methods that are the mod's **own** method (like `onBlockClick` or `onClick`), just use the readable name. But for methods that **override a vanilla Minecraft method**, you must use the raw SRG name, because that's how the method is actually named in the compiled/obfuscated mod jar.

We got this wrong once: `VaultPortalMixinConfig` used `method = "entityInside"` (the readable name) while the actual override in the shipped `the_vault` jar is compiled as `m_7892_`. Because the mixin config has `"required": false`, the injection failed **silently** — no crash, no obvious error, just a permission that never fired. So when in doubt, verify with `javap -p <TargetBlockClass>` what name the override actually has in the shipped mod jar.

## Overview

| Mixin | Target class | Method (SRG if an override) | Trigger | Why a mixin was needed |
|---|---|---|---|---|
| `VaultPortalMixinConfig` | `iskallia.vault.block.VaultPortalBlock` | `m_7892_` (`entityInside`) | `onEnterPortal` | Vault portal entry happens via entity collision, not a click — the generic `onRightClickBlock` doesn't catch this. Also pushes the player back every tick instead of only blocking after a dimension change. |
| `NetherPortalMixinConfig` | `net.minecraft.world.level.block.NetherPortalBlock` | `m_7892_` (`entityInside`) | `onEnterPortal` (shared with VaultPortalMixinConfig) | Same reason as above, now for vanilla nether portals. Uses `verifyEntity()` from the Overworld side and `verifyNetherEntity()` from the Nether side (which scales the position ×8 back to Overworld coordinates to find the right island). |
| `VaultTreasurePedestalMixinConfig` | `iskallia.vault.block.TreasurePedestalBlock` | `m_6227_` (`use`) | `onRightClickBlock` | Already scoped to one specific block (could in principle be generic, but made explicit for consistency with the other Vault mixins). |
| `VaultAltarTileEntityMixin` | `iskallia.vault.block.entity.VaultAltarTileEntity` | `onAltarPowered` (own method, not an override) | — (not a permission trigger, see below) | Debounces a redstone-triggered crafting exploit — see "Non-permission mixins" below. |
| `EasyVillagersBlockMixinConfig` | `de.maxhenkel.easyvillagers.events.BlockEvents` | `onBlockClick` (own method, not an override) | `onEVBlockInteract` | Easy Villagers itself listens to the **global** `PlayerInteractEvent.RightClickBlock`, so injecting here fires for essentially every block in principle. Includes a namespace guard (`ForgeRegistries.BLOCKS.getKey(...).getNamespace().equals("easy_villagers")`) to restrict it to actual Easy Villagers blocks. |
| `EasyVillagersPickupMixinConfig` | `de.maxhenkel.easyvillagers.net.MessagePickUpVillager` | `executeServerSide` (own method) | `onPickupVillager` | Already correctly scoped: only fires when the specific "pickup villager" network packet arrives. |
| `EasyPiglinsBlockMixinConfig` | `de.maxhenkel.easypiglins.blocks.BartererBlock` | `m_6227_` (`use`) | `onEPBlockInteract` | Already correctly scoped to one specific block. |
| `EasyPiglinsPickupMixinConfig` | `de.maxhenkel.easypiglins.events.PiglinEvents` | `onClick` (own method) | `onPickupPiglin` | Targets a global entity-interact listener, but the method itself already checks `instanceof Piglin` before doing anything — no extra guard needed. |
| `BuildingGadgetsMixinConfig` | 4 Gadget item classes (`GadgetBuilding`, `GadgetDestruction`, `GadgetExchanger`, `GadgetCopyPaste`) | `m_7203_` (`use` on Item) | `onPlaceBlock`/`onBreakBlock` | Item-based interaction, not a block — has to be injected on the item classes themselves. |
| `BuildscapePillarMixinConfig` | `com.kingodogo.buildscape.block.PillarBlock` | `m_6227_` (`use`) | `onRightClickBlock` | Already correctly scoped to one block. |
| `QuarkBlockPlaceMixinConfig` | `vazkii.quark.content.tweaks.module.ReacharoundPlacingModule` | `getPlayerReacharoundTarget` (own method) | `onPlaceBlock` | Specific Quark-module hook, not a vanilla override. |
| `QuarkGlassFrameMixinConfig` | `vazkii.quark.content.building.entity.GlassItemFrame` | `m_6096_` | `onRightClickBlock` | Item-frame variant with its own interaction logic. |
| `QuarkPickarangMixinConfig` | `vazkii.quark.content.tools.item.PickarangItem` | `m_7203_` (`use` on Item) | — | Item-based, similar to Building Gadgets. |
| `QuarkScreenMixinConfig` | — | — | — | Purely a client-side rendering mixin, no permission check. |
| `ElevatoridMixinConfig` | `xyz.vsngamer.elevatorid.network.TeleportHandler` | `handle` (own method) | — | Network packet handler, not a block override. |

## Non-permission mixins: hardening against a mod's own bugs

Every mixin above exists to plug into (or gate) a permission check. `VaultAltarTileEntityMixin` is a different category entirely: it doesn't check permissions at all — it defends against a timing bug in `the_vault` itself.

**The bug:** `VaultAltarTileEntity#onAltarPowered()` has no re-check of whether the redstone signal that triggered it is actually still present — the moment it's called even once, it unconditionally commits to crafting (starts a countdown in `tick()` that completes on its own, with zero further dependency on redstone state). Under a specific circumstance — a denied button press that nonetheless produces a genuine, single-tick server-side signal too brief to visibly render on redstone dust — that's enough to permanently trigger crafting, even though the interaction that caused it was correctly `BLOCKED` per [Reading PermCheck Debug Logs](Developer-‐-Reading-PermCheck-Debug-Logs).

**The fix:** debounce. The mixin injects at `@At("HEAD")` on `onAltarPowered()`, cancels the very first call, and defers it by 2 ticks. If `level.hasNeighborSignal(pos)` is still true by then, it re-invokes the original method (via a `@Unique` guard flag to avoid infinite re-entry); if the signal already vanished, it's treated as spurious and ignored. A real, sustained button/lever press (which stays powered for ~20 ticks) is unaffected — only a signal that disappears again within ~2 ticks gets filtered out.

If you ever need to harden against a similar "a mod's own internal logic doesn't validate that a signal/state is still genuinely valid before committing to an action" issue, this is the pattern: inject at `HEAD`, cancel, and re-verify after a short, deliberate delay rather than trying to solve it synchronously in the original call.

## When do you NOT need a mixin?

All of the Create, Copycats, Chestmonster, and most other mod integrations need **zero mixins**, even for complex GUIs (storage networks, machines, train assembly). That's because they all work through a normal `Block#use()` override, which the generic `PermissionEvents.onRightClickBlock` listener (which listens for every block from every mod) already catches. Verify this with `javap -p <BlockClass>` — do you see a `m_6227_`/`use(...)` override that ultimately traces back to the vanilla `Block` class? Then a normal permission entry is all you need, as described in [Adding Support for a New Mod](Configuration-‐-Adding-Support-for-a-New-Mod).

## Client/server desync on denied interactions

Because SkyblockAddon is a server-only mod, the client knows nothing about the permission system. On a normal block right-click, the client already calls `Block#use()` locally for immediate visual feedback (animation, sound, GUI opening) *before* the server has had a chance to decide anything. If the server denies it, `PermissionEvents.denyEvent(...)` corrects this by always, on a denied `RightClickBlock`:
1. re-sending the BlockEntity's update packet to the player (corrects any locally "predicted" inventory changes), and
2. force-closing the player's menu (`closeContainer()`, in case the client already opened a screen).

This is generic for any denied `RightClickBlock` interaction, regardless of mod — you don't need to re-implement this for every new mod integration.
