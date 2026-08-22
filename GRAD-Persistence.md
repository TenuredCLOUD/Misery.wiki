Misery has built in compatibility with GRAD persistence. 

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

// Wipe client (requires clients UID)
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
	};