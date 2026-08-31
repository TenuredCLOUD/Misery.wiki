# Crafting Framework

The Crafting framework can be enabled by utilizing the `CfgMisery_CraftingData` missionConfig class. 

**NOTE:** When crafting a recipe make sure all required items are _**inside**_ your inventory, even if you require a hammer from IMS or similar the recipe's items must be present in your inventory to craft! 

## Exclusions / Requirements

Each recipe in the configuration supports several distinct parameters to control item consumption, build times, custom functions, and XP rewards:

* `requiredItems[]`: The items required for the recipe, formatted as `{"Item", count, removeOnCraft}`. Use `1` to consume the item, or `0` to keep it (like tools).
* `craftingTime`: The time in seconds required to process the recipe.
* `outputCount`: How many crafted items are received on completion.
* `code`: Custom SQF code to execute on crafting completion. Leave empty (`""`) if not needed.
* `audio`: Optional sound effect classname to play during progression.
* `outputXP`: XP rewarded to the player upon successful craft.
* `requiredXP`: Minimum XP required to craft the current item.

---

## Example:

```cpp
class CfgMisery_CraftingData {
    // Simple Item-Based Recipe (No custom code)
    class WBK_craftedAxe {
        requiredItems[] = {{"misery_stoneChunk", 4, 1}, {"misery_woodensticks", 2, 1}, {"ACE_rope3", 1, 1}};
        craftingTime = 30; 
        outputCount = 1;
        code = "";
        audio = "";
        outputXP = 5;
        requiredXP = 0;
    };

    // Advanced Recipe (Uses code block)
    class misery_woodplank {
        requiredItems[] = {{"misery_electricHandsaw", 1, 0}, {"misery_woodenlog", 1, 1}}; 
        craftingTime = 25;
        outputCount = 4;
        code = "['misery_electricHandsaw', 'misery_electricHandSaw_NoBattery'] call misery_common_fnc_itemDecrement";
        audio = "misery_audio_sound_electricSaw";
        outputXP = 5;
        requiredXP = 0;
    };
};