# Cooking Framework

The Cooking framework can be enabled by utilizing the `CfgMisery_CookingData` missionConfig class.

## Exclusions / Requirements

Each recipe in the configuration supports several distinct parameters to control item consumption, build times, custom functions, and XP rewards:

* `requiredItems[]`: The items required for the recipe, formatted as `{"Item", count, removeOnCraft}`. Use `1` to consume the item, or `0` to keep it (like tools).
* `cookingTime`: The time in seconds required to process the recipe.
* `outputCount`: How many crafted items are received on completion.
* `code`: Custom SQF code to execute on crafting completion. Leave empty (`""`) if not needed.
* `audio`: Optional sound effect classname to play during progression.
* `outputXP`: XP rewarded to the player upon successful craft.
* `requiredXP`: Minimum XP required to craft the current item.
* `cookingMethod`: String for how item is cooked

---

## Example:

```cpp
class CfgMisery_CookingData {
    class misery_cookedFish {
        requiredItems[] = {{"misery_rawFish", 1, 1}}; 
        cookingTime = 30;               
        outputCount = 1;              
        code = "";          
        audio = "misery_audio_sound_meatRoasted";       
        outputXP = 5;                  
        requiredXP = 0;                
        cookingMethod = "Cooking";        
    };
    class misery_coffeeBrewed {
        requiredItems[] = {{"misery_coffeeMug", 1, 1}, {"misery_coffeeGrounds", 1, 0}, {"misery_waterBottle_Purified", 1, 0}, {"misery_tinContainer", 1, 0}}; 
        cookingTime = 30;              
        outputCount = 1;               
        code = "['misery_waterBottle_Purified', 'misery_waterBottle_Empty'] call misery_common_fnc_itemDecrement; ['misery_coffeeGrounds'] call misery_common_fnc_itemDecrement;";          
        audio = "misery_audio_sound_WaterBoiling";        
        outputXP = 5;                  
        requiredXP = 5;                
        cookingMethod = "Boiling";        
    };
    class misery_waterBottle_Clean {
        requiredItems[] = {{"misery_waterBottle_Dirty", 1, 1}, {"misery_tinContainer", 1, 0}};
        cookingTime = 30;               
        outputCount = 1;               
        code = "";           
        audio = "misery_audio_sound_WaterBoiling";        
        outputXP = 5;                  
        requiredXP = 0;                
        cookingMethod = "Boiling";        
    };
};