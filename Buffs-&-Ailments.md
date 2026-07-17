# Buffs & Ailments Framework

Buffs & Ailments can be enabled by utilizing the `CfgMisery_BuffsAilments` missionConfig class.

## Exclusions / Requirements

Each buff & ailment in the configuration supports several parameters that controls their layout:

* `name`: The buff or ailments name in the selection menu
* `image`: The .paa image to be used as an icon for the buff or ailment
* `description`: Description of buff or ailment when clicked on in the menu
* `showCondition`: Condition to show the buff or ailment
* `removeCondition`: Condition to remove the buff or ailment from being shown

---

## Example:

```cpp
class CfgMisery_BuffsAilments {
    class Buffs {
        class NearFire {
            name = "Near Fire";
            image = "z\misery\addons\icons\data\nearfire_ca.paa";
            description = "- When near a fire, you will be warmed from the cold, you can also utilize the fire for cooking, or boiling water to kill off micro-organisms...";
            showCondition = "private _isInflamed = (call misery_common_fnc_nearFire) select 1; _isInflamed"; 
            removeCondition = "private _isInflamed = (call misery_common_fnc_nearFire) select 1; !_isInflamed"; 
        };
    };
    class Ailments {
        class ParasiteInfection {
            name = "Parasite Infection";
            image = "z\misery\addons\icons\data\worm_ca.paa";
            description = "- You are infected with Parasites, You feel a gnawing hunger that is unsatiable, as well as unquenchable thirst...";
            showCondition = "player getVariable ['misery_survival_parasites', 0] > 0";
            removeCondition = "player getVariable ['misery_survival_parasites', 0] <= 0";
        };
    };
};
