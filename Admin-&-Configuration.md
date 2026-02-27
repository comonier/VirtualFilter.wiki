# Admin Documentation 🛠️

### Installation
1. Place `VirtualFilter.jar` in your `/plugins/` folder.
2. Restart the server to generate `config.yml` and `messages.yml`.
3. Configure your prices in `prices.yml` for the AutoSell feature.

### Permissions List
*   `virtualfilter.admin`: Access to `/vfreload` and unlocks all 54 slots.
*   `virtualfilter.isf.<number>`: Sets max slots for InfinityStack (e.g., `.27`).
*   `virtualfilter.asf.<number>`: Sets max slots for AutoSell.
*   `virtualfilter.abf.<number>`: Sets max slots for AutoBlock.
*   `virtualfilter.chestdebug`: Allows using `/vfcb` for collection reports.

### Configuration (`config.yml`)
You can adjust the loot protection timer, default player settings, and toggle mcMMO compatibility modes within the configuration file.

### 💎 mcMMO & Third-Party Integration
VirtualFilter v1.6 is designed to be fully compatible with **mcMMO** (Mining, Excavation, Herbalism) and other custom drop plugins.

**How it works:**
Unlike basic filters that collect items during the `BlockBreakEvent` (which cancels drops before they happen), VirtualFilter listens to the `BlockDropItemEvent`. This ensures:
*   **Double Drops:** The plugin waits for mcMMO to process the "Double Drop" or "Triple Drop" bonus.
*   **XP Consistency:** It does not interfere with the experience gain from broken blocks.
*   **Rare Loot:** Special treasures found via excavation or fishing are captured only after they are safely spawned in the world.

For more details on how mcMMO handles drops, visit the [mcMMO Wiki](https://github.com).

