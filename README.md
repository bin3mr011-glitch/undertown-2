# Undertown

![build](https://github.com/YOUR_USER/undertown/actions/workflows/build.yml/badge.svg)
![Minecraft 1.21.1](https://img.shields.io/badge/minecraft-1.21.1-green)
![Fabric](https://img.shields.io/badge/loader-Fabric-blue)
![License MIT](https://img.shields.io/badge/license-MIT-lightgrey)

A Fabric mod where **every village hides a forgotten second town underneath it**: winding tunnels, shops,
secrets, and quirky residents. No two Undertowns are alike, and helping their residents unlocks permanent
upgrades for the village above.

## Features
- **Generated per village** (new worlds and already-explored ones) from the world seed + village position.
- **Hidden entrance:** a spruce trapdoor set flush in the ground over a ladder shaft.
- **Unique layouts:** circular hub with a bell, 4-6 winding tunnels, biome-based palette (or deepslate),
  and a random subset of rooms: Market (always) plus 2-4 of Smith, Mushroom Farmer, Lamplighter, Librarian, Herbalist.
- **Secret chamber:** a tunnel that dead-ends in a plug matching the wall, hiding a loot chest and a note.
- **Residents:** named, invulnerable villagers with dialogue, quests and their own trade lists.

## Quests and village upgrades
| Resident    | Wants              | Upgrade                                       |
|-------------|--------------------|-----------------------------------------------|
| Smith       | 24 iron ingots     | Iron Watch: two iron golems guard the village |
| Farmer      | 16 bone meal       | Bountiful Harvest: crops grow faster          |
| Lamplighter | 12 glowstone dust  | Lamplit Streets: lanterns along village paths |
| Librarian   | 12 books           | Fair Prices: Hero of the Village discounts    |
| Herbalist   | 8 golden carrots   | Hospice: Regeneration inside the village      |

Restore every room in a village and the Mayor gives you 24 emeralds and a Totem of Undying.
Right-click a resident for their quest or shop; sneak + right-click for gossip.

## Install
Requires Minecraft 1.21.1, Fabric Loader 0.16+, and [Fabric API](https://modrinth.com/mod/fabric-api).
Download the jar from [Releases](../../releases) into your `mods` folder. Works server-side or single player.

## Build
```bash
gradle wrapper --gradle-version 8.8   # first time only; commit the generated wrapper files
./gradlew build                       # JDK 21; jar ends up in build/libs/
./gradlew runClient                   # dev client
```

## Dev commands (op)
- `/undertown locate`: coordinates of the nearest hatch
- `/undertown tp`: teleport to the nearest hub

## Where to tweak things
| What                          | Where                                            |
|-------------------------------|--------------------------------------------------|
| Quest items, counts, dialogue | `Role.java`                                      |
| Shop trades                   | `Role.stock()`                                   |
| Upgrade names/descriptions    | `Upgrade.java`                                   |
| Layout, depth, room sizes     | `UndertownGenerator.java`                        |
| Upgrade effects               | `QuestManager.applyNow()`, `UndertownMod.passiveUpgrades()` |

## Ideas / roadmap
- Villager rumors or a map that hints at the hatch
- Per-biome residents and more room types (brewery, arena, flooded grotto)
- Config file (rooms per village, quest costs) via a config library
- Data-driven quests and trades (JSON)
- Datagen for lang files

## Contributing
PRs welcome. Please test generation in a few biomes (`/undertown tp` helps) and make sure `./gradlew build` passes.

## License
MIT. See [LICENSE](LICENSE).
