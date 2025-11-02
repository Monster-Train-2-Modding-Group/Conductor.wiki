## `CardEffectAddCardUpgradeToTargetCards`

Like `CardEffectAddTempCardUpgradeToCardsInHand`, but it honors `**target_mode**` to select which cards get upgraded.  
Further filtering can be done with the `CardUpgrade`’s `UpgradeMaskData`.  
This card effect allows you to **permanently upgrade** the cards.

Additionally, this card effect doesn’t suffer from the limitations of the aforementioned `CardEffect` — it can be used within Character Trigger effects.

> [!WARNING]
> If applying a **permanent upgrade**, you **should not** modify the `CardUpgrade` via a CardTrait's `CardTraitState.OnCardBeingUpgraded`. Any modifications to the `CardUpgrade` done in such a way will not be saved and will be lost if the game is reloaded via undo or save/reload. Only the **original stats** from the `CardUpgradeData` will be preserved in such a case.

**Effect Test**
This effect fails if there are zero card targets.

**Parameters**

| Parameter | Description |
|------------|-------------|
| `param_upgrade` | The reference to the `CardUpgradeData` to apply. The filters in the `CardUpgradeData` further filter from the targeted cards. |
| `param_bool` | `false` for temporary upgrade, `true` for permanent upgrade. |


**Example JSON**

```json
"effects": [
  {
    "id": "DiscardedMonstersCostOneLessAndGain20Attack",
    "name": {
      "id": "@CardEffectAddCardUpgradeToTargetCards",
      "mod_reference": "Conductor"
    },
    "target_mode": "discard",
    "target_team": "none",
    "param_bool": true,
    "param_upgrade": "@MonstersCostLessAndAttackUp"
  }
],
"upgrades": [
  {
    "id": "CostLess",
    "cost_reduction": 1,
    "bonus_damage": 20,
    "filters": [
      {
        "id": "@OnlyMonsterCards"
      }
    ]
  }
],
"upgrade_masks": [
  {
    "id": "OnlyMonsterCards",
    "type": "monster"
  }
]
```

## `CardEffectAddStatusEffectPerAnotherStatusEffect`

Similar to `CardEffectAddStatusEffectPerOtherEffect`, except for a slight behavior change:  
when multiple units are targeted, this effect processes **character by character**,  
getting a status the character has and giving a multiple of another —  
rather than summing up all targets' statuses and applying one combined effect.

**Effect Test**
The test passes if **any character targeted** has stacks of the first status preset in `param_status_effects`.

**Parameters**

| Parameter | Description |
|------------|-------------|
| `param_status_effects` | A list of two entries: <br>• **First** — the effect to check and get stacks of. <br>• **Second** — the effect to give, along with a multiplier. <br><br>Adds `(count of second effect) * (count of first)` stacks of the second status effect. |

**Example JSON**

```json
"effects": [
  {
    "id": "GiveFiveSapForEveryStackOfPyregel",
    "name": {
      "id": "@CardEffectAddStatusEffectPerAnotherStatusEffect",
      "mod_reference": "Conductor"
    },
    "target_mode": "drop_target_character",
    "target_team": "both",
    "param_status_effects": [
      {
        "status": "pyregel",
        "count": 0
      },
      {
        "status": "debuff",
        "count": 5
      }
    ]
  }
]
```

## `CardEffectAddStatusEffectUpToMaximum`

Gives a status effect up to a specified maximum.  
This card effect does **not** consider modifications from `CardTraits`, `RoomModifiers`, or `Dualism`.

**Effect Test**
This effect fails if param_bool is set to true and there are zero targets or if param_bool is false there are zero targets and the `target_mode` was `drop_target_character`

**Parameters**

| Parameter | Description |
|------------|-------------|
| `param_bool` | **Strict Target Checking** — <br>`true`: Always fail the test if zero targets. <br>`false`: Zero targets allowed unless the `target_mode` is `"drop_target_character"`. |
| `param_status_effects` | Singular status effect to add. Only provide **one** status effect. |
| `param_int` | The **maximum** number of stacks the target(s) can have. |

**Example JSON**

```json
"effects": [
  {
    "id": "GiveTwoRageButWithAMaximumOfThreeRage",
    "name": {
      "id": "@CardEffectAddStatusEffectUpToMaximum",
      "mod_reference": "Conductor"
    },
    "target_mode": "drop_target_character",
    "target_team": "both",
    "param_int": 3,
    "param_status_effects": [
      {
        "status": "buff",
        "count": 2
      }
    ]
  }
]