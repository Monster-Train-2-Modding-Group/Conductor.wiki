If you want to use an item that is in Conductor, you must reference it from within your json.

For instance if you want to use the status effect "Construct", anywhere you would specify a status effect normally instead you replace it with the following JSON object `{"id": "@ID", "mod_reference": "Conductor"}` For example. If you wanted a Card Effect that applies Construct 5 to all characters in room.

```json
"card_effects": [
  {
    "id": "ApplyConstruct5",
    "name": "CardEffectAddStatusEffect",
    "target_mode": "room",
    "target_team": "both",
    "param_status_effects": [
      {
        "status": {
          "id": "@construct",
          "mod_reference": "Conductor"
        },
        "count": 5
      }
    ]
  }
]
```

The `mod_reference` field tells Trainworks to reference some object from another mod, you give it the Mod's GUID (name). For Conductor its Conductor.

This substitution works for any field you specify that is a reference to an object. For instance if you wanted to use a Custom CardEffect that was defined in Conductor, then instead of `"name": "CardEffectAddStatusEffect"` you would replace it with the following lines:

```json
  "name": {
    "id": "@NameOfCustomEffect",
    "mod_reference": "Conductor"
  },
```

**WARNING** Please do not copy any code from Conductor (forking and making small modifications to the Effect classes is OK). This library is designed to be reusable. Mods can depend on this library and cards from mods can interact with each other easily. These interactions will not happen if for instance a status effect is copied from conductor to your mod, and another mod made a artifact that modifies some aspect about the status effect you copied, since now there's two distinct versions of the status effect that now exists.

In addition to the above please do not patch any of the functions provided in this library or modify when any of the triggers fire. Again the library is used across all Monster Train 2 mods so modifications will reflect in their mods, possibly causing breakages or unexpected behavior. If you wish for something to be modified then file an issue, PR, or come make the suggestion in discord #mt2-modding.