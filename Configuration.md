# Configuration

The mod configuration is stored in `config/dmcloot-common.toml`.

## `[General]`
* `modify_all` (Default: `true`)
  * If `true`, all applicable items receive random modifiers automatically. If `false`, items must be randomized explicitly via NBT.
* `global_strength_modifier` (Default: `0.2`, Range: `0.0` – Max Double)
  * Base strength multiplier applied to most modifiers (0.2 = 20%).
* `empty_affix_chance` (Default: `0.2`, Range: `0.0` – `1.0`)
  * Chance for a prefix or suffix slot to remain empty (evaluated separately for each slot).
* `dim_rarity_tooltip` (Default: `true`)
  * If `true`, dims the rarity text in the item tooltip.
* `enable_affixed_metal_crafting` (Default: `true`)
  * Enables or disables obtaining and crafting with Affixed Metal.
* `essence_burning_chance` (Default: `1.0`, Range: `0.0` – `1.0`)
  * Chance of obtaining Essence when burning items in a Nether Lava Pool.
* `affixed_metal_prefix_burning_chance` (Default: `0.5`, Range: `0.0` – `1.0`)
  * Chance of obtaining Prefixed Affixed Metal when burning items.
* `affixed_metal_suffix_burning_chance` (Default: `0.5`, Range: `0.0` – `1.0`)
  * Chance of obtaining Suffixed Affixed Metal when burning items.

## `[Rarity Weights]`
Controls the relative probability of each rarity tier:
* `0_common` (Default: `11`)
* `1_uncommon` (Default: `10`)
* `2_rare` (Default: `9`)
* `3_epic` (Default: `8`)
* `4_legendary` (Default: `7`)
* `5_mythic` (Default: `6`)

## `[Item Additions]`
Allows adding registry names of custom or modded items so that specific modifiers can be applied to them.

## `[Strength Multipliers]`
Individual strength multipliers for each modifier. The final value is multiplied by `global_strength_modifier`.

## `[Prefix Weights]` & `[Suffix Weights]`
Controls the relative selection weight of each individual Prefix and Suffix modifier.