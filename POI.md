# POI Framework

POI's can be enabled by utilizing the `CfgMisery_POI` missionConfig class. 

## Exclusions / Requirements

Each data entry can be configured with the following options:

* `composition[]`: Composition to use for POI
* `position[]`: Position to spawn POI (must either be `0, 0, 0` or have coordinates of where you wish it to spawn)
* `nearShore`: POI can be near the shore `0 - No` `1 - Yes`
* `groundLoot`: POI has ground loot scattered around it's position `0 - No` `1 - Yes`
* `faction`: Faction to spawn at POI, Optional, inputs can be any of: `"SIDEWEST", "SIDEEAST", "SIDECIVILIAN", "SIDEIND"`
* `aiClass`: Unit class to spawn at POI
* `aiCountMax`: Maximum allowed units to spawn
* `aiCountMin`: Minimum allowed units to spawn 
* `aiSpawnDistance`: How far AI spawn from POI position
* `aiWeapPrimaryLoot[]`: Array of primary weapons that AI can have equipped
* `aiWeapSecondaryLoot[]`: Array of secondary weapons that AI can have equipped
* `aiWeapLauncherLoot[]`: Array of launchers that AI can have equipped
* `aiAmmo`: Maximum amount of ammo AI can have (selected randomly)
* `aiItemLoot[]`: Array of random loot items AI can have
* `aiNVGLoot[]`: Array of NVG equipment AI can have equipped
* `aiFacewearLoot[]`: Array of facewear AI can have equipped
* `aiHeadgearloot[]`: Array of headgear AI can have equipped
* `aiUniformLoot[]`: Array of uniforms AI can have equipped
* `aiVestLoot[]`: Array of vests AI can have equipped
* `aiBackpackLoot[]`: Array of backpacks AI can have equipped
* `crateWeaponLoot[]`: Array of weapons crates can have
* `crateWeaponMagLoot`: String of possible mag loot for weapons can be any of: `"BASIC", "ALL", "NONE"`
* `crateWeaponAttachmentLoot`: String of possible weapon attachments can be any of: `"BASIC", "ALL", "NONE"`
* `crateItemLoot[]`: Array of items crates can have
* `crateUniformLoot[]`: Array of uniforms crates can have
* `crateVestLoot[]`: Array of vests crates can have
* `crateBackpackLoot[]`: Array of backpacks crates can have
* `crateLootCount`: Amount of possible loot crates can have this is per loot array, backpacks, weapons, etc all use this for their counts
* `groundLootItems[]`: Array of items that can spawn on the ground
* `groundLootCount`: Possible amount of ground loot to spawn around the POI
* `aiAccuracy`: Accuracy of AI if spawned `0 - 1`
* `aiShake`: Shake of AI if spawned `0 - 1`
* `aiSpeed`: Speed of AI if spawned `0 - 1`
* `spawnChance`: Chance POI will be spawned `0 - 100`

---

## Examples:
```sqf
/*
* You can grab compositions easily by utilizing the grabComposition function
* Simply highlight your composition of placed objects in the 3DEN editor, and open the Debug console and run the following function:
*/

[] call misery_common_fnc_grabComposition

/*
* The highlighted objects will be readily available in your clipboard for you to paste into your POI's composition[] entry
*/

```

```cpp
class CfgMisery_POI {
    class Areas {
        class Campground_1 {
            composition[] = {
                "Land_TentA_F",{0, 0, 0},108.534,
                "Land_TentDome_F",{-4.21191, -1.57813, -0.0222492},112.616,
                "Land_CampingTable_F",{-2.33105, 4.05664, -0.0197315},195.46,
                "Land_FirePlace_F",{-3.59082, 1.25, -0.0213661},0,
                "Box_East_WpsLaunch_F",{-5.42188, 2.84375, -0.0594368},127.895
            };
            position[] = {0, 0, 0};
            nearShore = 0;
            groundLoot = 1;
            faction = "SIDEWEST";
            aiClass = "B_Survivor_F";
            aiCountMax = 3;
            aiCountMin = 1;
            aiSpawnDistance = 1;
            aiWeapPrimaryLoot[] = {"arifle_MX_F", "arifle_MXC_F"};
            aiWeapSecondaryLoot[] = {"hgun_P07_F", "hgun_Rook40_F"};
            aiWeapLauncherLoot[] = {"launch_NLAW_F"};
            aiAmmo = 5;
            aiItemLoot[] = {"FirstAidKit", "ItemMap", "ItemCompass"};
            aiNVGLoot[] = {"NVGoggles"};
            aiFacewearLoot[] = {"G_Spectacles", "G_Aviator"};
            aiHeadgearLoot[] = {"H_HelmetB", "H_Cap_red"};
            aiUniformLoot[] = {"U_B_CombatUniform_mcam", "U_B_CombatUniform_mcam_tshirt"};
            aiVestLoot[] = {"V_PlateCarrier1_rgr", "V_TacVest_khk"};
            aiBackpackLoot[] = {"B_AssaultPack_mcamo", "B_Kitbag_mcamo"};
            crateWeaponLoot[] = {"arifle_MX_F", "arifle_MXC_F"};
            crateWeaponMagLoot = "ALL";
            crateWeaponAttachmentLoot = "ALL";
            crateItemLoot[] = {"FirstAidKit", "ItemMap"};
            crateUniformLoot[] = {"U_B_CombatUniform_mcam"};
            crateVestLoot[] = {"V_PlateCarrier1_rgr"};
            crateBackpackLoot[] = {"B_AssaultPack_mcamo"};
            crateLootCount = 1;
            groundLootItems[] = {"FirstAidKit", "ItemMap"};
            groundLootCount = 3;
            aiAccuracy = 0.25;
            aiShake = 0.25;
            aiSpeed = 0.25;
            spawnChance = 100;
        };
        class HeliWreck_1 {
            composition[] = {
                "Land_Wreck_Heli_Attack_01_F",{0, 0, 0},84.0117,
                "Land_Wreck_Heli_Attack_01_F",{9.52539, -14.3691, -0.194555},0,
                "VirtualReammoBox_camonet_F",{-0.0400391, -5.44336, -0.0183716},0,
                "VirtualReammoBox_small_F",{4.58301, -10.752, -0.0737915},113.072
            };
            position[] = {0, 0, 0};
            nearShore = 0;
            groundLoot = 1;
            crateWeaponLoot[] = {"arifle_MX_F", "arifle_MXC_F"};
            crateWeaponMagLoot = "BASIC";
            crateWeaponAttachmentLoot = "BASIC";
            crateItemLoot[] = {"FirstAidKit", "ItemMap"};
            crateUniformLoot[] = {"U_B_CombatUniform_mcam"};
            crateVestLoot[] = {"V_PlateCarrier1_rgr"};
            crateBackpackLoot[] = {"B_AssaultPack_mcamo"};
            crateLootCount = 1;
            groundLootItems[] = {"FirstAidKit", "ItemMap"};
            groundLootCount = 5;
            spawnChance = 10;
        };
        class ShoreLoot_1 {
            composition[] = {
                "Land_RowBoat_V1_F",{0, 0, 0},97.9878
            };
            position[] = {0, 0, 0};
            nearShore = 1;
            groundLoot = 1;
            crateWeaponLoot[] = {"arifle_MX_F", "arifle_MXC_F"};
            crateWeaponMagLoot = "BASIC";
            crateWeaponAttachmentLoot = "BASIC";
            crateItemLoot[] = {"FirstAidKit", "ItemMap"};
            crateUniformLoot[] = {"U_B_CombatUniform_mcam"};
            crateVestLoot[] = {"V_PlateCarrier1_rgr"};
            crateBackpackLoot[] = {"B_AssaultPack_mcamo"};
            crateLootCount = 1;
            groundLootItems[] = {"FirstAidKit", "ItemMap"};
            groundLootCount = 3;
            spawnChance = 25;
        };
    };
};
