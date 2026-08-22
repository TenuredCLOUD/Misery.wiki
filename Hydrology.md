# Hydrology (Water collection)

Hydrology can be enabled by utilizing the `CfgMisery_HydrologyData` missionConfig class. 

This data table allows wells, and water sources to be collected from. This **DOES NOT** include open water sources, like lakes, ponds, etc... Misery does not offer taking water from open water sources since it is very hard to distinguish from salt / fresh water sources.

## IMPORTANT:

Each entry is separated by **MODEL TYPE** Not classes, each entry into the data set is the model name without the `.p3d` extension, Misery automatically handles the model extension once the data is parsed.

## Exclusions / Requirements

Each entry in the configuration supports the following parameters:
* `source`: The source to fill from (uses **model** name rather than class!)
* `capacity`: The sources water capacity in liters 
    * `requiredItem`: The item required for filling
    * `waterAmount`: How many litres the container consumes from the water source
    * `fillingTime`: The time in seconds to fill item
    * `audio`: sound to play when filling containers

---

## Example:

```cpp
class CfgMisery_HydrologyData {
    class Sources {
        class watertank_01_f {
            capacity = 3785;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class watertank_02_f {
            capacity = 3785;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class watertank_03_f {
            capacity = 947;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class watertank_04_f {
            capacity = 947;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class barrelwater_f {
            capacity = 190;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class barrelwater_grey_f {
            capacity = 190;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class waterbarrel_f {
            capacity = 1325;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class watertank_f {
            capacity = 1893;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class pumpa {
            capacity = 37854;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class stonewell_01_f {
            capacity = 37854;
            zOffset = 1;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class concretewell_02_f {
            capacity = 37854;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class concretewell_01_f {
            capacity = 37854;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class misc_well_l_ep1 {
            capacity = 37854;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
        class misc_well_c_ep1 {
            capacity = 37854;
            class Recipes {
                class misery_waterBottle_Dirty {
                    requiredItem = "misery_waterBottle_Empty";
                    waterAmount = 0.5;
                    fillingTime = 5;
                    audio = "";
                };
                class misery_canteen_Dirty {
                    requiredItem = "misery_canteen_Empty";
                    waterAmount = 1;
                    fillingTime = 10;
                    audio = "";
                };
                class misery_waterJerryCan_Dirty {
                    requiredItem = "misery_waterJerryCan_Empty";
                    waterAmount = 20;
                    fillingTime = 30;
                    audio = "";
                };
            };
        };
    };
};
