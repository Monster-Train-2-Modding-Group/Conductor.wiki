Conductor provides new `RelicEffect` implementations along with a C# interface for running relic logic after run initialization completes.

To reference a Conductor relic effect in JSON, specify the `@`-prefixed class name along with `"mod_reference": "Conductor"`:

```json
"name": {
  "id": "@RelicEffectClearStatusEndOfTurn",
  "mod_reference": "Conductor"
}
```

---

## Relic Effects

### `@RelicEffectClearStatusEndOfTurn`

Clears (or halves) all status effects belonging to a specified `StatusEffectData.DisplayCategory` on the targeted team at the end of the turn.

* **Parameters:**
  * `param_int`: Integer value of the `StatusEffectData.DisplayCategory` enum to clear (`0` = Positive, `1` = Negative, `2` = Persistent).
  * `source_team`: Target team (`monsters`, `heroes`, or `both`).
  * `param_bool`: If `true`, halves the stacks of each matching status effect (rounded up) instead of removing all stacks.
  * `param_exclude_character_subtypes`: Optional list of character subtypes to exclude.
* **Example JSON:**
  ```json
  "relic_effects": [
    {
      "id": "ClearUnitDebuffsAtEndOfTurn",
      "name": {
        "id": "@RelicEffectClearStatusEndOfTurn",
        "mod_reference": "Conductor"
      },
      "param_int": 1,
      "source_team": "monsters"
    }
  ]
  ```

---

### `@RelicEffectUpgradeStarterCards`

Applies a permanent `CardUpgradeData` to all starter cards in the player's deck after the run and Covenant setup have completed (implements a Wurmkin-style *Wurmtooth* starter artifact effect).

* **Parameters:**
  * `param_upgrade`: The `CardUpgradeData` to permanently apply to each starter card.
* **Example JSON:**
  ```json
  "relic_effects": [
    {
      "id": "FakeWurmkinsInfusedUpgrade",
      "name": {
        "id": "@RelicEffectUpgradeStarterCards",
        "mod_reference": "Conductor"
      },
      "param_upgrade": "@AddInfused"
    }
  ],
  "upgrades": [
    {
      "id": "AddInfused",
      "trait_upgrades": [
        "@Infused"
      ]
    }
  ],
  "traits": [
    {
      "id": "Infused",
      "name": "CardTraitCorruptState"
    }
  ]
  ```

---

## Custom Relic Effect Interfaces (C# API)

### `IRelicEffectPostStartOfRunEffect`

```csharp
using Conductor.Interfaces;

public interface IRelicEffectPostStartOfRunEffect : IRelicEffect
{
    void ApplyEffect(RelicEffectParams param, ICoreGameManagers coreGameManagers);
}
```

Implement this interface to have a Relic execute some code **after** a new run has finished setting up its deck and Covenants.

When defining `starter_relics` on a custom `ClassData`, artifacts are granted at the very start of a run *before* Covenant modifiers execute, meaning Covenant setup will wipe and rebuild the starter deck afterward, negating any deck modifications made during standard relic initialization. Implementing `IRelicEffectPostStartOfRunEffect` ensures your starter relic's deck modifications run after Covenant setup is complete. *(Used by `@RelicEffectUpgradeStarterCards`.)*