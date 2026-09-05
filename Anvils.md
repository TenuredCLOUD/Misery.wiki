# Anvil Framework

The Anvil framework can be enabled by utilizing the `CfgMisery_AnvilData` missionConfig class. 

## Important

In order to use an anvil for crafting, you need to be near a forge that has fuel

> Note: When using an anvil with a hammer from IMS make sure you have it equipped! 

## Exclusions / Requirements

Each recipe in the configuration supports two distinct parameters to control item consumption & build times:

* `requiredItems[]`: The items required for the recipe, formatted as `{"Item", count}`. 
* `craftingTime`: The time in seconds required to process the recipe.

---

## Example:

```cpp
class CfgMisery_AnvilData {
    class misery_pickaxeHead {
        requiredItems[] = {{"misery_ironIngot", 2}};
        craftingTime = 15;
    };
};