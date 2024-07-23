# Trigger creation

Since the move away from older Eden modules (for some features) it is now up to the scenario designer to work in their own logics...

The previous builds logics still indeed exist; however, they need to be manually built inside the editor, don't worry though, this is a simple process, and I will walk you through how to incorporate the old logics into any scenario / map you want. 

### Mechanic zone (repair area) Creation:

First thing first you will need to place a trigger down.

The trigger should have the following Activation field:

**Type:** `NONE`
**Activation:** `Any Player`
**Activation Type:** `Present`
**Repeatable:** `Yes`

**Condition:**
` (vehicle player) in thislist;`

**On Activation:**
`MiseryinVehiclerepairarea = true;`

**On Deactivation:**
`MiseryinVehiclerepairarea = false; `

It is the **SAME** process for the other zones / areas... You just need to make sure you use the proper variables...

### If you want to have a similar effect using a LOGIC placement, simply do this in its init box:

`[getPosATL this, "AREA:", [125, 125, 0, false], "ACT:", ["ANYPLAYER", "PRESENT", true], "STATE:", ["(vehicle player) in thislist", "MiseryinVehiclerepairarea = true;", "MiseryinVehiclerepairarea = false;"]] call CBA_fnc_createTrigger;`

For Sides for a LOGIC you can use:
`"ANYPLAYER"` //Any player
`"ANY"` //Anyone
`"WEST"` //BLUFOR
`"EAST"` //OPFOR
`"CIV"` //CIVILIAN
`"GUER"` //INDEPENDANT

you can modify this code block depending on what you want, also, peek the CBA_fnc_createTrigger documentation if needed:
[CBA_fnc_createTrigger](https://cbateam.github.io/CBA_A3/docs/files/common/fnc_createTrigger-sqf.html)

### Refueling zone variable:

`MiseryinRefuelzonearea = true; ` //Inside zone
`MiseryinRefuelzonearea = false; ` //Outside zone

### Rearming zone variable:

`MiseryinVehiclerearmarea = true; ` //Inside zone
`MiseryinVehiclerearmarea = false; ` //Outside zone

### Medical treatment zone variable:

`MiseryinMedzonearea = true; ` //Inside zone
`MiseryinMedzonearea = false; ` //Outside zone

### Radiation zone variable:

`MiseryinRadZone = true; ` //Inside zone
`MiseryinRadZone = false; ` //Outside zone

### Psyfield zone variable:

`MiseryinPsyfield = true;` //Inside zone
`MiseryinPsyfield = false;` //Outside zone

### Safezone variable and Snippet:

`MiseryinSafezonearea = true; '\z\misery\addons\framework\scripts\Modules\SafeZone\Safezonestart.sqf' remoteExec ['execVM', thislist];` //Inside Zone
`MiseryinSafezonearea = false;` //Outside zone

### Killzone Snippet:

`{_x setdammage 1;} forEach (thisList);` //Kill All
`{deleteVehicle _x} forEach (thisList);` //Delete All
