# Mechanics & Rarities

## How Modifiers Are Applied
By default (`modify_all = true`), any applicable item (weapons, tools, armor, or custom items added via config) automatically receives a rarity tier and random affixes (up to one **Prefix** and one **Suffix**).

* Each affix slot has a configurable chance to remain empty (`empty_affix_chance`, default `0.2` / 20%).
* If `modify_all` is set to `false`, items will only be randomized if triggered via NBT (`rpgloot.randomize`).

## Rarities
When an item is randomized, it is assigned one of six rarity tiers based on configured weights. Higher rarities scale the effectiveness of the item's modifiers.

| Rarity | Default Weight |
| :--- | :--- |
| **Common** | 11 |
| **Uncommon** | 10 |
| **Rare** | 9 |
| **Epic** | 8 |
| **Legendary** | 7 |
| **Mythic** | 6 |

*(Weights can be adjusted or set to `0` to disable specific rarities in the configuration file.)*

## Essence & Affixed Metal
Items can be burned in a **Nether Lava Pool** to obtain crafting materials used for modifying gear:
* **Essence:** Obtained by burning items in a Nether Lava Pool (default chance: `1.0` / 100%).
* **Prefixed / Suffixed Affixed Metal:** Obtained by burning items (default chance: `0.5` / 50% each). Can be disabled via `enable_affixed_metal_crafting`.