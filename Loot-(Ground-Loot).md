# Loot (Ground Loot)

Ground Loot can be enabled by utilizing the `CfgMisery_LootData` missionConfig class. 

## Data entries

Each entry in the configuration supports parameters to control chances of items spawning, blacklists, etc...:

* `chance`: Overall chance of loot to spawn for each position `0 - 100`
* `uniformItemChance`: Overall chance of uniforms spawning `0 - 100`
* `vestsItemChance`: Overall chance of vests spawning `0 - 100`
* `BackpacksItemChance`: Overall chance of bags spawning `0 - 100`
* `buildingBlacklist[]`: Listed array of blacklisted buildings to never spawn loot in
* `itemsBlacklist[]`: Listed array of items to never spawn
* `weapons[]`: Listed array of civilian loot tiered weapons
* `weaponsM[]`: Listed array of military tiered weapons
* `itemsMisc[]`: Listed array of civilian tiered items
* `itemsMiscM[]`: Listed array of Military tiered items
* `itemsFood[]`: Listed array of civilian tiered food
* `itemsFoodM[]`: Listed array of Military tiered food
* `itemsMedical[]`: Listed array of civilian tiered medical items
* `itemsMedicalM[]`: Listed array of Military tiered medical items
* `uniforms[]`: Listed array of civilian tiered uniforms
* `uniformsM[]`: Listed array of military tiered uniforms
* `vests[]`: Listed array of civilian tiered vests
* `vestsM[]`: Listed array of military tiered vests
* `backpacks[]`: Listed array of civilian tiered backpacks
* `backpacksM[]`: Listed array of military tiered backpacks
* `headgear[]`: Listed array of civilian tiered headgear
* `headgearM[]`: Listed array of military tiered headgear
* `goggles[]`: Listed array of civilian tiered facewear
* `gogglesM[]`: Listed array of military tiered facewear
* `grenades[]`: Listed array of grenades
* `explosives[]`: Listed array of explosives
* `special[]`: Listed array of special items 

---

## Example:

```cpp
class CfgMisery_LootData {
    class LootPool {
        BackpacksItemChance = 75;
        buildingBlacklist[] = {"Land_Shed_M01","Land_Shed_M01_EP1","Land_Shed_M03","Land_Shed_W01","Land_Shed_W02","Land_Shed_W03","Land_Shed_W03_EP1","Land_Misc_WaterStation","Land_Shed_11_F","Land_Shed_13_F","Land_Shed_12_F","Land_Shed_14_F","Land_Shed_10_F","Land_Shed_09_F","Land_Shed_07_F","Land_Shed_05_F","Land_Shed_02_F","Land_Shed_03_F","Land_Shed_01_F","Land_Shed_04_F","Land_Shed_wooden","Land_bouda_plech_open","Land_Bouda2_vnitrek","Land_KBud","Land_Hut06","Land_Kulna","Land_Hut02","Land_Hut01","Land_Hut04"};
        chance = 25;
        explosives[] = {"IEDUrbanSmall_Remote_Mag"};
        goggles[] = {"G_Aviator"};
        gogglesM[] = {"G_Balaclava_blk"};
        grenades[] = {"HandGrenade"};
        headgear[] = {"H_Hat_tan"};
        headgearM[] = {"H_HelmetB_camo"};
        itemsFood[] = {"ACE_MRE_BeefStew","misery_waterBottle_Purified"};
        itemsFoodM[] = {"ACE_MRE_BeefStew","misery_waterBottle_Purified"};
        itemsMedical[] = {"misery_antibioticpill","misery_painpill","misery_sleeppill","misery_randommedication","ACE_fieldDressing","ACE_splint","ACE_elasticBandage"};
        itemsMedicalM[] = {"misery_antibiotic","misery_antiparasitic","misery_caffetin","misery_pain","misery_Clozapine","misery_ThrombomodulinStimpack","misery_glucose","misery_electrolyte","ACE_morphine","ACE_epinephrine","ACE_bloodIV_500","ACE_surgicalKit"};
        itemsMisc[] = {"misery_Ducttape"};
        itemsMiscM[] = {"misery_Ducttape"};
        backpacks[] = {"B_AssaultPack_mcamo"};
        backpacksM[] = {"B_AssaultPack_mcamo"};
        special[] = {};
        uniformItemChance = 75;
        uniforms[] = {"U_B_CombatUniform_mcam"};
        uniformsM[] = {"U_B_CombatUniform_mcam"};
        vests[] = {"v_chestrig_oli"};
        vestsItemChance = 75;
        vestsM[] = {"v_chestrig_oli"};
        weapons[] = {"arifle_MX_F"};
        weaponsM[] = {"arifle_MX_F"};
    };
};