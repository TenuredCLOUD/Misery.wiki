# Temperature Framework

Temperature is handled automatically based on CBA settings within each scenario, it can utilize the ACE weather API, or it can run simple math calculations based on the internal `environment` function in the `temperature` component. If you want neither of these to be used or want a fine tuned Temperature simulation you can use the `CfgMisery_TemperatureData` missionConfig class. 

If you're wanting the most realistic variant of weather & temperature simulation it is highly recommended to utilize the ACE weather API by enabling it inside your ACE Weather CBA settings.

## Exclusions / Requirements

The entry of this is a single airTemp standard array:

* `airTemps[]`: Array of air temperature values to use in a 24 hour day

---

## Example:

```cpp
class CfgMisery_TemperatureData {
    class DailyTemps { // 24-hour array for air temp fluctuations (index 0 = 00:00, etc.)
        airTemps[] = {0, -1, -2, -3, -2, -1, 0, 2, 5, 8, 10, 12, 13, 12, 10, 8, 6, 4, 2, 1, 0, -1, -2, -1}; // Example cold day 
    };
};