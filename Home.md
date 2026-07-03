Sky Vaults Support is a SkyBlock addon for server-sided skyblock support. The mod is developed in inspiration to support simple multiplayer server for the modpack "Vaulthunterd 3rd Edition" by iskall85. However the mod may be used for other modpacks, as it offers server-sided skyblock support. Below are out-of the box supported modpacks for the mod, any not out of the box modpack also works fine. Requires some JSON configuration to be done by yourself.

## Who is this for?
This wiki is aimed at modpack maintainers/developers who:
- want to configure permissions for a (new) mod,
- want to understand why a given interaction is or isn't blocked,
- want to modify the mods configuration,
- want to run administrative operations,
- or work on SkyblockAddon's Java code directly.

For purely player-facing help (how do I make an island, how do I invite someone), see the [User Commands](Commands-‐-User) page.

## Out-of-the-box modpacks
The mod automatically detects which mods are found within your server and, based on this generates a configuration file for the permissions for that modpack. Currently certified and supported mod packs:

- "[Vault Hunters S3](https://legacy.curseforge.com/minecraft/modpacks/vault-hunters-1-18-2)" by Iskall85.
- "[Wold's Vaults](https://www.curseforge.com/minecraft/modpacks/wolds-vaults)" by the_iwolfking.
- A minimal configuration will be used if none of the above is found.

## Support
For support with the mod, the discord server can be joined via invite: [discord.gg/sxdyfVXADz](https://discord.gg/sxdyfVXADz).
Have you found bugs, issues, and/or errors that can be reported within this GitHub Repository under issues? When creating an issue, describe the events that made the error, issue or bug occur, and the version of the mod that you are using. Console log/error code that is given in the console and/or in-game.

## Architecture
- [Data & Storage](Configuration-‐-Data-&-Storage) — where and how all data is stored (config files, registries, per-island world data).
- [Permission System](Configuration-‐-Permission-System) — how groups and permissions fit together, how triggers work, and known pitfalls.
- [Void Protection & Biome Registry](Configuration-‐-Void-Protection-&-Biome-Registry) — how players are protected from the void and how the island biome system works.
- [Configuring GUIs via JSON](Configuration---Configuring-GUIs-Via-JSON) — the schema behind every `guis/*.json` menu file: items, fillers, actions, conditions, and dynamic/paginated content.

## Commands
- [Admin Commands](Commands-‐-Admin) — every `/island admin ...` subcommand.
- [User Commands](Commands-‐-User) — every player-facing `/island ...` command.

## Extending SkyblockAddon
- [Adding Support for a New Mod](Configuration-‐-Adding-Support-for-a-New-Mod) — the workflow for wiring up groups/permissions for a new mod.
- [Mixin Reference](Developer-‐-Mixin-Reference) — every mixin, its purpose, and why it exists.
- [Hooking a Custom Client GUI](Developer-GUI-‐-Custom-Client-GUI) — how another mod can replace SkyblockAddon's default GUI with its own screen.
- [Island Event System & Hooks](Developer-GUI-‐-Island-Event-System-&-Hooks) — how to trigger island actions (set spawn, kick a member, toggle a permission, ...) or react to them, without calling SkyblockAddon's internal functions directly.

## Troubleshooting
- [Reading PermCheck Debug Logs](Developer-‐-Reading-PermCheck-Debug-Logs) — how to read and interpret the permission system's debug output.

## Server Setup
Setting up a skyblock server with the mod is quite simple and done quickly. After downloading the server files, for the modpack you wish to use it with, and running the setup you need todo the below steps depending on the modpack. After the steps below you can simply bootup the server, and create the first island with `/island create`. We suggest creating the first island yourself to be used as your spawn location for new players. 

### Vault Hunters S3
1. Remove the mod Terralith from the mods folder
2. Add this mod into the mods folder
3. Change level-type from `default` to `the_vault:sky_vaults`
4. Make sure to remove the world instance if generated

### Wold's Vaults
1. Remove the mods Terralith, Tectonic, all of Yung'X mods (I.E. Yung's Ocean Temple... etc) from the mods folder
2. Add this mod to the mods folder
3. Change level-type from `default` to `the_vault:sky_vaults`
4. Make sure to remove the world instance if generated

### Generic
1. Remove any world generating mods from the mods folder
2. Add this mod to the mods folder
3. Add void world created from single player in the server folder