# Crafting description.ext format


`class CfgMisery_CraftingData {
    class misery_woodplank {
        requiredItems[] = {{"misery_electricHandsaw", 1, 0}, {"misery_woodenlog", 1, 1}}; // itemName, count, remove on craft
        craftingTime = 25;
        outputCount = 4;
        toBeReplaced[] = {"misery_electricHandsaw", 0.5, "misery_electricHandSaw_NoBattery"}; // itemName, chance replacement, itemToReplace   
        audio = "";
        outputXP = 5;
        requiredXP = 0;
    };
    class misery_woodenlog {
        requiredItems[] = {{"misery_woodplank", 2, 1}};
        craftingTime = 10;
        outputCount = 1;
        toBeReplaced[] = {};
        audio = "";
        outputXP = 10;
        requiredXP = 5;
    };
};
`

