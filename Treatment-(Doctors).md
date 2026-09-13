# Treatment 

Units / Objects that can treat wounds, or ailments can easily be setup in the editor

---

## Example:

> Place the snippet inside the objects init field in the editor

```sqf
/*
* Arguments:
* 0: Doctor object <OBJECT>
* 1: Wound Treatment Cost <NUMBER>
* 2: Radiation Treatment Cost <NUMBER>
* 3: Infection Treatment Cost <NUMBER>
* 4: Parasites Treatment Cost <NUMBER>
* 5: Toxicity Treatment Cost <NUMBER>
* 6: Psychosis Treatment Cost <NUMBER>
*/

// If you do not want a specific treatment option, simply set the cost value to 0

[this, 5000, 5000, 5000, 5000, 5000, 5000] call misery_treatment_fnc_generateDoctor;
```
