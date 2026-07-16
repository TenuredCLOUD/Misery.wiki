The Crafting framework can be enabled by utilizing the `CfgMisery_CraftingData` missionConfig class, it is recommended for scenario read-ability to build a separate .hpp file that is included into the scenario's `description.ext` separately to keep builds clean.

Example of Crafting config structure:

``hpp
class CfgMisery_CraftingData {
    class misery_woodplank { // Item to be crafted
        requiredItems[] = {{"misery_electricHandsaw", 1, 0}, {"misery_woodenlog", 1, 1}}; // Required items for recipe ["Item", count, removeOnCraft]
        craftingTime = 25; // Time to process recipe
        outputCount = 4; // How many crafted items are received on completion
        code = "if (['misery_electricHandsaw'] call misery_common_fnc_itemDecrement}"; // Code to execute on crafting completion
        audio = "misery_audio_sound_electricSaw"; // Optional audio class to play during crafting progression
        outputXP = 5; // XP rewarded to player on completion
        requiredXP = 0; // Required XP to craft current Item
    };
    class WBK_craftedAxe {
        requiredItems[] = {{"misery_stoneChunk", 4, 1}, {"misery_woodensticks", 2, 1}, {"ACE_rope3", 1, 1}};
        craftingTime = 30;
        outputCount = 1;
        code = "";
        audio = "";
        outputXP = 5;
        requiredXP = 0;
    };
};
``