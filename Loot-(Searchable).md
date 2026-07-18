# Loot Searchable objects

Searchable loot can be enabled by utilizing the `CfgMisery_SearchableObjects` missionConfig class.

## Exclusions / Requirements

Each entry can be fine tuned for immersive searching of world objects:

* `searchTime`: How long it takes in seconds to search the object
* `searchChance`: Overall chance for loot to be found
* `requiredTools[]`: Array of required tools to search object
* `audio`: sound to play while searching the object
* `weapons[]`: Array of possible weapons to be found
* `magazines[]`: Array of possible magazines to be found
* `items[]`: Array of possible items to be found
* `backpacks[]`: Array of possible backpacks to be found

## IMPORTANT:

Each entry is separated by **MODEL TYPE** Not classes, each entry into the data set is the model name without the `.p3d` extension, Misery automatically handles the model extension once the data is parsed.

---

## Example:

```cpp
class CfgMisery_SearchableObjects {
    class ObjectPool {
        class garbagecontainer_open_f {
            searchTime = 5;
            searchChance = 100;
            requiredTools[] = {};
            audio = "";
            weapons[] = {
                {"arifle_MX_F", 1, 15}
            };
            magazines[] = {
                {"30Rnd_65x39_caseless_mag", 2, 40}
            };
            items[] = {
                {"ACE_MRE_BeefStew", 1, 50}
            };
            backpacks[] = {
                {"B_AssaultPack_mcamo", 1, 15}
            };
        };
    };
};