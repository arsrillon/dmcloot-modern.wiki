# Commands & Technical Details

## Commands

### `/dmclootRarityDistributions <iterations>`
* **Permission Level:** `4` (Server Operator / Admin)
* **Description:** Simulates item randomization on an Iron Sword for the specified number of iterations (`>= 1`) to test the current rarity weight distribution.
* **Output:** Results are printed to the server/client log (`latest.log`), sorted by count.

## NBT Tags
* `rpgloot.randomize` (Boolean):
  * Set to `true` on an unrolled item to trigger randomization (useful in loot tables or custom maps when `modify_all = false`).
  * Automatically set to `false` once the item has been processed to prevent re-rolling.
* `dmcloot.rarity` (String):
  * Stores the assigned rarity tier of the item.