# 💎 VirtualFilter v1.6 - Core Features & Logic

### 1. Collection Hierarchy (The Brain)
*   **Strict Priority:** The system follows a rigorous processing order: **ASF (AutoSell) > ISF (Storage) > ABF (AutoBlock/Ground)**. Items listed in AutoSell will never be accidentally stored in the ISF.
*   **mcMMO Protection:** The `FilterProcessor` is optimized to collect items during the `BlockDropItemEvent`. This ensures the plugin waits for mcMMO to generate extra mining/excavation bonuses before processing drops.

### 2. Item Safety (Zero Deletion Policy)
*   **Deletion Lock:** Within the `InventoryListener`, players **cannot** remove an InfinityStack (ISF) filter if it currently contains stored items. The player must withdraw all items before the filter can be deleted.
*   **Chest Guard System:** When breaking a container, if the player's inventory is full and no filter is active, items will **drop on the ground** instead of disappearing.
*   **Special Item Protection:** A safety check is active to ignore items with **Custom DisplayNames** (colored/renamed items). The system will not sell or store your "God Pickaxe" or "Crate Keys" by mistake.

### 3. Loot Protection (Anti-Theft)
*   **10-Second Ownership Rule:** Items generated from blocks or mobs are assigned an "owner." Other players are prevented from picking up these items for 10 seconds.
*   **Intentional Drops:** If a player drops an item using the 'Q' key (manual drop), the 10-second protection is ignored, allowing other players to collect it immediately.

### 4. ISF Intelligence (Virtual Storage)
*   **Smart Massive Withdraw:** The `withdrawMassive` logic first attempts to complete existing stacks in the player's inventory before occupying new empty slots.
*   **Auto-Merge:** When adding an item to a filter that already exists, the system automatically "vacuums" all matching items from the player's inventory into the virtual storage.

### 5. Interface & Commands (v1.6)
*   **Slot IDs:** All commands (`add`, `rem`, `isg`) now support Slot IDs (1 to 54) for easier management, especially for Bedrock/Console players.
*   **Automatic Reorganization (Shift):** When a filter is deleted (e.g., Slot 2), Slot 3 automatically becomes 2, Slot 4 becomes 3, and so on. No "holes" are left in the menu.
*   **Grouped Reports (vfcb):** Collection logs in chat are grouped (5-tick delay) to provide a clean summary without flooding the player's chat.

