# Interaction Framework API (Water, Food, Tools, etc...)

The Interaction framework can be enabled by utilizing the `CfgMisery_InteractionData` missionConfig class. 

This data table automatically takes your inputs and makes ACE interactions for them inside the `ACE_Equipment` interaction sub menu.

## Exclusions / Requirements

Each interaction in the configuration supports several parameters to control what happens when interacting with an item:

* `category`: The category (sub-menu) you want the item to be listed under
* `delay`: The delay in seconds after using the item when you want status tweaks, or code to run
* `hunger`: The adjustment to hunger
* `thirst`: The adjustment to thirst
* `energyDeficit`: The adjustment to energy (SP only)
* `exposure`: The adjustment to core body temperature 
* `radiation`: The adjustment to current radiation level  
* `infection`: The adjustment to infection level
* `parasites`: The adjustment to parasite infection level
* `toxicity`: The adjustment to toxicity level 
* `psychosis`: The adjustment to psych 
* `maskBlocksUse`: Can the item be consumed with a mask on `0` Yes `1` No
* `requiresCanOpener`: Does the item require a can opener to use `0` No `1` Yes
* `removeOnUse`: Remove the item once used (if it's a magazine object it is deducted by one use)
* `replacement`: Replacement item to swap to once magazine item is depleted (Only used for magazine type items)
* `sound`: Sound to play on use
* `animation`: Animation or gesture to play on use
* `code`: Code to run after delay (if applicable)
* `feedback[]`: Feedback to give player on usage 

---

## Example:

```cpp
class CfgMisery_InteractionData {
    class misery_waterBottle_Purified { 
        category = "Drink"; 
        delay = 15;
        hunger = 0; 
        thirst = 0.25; 
        energyDeficit = 0;
        exposure = 0; 
        radiation = 0; 
        infection = 0; 
        parasites = 0; 
        toxicity = 0; 
        psychosis = 0; 
        maskBlocksUse = 1; 
        requiresCanOpener = 0;
        removeOnUse = 1; 
        replacement = "misery_waterBottle_Empty"; 
        sound = "z\misery\addons\audio\sounds\items\drink.ogg"; 
        animation = "misery_animations_drinkBottle";
        code = ""; 
        feedback[] = {};
    };
    class misery_coldpack { 
        category = "Thermal"; 
        delay = 0; 
        hunger = 0; 
        thirst = 0; 
        energyDeficit = 0; 
        exposure = 0; 
        radiation = 0; 
        infection = 0; 
        parasites = 0; 
        toxicity = 0; 
        psychosis = 0; 
        maskBlocksUse = 0; 
        requiresCanOpener = 0; 
        removeOnUse = 0; 
        sound = ""; 
        animation = "misery_animations_thermalPack";
        code = "[] call misery_temperature_fnc_coldPack"; 
        feedback[] = {};
    };
};