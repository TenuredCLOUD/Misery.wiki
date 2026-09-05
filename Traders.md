# Traders Framework 

Traders can be enabled by utilizing the `CfgMisery_TradersData` missionConfig class. 

The Trading framework is driven by a stock based economy with a distance based algorithm, when players are far enough away from traders for certain amounts of time the traders will simulate trading with local entities on the map dynamically adjusting stock values which in return dynamically adjusts pricing of the items the traders are selling. The distance and timing can both be adjusted in the Traders CBA settings.

## Exclusions / Requirements

Traders :

* `displayname`: String of Shop entry for it's displayed name in trading GUI
* `className`: Classname of item or object you want to be sold
    * `category`: Category you want the item to be listed under
    * `price`: Initial price point of the item
    * `stock`: Initial stock of the item
    * `minCostFactor`: When stock is high, coefficient of initial cost to reflect it's price point
    * `maxCostFactor`: When stock is low, coefficient of initial cost to reflect it's price point
    * `action`: code to execute on client once purchase is made

> Note: Selling items does **NOT** run any `action` code, selling is limited to what is inside your inventory, if an item does not fit in your inventory, or isn't defined you cannot sell it.
---

## Example:

```cpp
class CfgMisery_TradersData {
    class Traders {
        class General {
            displayName = "General Trader";
            shopFunds = 500000000;
            class misery_gascartridge { category = "Items"; price = 3000; stock = 20; minCostFactor = 0.5; maxCostFactor = 2.0; };
            class misery_Woodaxe { category = "Items"; price = 1900; stock = 5; minCostFactor = 0.5; maxCostFactor = 2.0; };
            class misery_craftinghammer { category = "Items"; price = 1100; stock = 20; minCostFactor = 0.5; maxCostFactor = 2.0; };
            class ACE_SpareBarrel_Item { category = "Items"; price = 500; stock = 25; minCostFactor = 0.5; maxCostFactor = 2.0; };
        };
        class Fortifications {
            displayName = "Base Items";
            shopFunds = 5000000;
            class Wire { category = "Fortifications"; price = 500; stock = 50; minCostFactor = 0.5; maxCostFactor = 2.0; action = "[ACE_player, 'Wire'] call grad_fortifications_fnc_addFort"; };
            class Hedgehog { category = "Fortifications"; price = 1000; stock = 50; minCostFactor = 0.5; maxCostFactor = 2.0; action = "[ACE_player, 'Hedgehog'] call grad_fortifications_fnc_addFort"; };
        };
    };
};
