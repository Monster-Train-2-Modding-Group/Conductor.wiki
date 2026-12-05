Conductor provides reusable `CardTrait` implementations.

To reference a Conductor card trait in JSON, specify the `@`-prefixed class name along with `"mod_reference": "Conductor"`:

```json
"name": {
  "id": "@CardTraitLoaned",
  "mod_reference": "Conductor"
}
```

---

## Keyword Traits

### `@CardTraitLoaned`

Keyword trait (`Loaned`) that makes a card cost Gold to play. Prevents the card from being played if the player does not have enough Gold.

* **Parameters:**
  * `param_int`: Gold cost required to play the card.
* **Example JSON:**
  ```json
  "traits": [
    {
      "id": "Costs10GoldToPlay",
      "name": {
        "id": "@CardTraitLoaned",
        "mod_reference": "Conductor"
      },
      "param_int": 10
    }
  ]
  ```

---

### `@CardTraitOmen`

Keyword trait (`Omen`): when the card is revealed during a Scry (`CardEffectScryTargetPile` targeting `draw_pile`), it is automatically played for free and discarded.

* **Parameters:** None.

---

### `@CardTraitOracle`

Keyword trait (`Oracle`): when the card is revealed during a Scry (`draw_pile`), expands the current Scry by an additional number of cards and removes the keyword afterward.

* **Parameters:**
  * `param_int`: Additional number of cards to scry when this card is scried.

---

### `@CardTraitRebound`

Keyword trait (`Rebound`): when played and discarded, inserts the card into a random position in the draw pile instead of the discard pile.

* **Parameters:** None.

---

### `@CardTraitReturnEquipmentIfReequipped`

When present on an Equipment card returns the equipment to a `CardPile` when replaced.

* **Parameters:**
  * `param_int`: Integer value of the target `CardPile` enum.

---

### `@CardTraitSelfTrinity`

Keyword trait (`Trinity`) Grants a bonus effect (`param_upgrade`) that activates on every **3rd** time the card is played in the current battle. Displays supplemental text on the card showing the bonus effect, highlighted once charged.

* **Parameters:**
  * `param_upgrade`: Upgrade applied to the card for its third cast.
  * `param_description`: Localized description text for the bonus effect.
* **Example JSON:**
  ```json
  "traits": [
    {
      "id": "Trinity",
      "name": {
        "id": "@CardTraitSelfTrinity",
        "mod_reference": "Conductor"
      },
      "param_description": {
        "english": "<b>Bonus</b>: 0[ember], <nobr>+<b>[upgrade.bonusdamage]</b> [magicpower]</nobr>, Apply [dazed] [upgrade.trigger0.effect0.status0.power]."
      },
      "param_upgrade": "@99CostReductionAddMagicPower"
    }
  ]
  ```

---

## Tracked Value & Scaling Traits

### `@CardTraitModifyTrackedValue`

Increments a `TrackedValue` on the card when played.

> [!Note]
> Does not apply in preview mode, so follow-up `CardEffect` entries on the same card should not depend on this `TrackedValue` or card play previews will be inaccurate.

* **Parameters:**
  * `param_tracked_value`: The `TrackedValue` to modify.
  * `param_int`: Amount to modify the `TrackedValue` by.
* **Example JSON:**
  ```json
  "traits": [
    {
      "id": "IncreaseTrackedValue",
      "name": {
        "id": "@CardTraitModifyTrackedValue",
        "mod_reference": "Conductor"
      },
      "param_tracked_value": {
        "id": "@NewTrackedValue"
      },
      "param_int": 1
    }
  ]
  ```

---

### `@CardTraitScalingAddCard`

Adds copies of a specified card to a target pile when played, with optional scaling based on a `TrackedValue` and bitfield flags controlling permanence and modifier inheritance.

* **Parameters:**
  * `param_card`: *(Required)* `CardData` ID of the card to generate.
  * `param_int`: Base number of cards added.
  * `param_int_2`: Target `CardPile` enum value (e.g., `7` for `DeckPile` / `Hand`).
  * `param_use_scaling_params`: Set to `true` to scale card count using `param_tracked_value` and `param_entry_duration`.
  * `param_float`: Multiplier applied to the `TrackedValue` when `param_use_scaling_params` is `true` (`Floor(param_float * statValue + param_int)`).
  * `param_upgrade`: Optional `CardUpgradeData` applied to generated cards.
  * `param_bool`: Set to `true` to enable `param_int_3` bitfield processing.
  * `param_int_3`: Bitfield flags:
    * `1` (bit 1): Permanently add generated cards to the run deck (default: `false`).
    * `2` (bit 2): `IgnoreTempModifiersFromSource` — do not copy temporary modifiers from the source card (default: `true`).
    * `4` (bit 3): `CopyModifiersFromSource` — copy upgrades from the source card (default: `true`).
    * `8` (bit 4): `UpgradeIsPermanent` — apply `param_upgrade` permanently to the generated card (default: `false`).
* **Example JSON:**
  ```json
  "traits": [
    {
      "id": "AddBlightsToRandomInDeckBasedOnTimePlayed",
      "name": {
        "id": "@CardTraitScalingAddCard",
        "mod_reference": "Conductor"
      },
      "param_card": "SelfPurgeBlight",
      "param_tracked_value": "times_played",
      "param_entry_duration": "this_battle",
      "param_float": 1.0,
      "param_int_2": 7,
      "param_use_scaling_params": true
    }
  ]
  ```

---

### `@CardTraitScalingScryCards`

Increases the number of cards viewed by a Scry effect (`CardEffectScryTargetPile` on `draw_pile`) by `param_int * statValue`.

* **Parameters:**
  * `param_tracked_value`: *(Required)* `TrackedValue` statistic to use.
  * `param_entry_duration`: *(Required)* Duration for the `TrackedValue` statistic.
  * `param_int`: Additional scry count per stack/unit of the `TrackedValue`.
  * `param_card_type` / `param_subtype` / `param_status_effects` / `param_team_type`: Optional filters for the `TrackedValue` query.

---

## Safe Unit-Upgrade Scaling Traits

Standard scaling traits on unit cards indiscriminately scale **every** `CardUpgrade` that the unit applies to itself or others (for example, scaling a *Revenge: +1 Attack* upgrade granted by an external buff). The following traits restrict scaling exclusively to the single `CardUpgradeData` specified in `param_upgrade`.

> **Usage:** Place these traits on **monster cards** alongside a trigger/effect that applies `param_upgrade`.

### `@CardTraitScalingUpgradeUnitAttackSafely`

Scales `bonus_damage` on `param_upgrade` by `param_int * statValue`.

* **Parameters:**
  * `param_tracked_value`: *(Required)* `TrackedValue` statistic to use.
  * `param_entry_duration`: *(Required)* Duration for the `TrackedValue` statistic.
  * `param_int`: *(Required)* Attack multiplier applied to the `TrackedValue`.
  * `param_upgrade`: *(Required)* The specific `CardUpgradeData` allowed to be scaled.
  * `param_subtype` / `param_card_type`: Optional filters for the `TrackedValue` query.

---

### `@CardTraitScalingUpgradeUnitHealthSafely`

Scales `bonus_hp` on `param_upgrade` by `param_int * statValue`.

* **Parameters:**
  * `param_tracked_value`: *(Required)* `TrackedValue` statistic to use.
  * `param_entry_duration`: *(Required)* Duration for the `TrackedValue` statistic.
  * `param_int`: *(Required)* Health multiplier applied to the `TrackedValue`.
  * `param_upgrade`: *(Required)* The specific `CardUpgradeData` allowed to be scaled.
  * `param_subtype` / `param_card_type`: Optional filters for the `TrackedValue` query.

---

### `@CardTraitScalingUpgradeUnitSizeSafely`

Scales `bonus_size` on `param_upgrade` by `param_int * statValue`.

* **Parameters:**
  * `param_tracked_value`: *(Required)* `TrackedValue` statistic to use.
  * `param_entry_duration`: *(Required)* Duration for the `TrackedValue` statistic.
  * `param_int`: *(Required)* Size multiplier applied to the `TrackedValue`.
  * `param_upgrade`: *(Required)* The specific `CardUpgradeData` allowed to be scaled.
  * `param_subtype` / `param_card_type`: Optional filters for the `TrackedValue` query.

---

### `@CardTraitScalingUpgradeUnitStatusEffectSafely`

Scales status effect stacks on `param_upgrade` by `param_int * statValue` for each status listed in `param_status_effects` (adding the status effect to the upgrade if not already present).

* **Parameters:**
  * `param_tracked_value`: *(Required)* `TrackedValue` statistic to use.
  * `param_entry_duration`: *(Required)* Duration for the `TrackedValue` statistic.
  * `param_int`: *(Required)* Status stack multiplier applied to the `TrackedValue`.
  * `param_upgrade`: *(Required)* The specific `CardUpgradeData` allowed to be scaled.
  * `param_status_effects`: *(Required)* Status effect(s) to scale/add on the upgrade.
  * `param_subtype` / `param_card_type`: Optional filters for the `TrackedValue` query.