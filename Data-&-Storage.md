Dit document beschrijft waar SkyblockAddon zijn bestanden bewaart, en het onderscheid tussen **defaults die uit de mod-jar komen** en **runtime-data die op de server leeft**.

## Locatie

Alles staat onder de standaard Forge config-map:

```
config/
├── skyblockaddon/
│   ├── language.json
│   ├── void_protection.json
│   ├── registries/
│   │   ├── permissions/          <- per mod één JSON-bestand (create.json, the_vault.json, ...)
│   │   ├── groups/                <- per mod één JSON-bestand
│   │   └── BiomeRegistry.json
│   └── guis/                      <- alle GUI-layouts (permissions.json, members.json, overview.json, ...)
├── language.json                  <- top-level taalbestand
└── void_protection.json           <- top-level kopie, zie hieronder
```

> Er bestaan bewust twee paden voor sommige bestanden (bv. `config/void_protection.json` én `config/skyblockaddon/void_protection.json`). Het top-level bestand is wat `ResourceManager` als eerste aanmaakt/uitpakt; het bestand onder `skyblockaddon/` is waar de bijbehorende config-klasse 'm vervolgens vanaf leest. Bewerk het bestand onder `skyblockaddon/` als je iets wilt aanpassen.

## "Generate if missing"-principe

Vrijwel alle bestanden hierboven worden beheerd door `ResourceManager.generateFile(...)`. Het patroon is steeds hetzelfde:

1. Bestaat het doelbestand op disk al? → **niets doen**, jouw aanpassingen blijven staan.
2. Bestaat het nog niet? → kopieer de default versie die in de mod-jar zit (`assets/skyblockaddon/...`) naar disk.

Dit betekent:
- Een handmatige aanpassing aan bijvoorbeeld `registries/permissions/create.json` overleeft een server-restart en een mod-update, zolang het bestand blijft bestaan.
- Als een nieuwe mod-versie een **nieuw** bestand toevoegt (bijvoorbeeld `registries/permissions/nieuwemod.json`), wordt dat gewoon aangemaakt zonder de rest te raken.
- Wil je een bestand terug naar de default van de mod? Verwijder het bestand van disk en herstart (of run `/island admin reload`, zie [Admin Commands](Admin-Commands)).

Voor hele mappen (`registries/permissions/`, `registries/groups/`) gebeurt hetzelfde maar dan per bestand in die map, via `extractResourceDirectory(...)`.

## Wat waar staat

| Bestand / map | Inhoud | Zie ook |
|---|---|---|
| `registries/permissions/<mod>.json` | Welke permissies een mod heeft, met triggers en block/item/entity-matching | [Permission System](Permission-System) |
| `registries/groups/<mod>.json` | Herbruikbare block/item/entity-groepen waar permissies naar kunnen verwijzen (`#groepnaam`) | [Permission System](Permission-System) |
| `registries/BiomeRegistry.json` | Biome → icoon-mapping voor het biome-keuzemenu | [Void Protection & Biome Registry](Void-Protection-Biome-Registry) |
| `void_protection.json` | Welke entity-types beschermd worden tegen out-of-world-schade | [Void Protection & Biome Registry](Void-Protection-Biome-Registry) |
| `guis/*.json` | Layout van elk menu (items, slots, fillers, click-acties) | [Hooking a Custom Client GUI](Hooking-A-Custom-Client-GUI) |
| `language.json` | Vertaalstrings die met `SkyBlockAddonLanguage.getLocalizedString(...)` worden opgehaald | — |
| `structures/island.nbt` | De NBT-structuur die geplaatst wordt bij `/island create` | [User Commands](User-Commands) |

## Runtime data (niet uit de mod-jar)

Naast de config-bestanden hierboven houdt SkyblockAddon ook levende server-state bij (eilanden, leden, groepen). Dit wordt beheerd door de registries in `core/registries/` (`IslandRegistry`, `MemberRegistry`, `GroupsRegistry`, `GroupMemberRegistry`) en is **niet** hetzelfde als de config-bestanden hierboven: die laatste zijn statische *definities* (welke permissies/groepen bestaan), terwijl deze runtime-registries bijhouden wélke speler bij welk eiland/welke groep hoort en wat er per groep is *aangevinkt*. Deze data leeft in de wereld-save van de server, niet in `config/`.

## `/island admin reload`

Herlaadt op verzoek:
- alle `registries/permissions/*.json` en `registries/groups/*.json` opnieuw in het geheugen,
- alle `guis/*.json`-bestanden.

Zie [Admin Commands](Admin-Commands) voor het volledige commando.
