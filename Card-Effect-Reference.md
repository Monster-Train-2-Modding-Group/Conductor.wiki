Conductor provides custom `CardEffect` implementations, many from requests from the community.

To reference a Conductor card effect in JSON, specify the `@`-prefixed class name along with `"mod_reference": "Conductor"`:

```json
"name": {
  "id": "@CardEffectAddCardUpgradeToTargetCards",
  "mod_reference": "Conductor"
}
```

---

## Card & Deck Effects

### `@CardEffectAddCardUpgradeToTargetCards`

Like `CardEffectAddTempCardUpgradeToCardsInHand`, but uses `target_mode` to select which cards get upgraded (e.g., `hand`, `discard`, `draw_pile`, `last_drawn_card`, and Conductor's `"@played_card"`), supports `CardUpgradeMaskData` filters on the upgrade, can apply permanent upgrades, and can be used inside `CharacterTrigger` effects.

> **Warning:** When applying a permanent upgrade (`param_bool: true`), do not modify `CardUpgradeState` via any `CardTrait` that uses `CardTraitState.OnCardBeingUpgraded` to modify the upgrade. Dynamic modifications are not serialized and will be lost on reload, only the original stats from the `CardUpgradeData` persist.

* **Parameters:**
  * `param_upgrade`: The `CardUpgradeData` to apply. Any `filters` on the upgrade further filter `targetCards`.
  * `param_bool`: `false` to apply the upgrade temporarily; `true` to apply it permanently.
* **Example JSON:**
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
  ]
  ```

---

### `@CardEffectModifyTargetCardCost`

A generalized version of `CardEffectModifyCardCost` that works with any card pile or hand target mode (`hand`, `draw_pile`, `discard`, `exhaust`, `eaten`, `last_drawn_card`). Excludes the source/played card itself. Fails its test if no cards match the filters.

* **Parameters:**
  * `param_int`: Cost modification amount. Positive values increase cost; negative values decrease cost (applies to both standard cost and X-cost).
  * `target_card_type`: Restricts targets to a specific card type (defaults to `spell`; set to invalid/none to disable filtering).
  * `target_character_subtype`: Optional subtype filter when targeting monster cards.
* **Example JSON:**
  ```json
  "effects": [
    {
      "id": "MakeSpellsInDrawPileMoreExpensive",
      "name": {
        "id": "@CardEffectModifyTargetCardCost",
        "mod_reference": "Conductor"
      },
      "target_mode": "draw_pile",
      "target_card_type": "spell",
      "param_int": 1
    }
  ]
  ```

---

### `@CardEffectRandomDiscardFromCardPile`

A generalized version of `CardEffectRandomDiscard` that moves random matching cards from any card pile (`hand`, `draw_pile`, `discard`, `exhaust`, `eaten`) to the discard pile, optionally applying a `CardUpgradeData` before discarding. If moving cards from the Consume (`exhaust`) or Eaten piles, they are restored to the deck, drawn, and then discarded.

> **Warning:** When applying a permanent upgrade (`param_bool: true`), dynamic modifications to `CardUpgradeState` via `CardTraitState.OnCardBeingUpgraded` will not persist if the game is reloaded. Do not use a CardTrait that modifies an upgrade's stats if the upgrade is permanently applied.

* **Parameters:**
  * `param_int`: Number of cards to discard.
  * `use_int_range` / `param_min_int` / `param_max_int` / `param_multiplier`: Optional range configuration for the number of cards to discard.
  * `target_card_type`: Card type filter (defaults to `spell`; disable to match all types).
  * `target_character_subtype`: Optional subtype filter for monster cards.
  * `param_card_pool`: Optional `CardPool` restriction; if set, only cards belonging to this pool can be discarded.
  * `param_upgrade`: Optional `CardUpgradeData` to apply to discarded cards (filtered via the upgrade's `CardUpgradeMaskData` without preventing non-matching cards from being discarded).
  * `param_bool`: If `true`, applies `param_upgrade` permanently.
* **Example JSON:**
  ```json
  "effects": [
    {
      "id": "DiscardTwoMonstersFromDeck",
      "name": {
        "id": "@CardEffectRandomDiscardFromCardPile",
        "mod_reference": "Conductor"
      },
      "target_mode": "draw_pile",
      "target_card_type": "monster",
      "param_int": 2
    }
  ]
  ```

---

### `@CardEffectScryTargetPile`

Views the top $N$ cards (or most recently added cards) of the target pile, allows the player to select a card to draw (optionally upgrading it), and optionally discards the unchosen viewed cards. Automatically generates a keyword tooltip based on `target_mode` (`draw_pile` $\rightarrow$ Scry, `exhaust` $\rightarrow$ Exhume, `discard` $\rightarrow$ Scavenge, `eaten` $\rightarrow$ Regurgitate).

* **Parameters:**
  * `param_int`: Base number of cards to view/scry.
  * `param_card_filter`: Optional `CardUpgradeMaskData` card filter.
  * `param_str`: Override localization key for the deck screen instructions.
  * `param_upgrade`: Optional temporary `CardUpgradeData` applied to the chosen card when drawn.
  * `param_bool`: If `true`, discards all viewed cards that were not chosen.

---

### `@CardEffectShuffleDeck`

Shuffles the deck, optionally shuffling the discard pile back into the draw pile first.

* **Parameters:**
  * `param_bool`: If `true`, shuffles the discard pile into the draw pile (`ShuffleDiscardIntoDrawPile`); otherwise shuffles the draw pile in place (`ShuffleDeck`).

---

## Status Effect & Enchantment Effects

### `@CardEffectAddStatusEffectPerAnotherStatusEffect`

Similar to `CardEffectAddStatusEffectPerOtherEffect`, but evaluates each targeted unit individually: for each target, multiplies the stacks of the first status effect on that unit by the count of the second status effect and applies the result to that unit. Not eligible for X-stack or Dualism. Test passes if any target has at least 1 stack of the first status effect.

* **Parameters:**
  * `param_status_effects`: Must contain **2** entries:
    1. The status effect to check on each target.
    2. The status effect to grant, where `count` acts as the multiplier per stack of the first status effect.
* **Example JSON:**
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

---

### `@CardEffectAddStatusEffectUpToMaximum`

Applies a status effect up to a specified stack cap per target. Does not apply Dualism, card traits, or room modifiers so the cap is strictly respected.

* **Parameters:**
  * `param_status_effects`: Must contain **1** status effect entry specifying the status ID and stacks to add.
  * `param_int`: Maximum number of stacks of that status effect a target can reach from this effect.
  * `param_bool`: Strict target checking (`true` fails the test if there are zero targets; `false` allows zero targets unless using Drop Target).
* **Example JSON:**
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
  ```

---

### `@CardEffectAddTemporaryStatusEffect`

Applies a status effect that is automatically removed at the end of the turn. Supports the same parameters as the vanilla `CardEffectAddStatusEffect`.

---

### `@CardEffectEnchant`

An expanded version of `CardEffectEnchant` that supports enchanting across other floors or the entire train (`tower`), enchanting the Pyre (`pyre`), applying `CardUpgradeData` enchantments (granting stats or triggers like a Room card), and self-enchanting.

> **Usage Requirements:**
> * Must be placed inside Conductor's `@AfterSpawnBetterEnchant` `CharacterTrigger`.
> * If enchanting other floors, set `"suppress_notifications": true` on the trigger.
> * If enchanting the Pyre (`"target_mode": "pyre"`), set `"supress_pyre_room_focus": true` on the effect (note: status effects cannot be enchanted onto the Pyre unless immunity is overridden).

* **Parameters:**
  * `param_upgrade`: Optional `CardUpgradeData` to enchant onto eligible targets.
  * `param_status_effects`: Optional status effect to enchant (if multiple are provided, one is chosen at random).
  * `param_bool`: If `true`, allows the enchanter unit to enchant itself.
  * `use_status_effect_stack_multiplier`: Multiplies added status stacks by the stacks of that status effect the target already has.

---

## Combat, Board & Visual Effects

### `@CardEffectHealAndDamageRelativeCustomTargets`

A flexible version of `CardEffectHealAndDamageRelative`. Heals all targeted units, sums the actual HP restored across all targets, multiplies that total by `param_multiplier`, and deals the resulting damage to units of the opposite team selected by a secondary `TargetMode`.

* **Parameters:**
  * `param_int`: Base heal amount.
  * `use_int_range` / `param_min_int` / `param_max_int`: Optional range for the heal amount.
  * `param_multiplier`: Multiplier applied to the total actual HP healed to determine total damage.
  * `param_int_2` (`AdditionalParamInt`): Integer enum value of the secondary `TargetMode` used to select enemy targets for the damage step (e.g., `0` for `TargetMode.Room`).
  * `param_bool`: If `true`, splits the total damage evenly among all damaged targets; if `false`, deals the full damage to each target.
* **Example JSON:**
  ```json
  "effects": [
    {
      "id": "HealAndSplitHealedAmountTimes10EvenlyToEnemies",
      "name": {
        "id": "@CardEffectHealAndDamageRelativeCustomTargets",
        "mod_reference": "Conductor"
      },
      "target_mode": "drop_target_character",
      "target_team": "monsters",
      "param_int": 20,
      "param_multiplier": 10,
      "param_int_2": 0,
      "param_bool": true
    }
  ]
  ```

---

### `@CardEffectAdjustSelectRoomCapacity`

Adjusts the capacity of a specific floor rather than only the currently selected room.

* **Parameters:**
  * `param_int`: Amount to adjust capacity by.
  * `param_int_2` (`AdditionalParamInt`): Room index to adjust (`0` = bottom floor, `1` = middle floor, `2` = top floor).
  * `param_bool`: If `true`, the effect only triggers if there are no enemy (`Heroes`) units in that room.

---

### `@CardEffectRunUnitTurn`

A version of `CardEffectAttackWithUnit` that works for both `Monsters` and `Heroes`, causing targeted units to immediately execute their combat turn against the opposing team in their room.

* **Parameters:** None (uses standard `target_mode` and `target_team`).
* **Example JSON:**
  ```json
  "effects": [
    {
      "id": "FrontEnemyUnitAttacksImmediately",
      "name": {
        "id": "@CardEffectRunUnitTurn",
        "mod_reference": "Conductor"
      },
      "target_mode": "front_in_room",
      "target_team": "heroes"
    }
  ]
  ```

---

### `@CardEffectShuffleUnits`

Randomly shuffles the positions of movable units on the selected floor for the specified `target_team` (`monsters`, `heroes`, or `both`) and fires rearrangement/shift triggers cleanly without multi-triggering Shift. Fails its test if there are fewer than 2 movable units on the targeted team(s).

* **Parameters:** None (uses `target_team` on the selected floor).

---

### `@CardEffectPlayCharacterAnimation`

Plays a specific action animation on targeted characters and optionally plays a global sound effect. Intended for spell/card effects (for `CharacterTrigger` effects, use `anim_to_play` directly on the trigger instead). Avoid `Hover` and `Talk` animations, as they are immediately cancelled when the card finishes playing.

* **Parameters:**
  * `anim_to_play` (`animToPlay`): The character animation to play.
  * `param_str`: Sound effect cue name to play.

---

### `@CardEffectSwitchCharacterAnimationModel`

Switches a character's `ModelVariation` (`desiredModelIndex`) to swap to a different defined animation set on the character. Targets must be explicitly whitelisted in `param_character_data_pool`.

* **Parameters:**
  * `param_character_data_pool`: Whitelist of `CharacterData` assets permitted to switch models.
  * `param_int`: Target model variation index to switch to.

---

## Conditional Effects (`Conductor.CardEffects.Conditions`)

These effects perform no action on their own; instead, they gate subsequent effects in an `effects` list by returning `false` in `TestEffect` when their condition is not met.

### `@CardEffectExcludeCharacterSubtype`

Fails if **any** targeted unit has the specified subtype.

* **Parameters:**
  * `param_subtype`: The restricted subtype.
* **Example JSON:**
  ```json
  "effects": [
    {
      "id": "RequireNonChampionUnit",
      "name": {
        "id": "@CardEffectExcludeCharacterSubtype",
        "mod_reference": "Conductor"
      },
      "target_mode": "drop_target_character",
      "target_team": "monsters",
      "param_subtype": "SubtypesData_Champion_83f21cbe-9d9b-4566-a2c3-ca559ab8ff34"
    }
  ]
  ```

---

### `@CardEffectRequireNumTargets`

Requires the number of resolved targets to meet a specific count or range.

* **Parameters:**
  * `param_int`: Required target count.
  * `param_bool`: If `true`, target count must equal `param_int` exactly; if `false`, target count must be at least `param_int`.
  * `use_int_range` / `param_min_int` / `param_max_int`: When `use_int_range` is `true`, requires target count to fall within `[param_min_int, param_max_int]`.

---

### `@CardEffectRequireRoomAbilityActivatedOnItsFloor`

Prevents a targeted room ability from being activated on a character that is not on the same floor as the room ability.

* **Parameters:** None.

---

### `@CardEffectRequireStatusThreshold`

Requires targeted units to have at least `count` stacks of a specified status effect.

* **Parameters:**
  * `param_status_effects`: Status effect entry specifying the `status` ID and minimum required `count`.
  * `param_bool`: If `true`, **all** targets must meet the threshold; if `false`, **at least one** target must meet the threshold.
* **Example JSON:**
  ```json
  "effects": [
    {
      "id": "RequireFrontFriendlyUnitHas20Valor",
      "name": {
        "id": "@CardEffectRequireStatusThreshold",
        "mod_reference": "Conductor"
      },
      "target_mode": "front_in_room",
      "target_team": "monsters",
      "param_bool": true,
      "param_status_effects": [
        {
          "status": "valor",
          "count": 20
        }
      ]
    }
  ]
  ```

---

### `@CardEffectRequireTargetsDestroyed`

Checks whether targeted units are destroyed (`IsDeadAndUnrevivable`, i.e., dead with no remaining Reanimate stacks). Primarily intended for `Extinguish` triggers.

* **Parameters:**
  * `param_bool`: If `true`, **any** target being destroyed passes; if `false`, **all** targets must be destroyed.
  * `use_int_range` / `param_min_int` / `param_max_int`: When `use_int_range` is `true`, requires the destroyed count to be within `[param_min_int, param_max_int]`.
  * `param_bool_3`: If `true`, inverts the test result.