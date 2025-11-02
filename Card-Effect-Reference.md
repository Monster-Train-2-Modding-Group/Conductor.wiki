## `CardEffectAddCardUpgradeToTargetCards`

Like `CardEffectAddTempCardUpgradeToCardsInHand`, but it honors `**target_mode**` to select which cards get upgraded.  
Further filtering can be done with the `CardUpgrade`’s `UpgradeMaskData`.  
This card effect allows you to **permanently upgrade** the cards.

Additionally, this card effect doesn’t suffer from the limitations of the aforementioned `CardEffect` — it can be used within Character Trigger effects.

> [!WARNING]
> If applying a **permanent upgrade**, you **should not** modify the `CardUpgrade` via a CardTrait's `CardTraitState.OnCardBeingUpgraded`. Any modifications to the `CardUpgrade` done in such a way will not be saved and will be lost if the game is reloaded via undo or save/reload. Only the **original stats** from the `CardUpgradeData` will be preserved in such a case.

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