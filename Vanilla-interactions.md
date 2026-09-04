As of version `2.0.7` all scroll interactions are disabled by default.

It is recommended to utilize ACE3's building interactions to maintain support for opening/closing doors and climbing ladders.

For more information regarding scroll interactions check the BI wiki pages on `hideActions`:

[hideActions](https://community.bistudio.com/wiki/hideActions)

[shownAction](https://community.bistudio.com/wiki/shownAction)

---

## Restoring user-added actions:

If your mod or project adds custom scroll actions using [addAction](https://community.bistudio.com/wiki/addAction), you can restore them while keeping vanilla interactions hidden:

```sqf
hideActions ["HideAllButSelected", [91]]; //hide all engine actions leaving only user added
```

Note: Misery re-disables all vanilla scroll interactions on player respawn. If you want custom actions to persist, you must execute the code above within a respawn event script or event handler.
