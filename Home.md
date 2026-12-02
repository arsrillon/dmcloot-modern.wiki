# DMCLoot Modern

**DMCLoot Modern** is an unofficial port of the **DMCLoot** mod (originally created by `shiroroku` / `Elise`) to **Minecraft 1.20.1 (Forge)**.

The mod adds RPG-style prefixes, suffixes, and rarity tiers to weapons, tools, and armor using NBT data.

## Project Information
* **Minecraft Version:** 1.20.1
* **Mod Loader:** Forge (47.1 – 47.4+)
* **Mod ID:** `dmcloot`
* **License:** MIT License
* **Original Mod:** [DMCLoot on CurseForge](https://www.curseforge.com/minecraft/mc-mods/dmcloot)

## Key Port Improvements (1.20.1)
* **Fixed Auto-Randomizer Bug (`ItemModifierAutoRandomizer`):** Non-modifiable items (blocks, resources, etc.) no longer receive empty NBT tags when processed, preserving their normal stacking behavior.
* **Re-roll Prevention:** Properly applies the `rpgloot.randomize=false` flag after rolling modifiers to prevent items from re-rolling when dropped or picked up.