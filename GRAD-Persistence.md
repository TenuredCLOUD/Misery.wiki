As of version `2.0.6` Misery requires GRAD persistence for saving & loading of session data as well as character data.

For more information regarding GRAD persistence, you can checkout McDiod's wiki for it here:

[GRAD persistence wiki](https://github.com/gruppe-adler/grad-persistence/wiki/Usage)

---

## Functions for server admins:

These must be run on the server

```sqf
// Save world state (for use with persistence settings)
[1] call misery_persistence_fnc_handleGrad 

// Wipe world state
[0] call misery_persistence_fnc_handleGrad

// Wipe client (requires clients UID) it is also recommended to immediately kick them to make sure another save doesn't occur when they leave
[_uid] call misery_persistence_fnc_deleteClient
```

## Persistent Variables:

These Variables are needed to track multiple frameworks for Misery.

```cpp
class customVariables {
        
        class traderStates {
            varName = "misery_traders_shop";
            varNamespace = "unit";
            public = 1;
        };
        
        class buildingStates {
            varName = "misery_doorlocks_buildingStates";
            varNamespace = "mission";
            public = 1;
        };
        
        class vehicleBatteryCount {
            varName = "misery_maintenance_batteryCount";
            varNamespace = "vehicle";
            public = 1;
        };
      
        class vehicleBatteryType {
            varName = "misery_maintenance_batteryType";
            varNamespace = "vehicle";
            public = 1;
        };

        class vehicleInstalledBatteries {
            varName = "misery_maintenance_installedBatteries";
            varNamespace = "vehicle";
            public = 1;
        };

        class vehicleBatteryLevel {
            varName = "misery_maintenance_batteryLevel";
            varNamespace = "vehicle";
            public = 1;
        };

        class vehicleOilLevel {
            varName = "misery_maintenance_oilLevel";
            varNamespace = "vehicle";
            public = 1;
        };

        class vehicleCoolantLevel {
            varName = "misery_maintenance_coolantLevel";
            varNamespace = "vehicle";
            public = 1;
        };

        class deviceStates {
            varName = "misery_power_deviceStates";
            varNamespace = "mission";
            public = 1;
        };

        class cargoStates {
            varName = "misery_persistence_cargoStates";
            varNamespace = "mission";
            public = 1;
        };

        class fuelPumpStates {
            varName = "misery_fuel_pumpStates";
            varNamespace = "mission";
            public = 1;
        };

        class searchedLootPositions {
            varName = "misery_loot_searchedPositions";
            varNamespace = "mission";
            public = 1;
        };

        class aceSprayTags {
            varName = "misery_persistence_sprayTagsList";
            varNamespace = "mission";
            public = 1;
        };

        class waterSourceStates {
            varName = "misery_hydrology_wellStates";
            varNamespace = "mission";
            public = 1;
        };

        class moneyCacheStates {
            varName = "misery_currency_cacheFunds";
            varNamespace = "static";
            public = 1;
        };

        class gearCacheStates {
            varName = "misery_gear_cache_data";
            varNamespace = "static";
            public = 1;
        };

        class hunger {
            varName = "misery_survival_hunger";
            varNamespace = "player";
            public = 0;
        };

        class thirst {
            varName = "misery_survival_thirst";
            varNamespace = "player";
            public = 0;
        };

        class energy {
            varName = "misery_survival_energyDeficit";
            varNamespace = "player";
            public = 0;
        };

        class thermalIndex {
            varName = "misery_temperature_thermalIndex";
            varNamespace = "player";
            public = 0;
        };

        class exposure {
            varName = "misery_temperature_exposure";
            varNamespace = "player";
            public = 0;
        };

        class wetness {
            varName = "misery_temperature_wetness";
            varNamespace = "player";
            public = 0;
        };

        class radiation {
            varName = "misery_survival_radiation";
            varNamespace = "player";
            public = 0;
        };

        class infection {
            varName = "misery_survival_infection";
            varNamespace = "player";
            public = 0;
        };

        class parasites {
            varName = "misery_survival_parasites";
            varNamespace = "player";
            public = 0;
        };

        class toxicity {
            varName = "misery_survival_toxicity";
            varNamespace = "player";
            public = 0;
        };

        class psychosis {
            varName = "misery_psychosis_state";
            varNamespace = "player";
            public = 0;
        };

        class buffs {
            varName = "misery_vitals_buffs";
            varNamespace = "player";
            public = 0;
        };

        class ailments {
            varName = "misery_vitals_ailments";
            varNamespace = "player";
            public = 0;
        };

        class funds {
            varName = "misery_currency_funds";
            varNamespace = "player";
            public = 0;
        };

        class hasEHP {
            varName = "ace_hasEHP";
            varNamespace = "player";
            public = 0;
        };

        class hasEarPlugsIn {
            varName = "ace_hasEarPlugsIn";
            varNamespace = "player";
            public = 0;
        };
    };