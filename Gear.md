# Gear Attributes 

Gear Attributes & stats can be tweaked by utilizing the `CfgMisery_GearData` missionConfig class. 

The tweaks made can directly effect protection values was well as insulation factors, these tweaks are optional unless adding a compat to Misery for more clothing / equipment available to players, you can add more protective gear or tweak existing gear.

As of version `2.0.5`, Misery now uses ACE hearing as the hearing protection factor for gear, you can read more on the hearing protection framework here:

[ACE hearing framework](https://ace3.acemod.org/wiki/framework/hearing-framework) 

## Attributes

Each class in the configuration supports several parameters to control it's protection & insulation stats:

* `insulation`: The insulation factor of the clothing / equipment (higher values offer better protection from cold, but also make you overheat faster)
* `misery_protection_gasmask`: Is item a gasmask `0` Not a gasmask, `1` Item is a gasmask
* `misery_protection_scba`: Is item an SCBA `0` Not a SCBA, `1` Item is a SCBA
* `misery_protection_skinProtection`: Percentage of skin protection the class offers `0 - 1`
* `misery_protection_respiratoryProtection`: Percentage of respirator protection the class offers `0 - 1`
* `misery_protection_eyeProtection`: Percentage of eye protection the class offers `0 - 1` 

---

## Example:

```cpp
class CfgMisery_GearData {
    class GearValues {
        class U_B_CombatUniform_mcam {insulation = 15};
        class U_B_GhillieSuit {insulation = 25};
        class V_PlateCarrier1_rgr {insulation = 10};
        class H_HelmetB {insulation = 3};
        class H_Watchcap_blk {insulation = 5};
        class G_Balaclava_blk {insulation = 2};
        class G_AirPurifyingRespirator_01_F {
            insulation = 1;
            misery_protection_gasmask = 1;
            misery_protection_scba = 0;
            misery_protection_skinProtection = 0.25;
            misery_protection_respiratoryProtection = 1;
            misery_protection_eyeProtection = 1;
        };
    };
};