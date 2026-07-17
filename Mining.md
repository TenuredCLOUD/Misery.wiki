# Mining

Mining can be enabled by utilizing the `CfgMisery_MiningData` missionConfig class. 

## Exclusions / Requirements

Each recipe in the configuration supports several distinct parameters to control item consumption, build times, custom functions, and XP rewards:

* `miningTime`: Time to mine ore
* `audio`: sound to play while mining ore
* `items[]`: Possible drops once completed `[item, count, chance]`
* `oreDepletionChance`: Chance used ore vein is depleted `0 - 100`

## IMPORTANT:

Each type is separated by **MODEL TYPE** Not classes, each entry into the data set is the model name without the `.p3d` extension, Misery automatically handles the model extension once the data is parsed.

---

## Example:

```cpp
class CfgMisery_MiningData {
    class MiningPool {
        class r2_boulder2 {
            miningTime = 25;
            audio = "misery_audio_sound_iron";
            items[] = {
                {"misery_ironOre", 1, 25},
                {"misery_goldOre", 1, 5},
                {"misery_ironPiece", 1, 25},
                {"misery_goldPiece", 1, 5},
                {"misery_coalOre", 1, 25},
                {"misery_malachite", 1, 1},
                {"misery_ruby", 1, 1},
                {"misery_sapphire", 1, 1},
                {"misery_amethyst", 1, 1},
                {"misery_diamond", 1, 1},
                {"misery_emerald", 1, 1},
            };
            oreDepletionChance = 50;
        };
        class r2_boulder1 {
            miningTime = 25;
            audio = "misery_audio_sound_iron";
            items[] = {
                {"misery_ironOre", 1, 25},
                {"misery_goldOre", 1, 5},
                {"misery_ironPiece", 1, 25},
                {"misery_goldPiece", 1, 5},
                {"misery_coalOre", 1, 25},
                {"misery_malachite", 1, 1},
                {"misery_ruby", 1, 1},
                {"misery_sapphire", 1, 1},
                {"misery_amethyst", 1, 1},
                {"misery_diamond", 1, 1},
                {"misery_emerald", 1, 1},
            };
            oreDepletionChance = 50;
        };
    };
};