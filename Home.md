# Chain Crafter

**Chain Crafter** is a [JEI](https://www.curseforge.com/minecraft/mc-mods/jei) addon that crafts the **missing sub-ingredients** of a recipe for you. When you look at a crafting recipe you can't fill yet, but everything needed to make its missing parts is already in your inventory, a **Craft Chain** button appears: one click crafts the whole chain of intermediate items and lays the recipe out in the crafting grid, ready for you to take the result.

## Versions

| Minecraft | Loader | Chain Crafter | Java | Branch |
|---|---|---|---|---|
| 1.20.1 | Minecraft Forge 47.4.23 | 0.0.0-beta.1 | 17 | `minecraft/1.20.1/forge-47.4.23/main` |
| 1.20.1 | Fabric Loader 0.16.14 | 0.0.0-beta.1 | 17 | `minecraft/1.20.1/fabric-0.16.14/main` |
| 1.21.1 | NeoForge 21.1.259 | 0.0.0-beta.8 | 21 | `minecraft/1.21.1/neoforge-21.1.259/main` |
| 1.21.1 | Minecraft Forge 52.1.21 | 0.0.0-beta.1 | 21 | `minecraft/1.21.1/forge-52.1.21/main` |
| 1.21.1 | Fabric Loader 0.19.5 | 0.0.0-beta.1 | 21 | `minecraft/1.21.1/fabric-0.19.5/main` |
| 26.1.2 | NeoForge 26.1.2.78 | 0.0.0-beta.1 | 25 | `minecraft/26.1.2/neoforge-26.1.2.78/main` |
| 26.1.2 | Fabric Loader 0.19.5 | 0.0.0-beta.1 | 25 | `minecraft/26.1.2/fabric-0.19.5/main` |
| 26.2 | NeoForge 26.2.0.57 | 0.0.0-beta.1 | 25 | `minecraft/26.2/neoforge-26.2.0.57/main` |
| 26.2 | Fabric Loader 0.19.5 | 0.0.0-beta.1 | 25 | `minecraft/26.2/fabric-0.19.5/main` |
| 26.3 | NeoForge 26.3.0.26-beta | 0.0.0-beta.1 | 25 | `minecraft/26.3/neoforge-26.3.0.26-beta/main` |
| 26.3 | Fabric Loader 0.19.5 | 0.0.0-beta.1 | 25 | `minecraft/26.3/fabric-0.19.5/main` |

There are separate builds for each Minecraft version and loader; the pages in this wiki apply to all of them.

## Installation

1. Install the right loader for your Minecraft version: NeoForge 21.1.259 or newer (1.21.1), NeoForge 26.1.2.78 or newer (26.1.2), NeoForge 26.2.0.57 or newer (26.2), NeoForge 26.3.0.26-beta or newer (26.3), Minecraft Forge 52.1.21 or newer (1.21.1), Fabric Loader 0.19.5 or newer (1.21.1, 26.1.2, 26.2, 26.3), Minecraft Forge 47.4.23 or newer (1.20.1), or Fabric Loader 0.16.14 or newer (1.20.1). Fabric also requires [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api). There are no Forge builds for 26.x.
2. Install **JEI** on the clients: 15.75 or newer for 1.20.1, 19.54 or newer for 1.21.1, 29.53 or newer for 26.1.2, 30.15 or newer for 26.2, 31.17 or newer for 26.3. Chain Crafter is a JEI addon and requires it.
3. Put the Chain Crafter JAR in the `mods` folder of the **server and every client**: the button lives in JEI on the client, but the crafting is done by the server.

## Pages

- [Craft Chain](Craft-Chain): when the button appears and exactly what it does.
- [Configuration](Configuration)

Source code: [codex-skd/chain-craftter](https://github.com/codex-skd/chain-craftter) · Bugs and suggestions: [issue tracker](https://github.com/codex-skd/chain-craftter/issues) · Downloads: [CurseForge](https://www.curseforge.com/minecraft/mc-mods/chain-crafter)

Chain Crafter is distributed under the **MIT License** ([`LICENSE`](https://github.com/codex-skd/chain-craftter/blob/HEAD/LICENSE)).

---

Chain Crafter is a JEI addon by Stalking Dragons, distributed under the MIT License.
