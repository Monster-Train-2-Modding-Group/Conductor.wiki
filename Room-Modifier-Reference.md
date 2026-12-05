Conductor provides new `RoomModifier` implementations.

To reference a Conductor room modifier in JSON, specify the `@`-prefixed class name along with `"mod_reference": "Conductor"`:

```json
"name": {
  "id": "@RoomStateDamagePerAttackModifier",
  "mod_reference": "Conductor"
}
```

---

## `@RoomStateDamagePerAttackModifier`

Shares the owner unit's Attack (and/or a flat damage bonus) with all other units on the same team in the room. Does not apply to the owner unit itself.

* **Parameters:**
  * `param_int`: Flat damage bonus shared with allied units.
  * `param_int_2`: Determines which Attack value from the owner is multiplied:
    * `0` (`BuffedAttack`): Uses the owner's buffed Attack (base Attack + Attack from status effects).
    * `1` (`BaseAttack`): Uses the owner's unbuffed base Attack only.
  * `param_float`: Multiplier applied to the owner's Attack (`FloorToInt(ownerAttack * param_float) + param_int`).
* **Example JSON:**
  ```json
  "room_modifiers": [
    {
      "id": "GiveAllies10MoreAttack",
      "name": {
        "id": "@RoomStateDamagePerAttackModifier",
        "mod_reference": "Conductor"
      },
      "param_int": 10,
      "param_float": 0
    }
  ]
  ```

---

## `@RoomStateDamageSpellCostModifier`

An improved version of the vanilla `RoomStateDamageCostModifier` that removes unused legacy checks and matches all damaging spell effects (both top-level effects and `OnCast` card trigger effects), rather than only `CardEffectDamage`.

By default, recognizes `CardEffectDamage`, `CardEffectDamageByPercentRemainingHealth`, `CardEffectDamageByUnitsKilled`, `CardEffectDamagePerHp`, `CardEffectDamagePerSourceAttack`, `CardEffectDamagePerTargetAttack`, `CardEffectDamageWithTrample`, and `CardEffectHealAndDamageRelative`.

* **Parameters:**
  * `param_int`: Cost modification applied to matching Spell cards (e.g., `-2` reduces cost by 2 Ember).
* **Example JSON:**
  ```json
  "room_modifiers": [
    {
      "id": "ReduceDamageSpellsBy2Ember",
      "name": {
        "id": "@RoomStateDamageSpellCostModifier",
        "mod_reference": "Conductor"
      },
      "param_int": -2
    }
  ]
  ```
* **Extensibility (C# API):**
  Mods with custom damaging `CardEffect` classes can register them so this modifier recognizes them:
  ```csharp
  Conductor.Utilities.MarkEffectAsADamageEffect(typeof(MyCustomDamageEffect));
  ```
---

## `@RoomStateHealSpellCostModifier`

An improved version of the vanilla `RoomStateHealCostModifier` that removes unused legacy checks and matches any Spell card containing a `CardEffectHeal` subclass (or registered custom healing effect) in its top-level effects or `OnCast` card trigger effects.

* **Parameters:**
  * `param_int`: Cost modification applied to matching Spell cards (e.g., `-1` reduces cost by 1 Ember).
* **Example JSON:**
  ```json
  "room_modifiers": [
    {
      "id": "ReduceHealSpellsBy1Ember",
      "name": {
        "id": "@RoomStateHealSpellCostModifier",
        "mod_reference": "Conductor"
      },
      "param_int": -1
    }
  ]
  ```
* **Extensibility (C# API):**
  Custom healing effects that inherit from `CardEffectHeal` are matched automatically. For custom healing effects that do **not** inherit from `CardEffectHeal`, call `MarkEffectAsHealEffect`:
  ```csharp
  Conductor.Utilities.MarkEffectAsHealEffect(typeof(MyCustomHealEffect));
  ```
