# Hydrology (Water collection)

Hydrology can be enabled by utilizing the `CfgMisery_HydrologyData` missionConfig class. 

This data table allows wells, and water sources to be collected from. This **DOES NOT** include open water sources, like lakes, ponds, etc... Misery does not offer taking water from open water sources since it is very hard to distinguish from salt / fresh water sources.

## Exclusions / Requirements

Each recipe in the configuration supports two parameters:

* `requiredItem`: The item required for filling
* `fillingTime`: The time in seconds to fill item

---

## Example:

```cpp
class CfgMisery_HydrologyData {
    class misery_waterBottle_Dirty {
        requiredItem = "misery_waterBottle_Empty";
        fillingTime = 7;
    };
};