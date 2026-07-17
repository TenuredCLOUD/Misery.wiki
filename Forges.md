# Forge Framework

The Forge framework can be enabled by utilizing the `CfgMisery_ForgeData` missionConfig class.

## Important

In order to use a Forge for crafting, it needs fuel to process items, the fuel needed for forges is coal 

## Exclusions / Requirements

Each recipe in the configuration supports two distinct parameters:

* `requiredItems[]`: The items required for the recipe, formatted as `{"Item", count}`
* `smeltTime`: The time in seconds required to process the recipe

---

## Example:

```cpp
class CfgMisery_ForgeData {
    class misery_ironIngot {
        requiredItems[] = {{"misery_ironOre", 4}};
        smeltTime = 15;
    };
    class misery_ironOre {
        requiredItems[] = {{"misery_ironPiece", 2}};
        smeltTime = 30;
    };
};