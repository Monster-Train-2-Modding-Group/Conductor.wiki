Conductor adds custom `TrackedValueType` definitions for scaling card effects and checking conditions based on deck composition, room/train state, and card name specific stats.

To reference a Conductor tracked value type in JSON, specify the `@`-prefixed ID along with `"mod_reference": "Conductor"`:

```json
"tracked_value": {
 "id": "@NumUnitsOnTrain",
 "mod_reference": "Conductor"
}
```

---

## Deck Tracked Values

- **`@BlightsAndScourgesInDeck`**
  - **Valid Outside Battle:** Yes
  - **Description:** Counts the number of Blight and Scourge (`Junk`) cards currently remaining in your active deck. Cards in the exhausted, eaten, or purged piles are excluded from the count.

## Train and Room Tracked Values

- **`@NumUnitsInTargetRoom`**
  - **Valid Outside Battle:** No
  - **Description:** Counts the number of units currently in the selected/target room that match the configured filters.
  - **Supported Filters (`StatValueData`):**
    - `param_team_type`: Filters by team (`heroes`, `monsters`, or both).
    - `param_card_data`: Only counts units spawned by the specified card.
    - `param_subtype`: Only counts units matching the specified subtype.
    - `param_status_effects`: Only counts units that have at least the specified stack count for each listed status effect.
    - `card_filter`: Applies a `CardUpgradeMaskData` filter against each character.
- **`@NumUnitsOnTrain`**
  - **Valid Outside Battle:** No
  - **Description:** Counts the number of units across all floors of the train (tower) that match the configured filters.
  - **Supported Filters (`StatValueData`):** Supports the same `param_team_type`, `param_card_data`, `param_subtype`, `param_status_effects`, and `card_filter` parameters as `@NumUnitsInTargetRoom`.

---

## Card Aggregate Tracked Values

These tracked values aggregate statistics across all copies of cards sharing the same `CardData`. This effectively to the player, means all cards with the same name), rather than being associated with the card instance.

- **`@NumSpecificCardPlayed`**
  - **Valid Outside Battle:** No
  - **Description:** Counts the total number of times any card instance from the same `CardData` has been played.
- **`@NumSpecificCardDrawn`**
  - **Valid Outside Battle:** No
  - **Description:** Counts the total number of times any card instance from the same `CardData` has been drawn.
- **`@NumSpecificCardDiscarded`**
  - **Valid Outside Battle:** No
  - **Description:** Counts the total number of times any card from the same `CardData` has been discarded.
- **`@NumSpecificCardExhausted`**
  - **Valid Outside Battle:** No
  - **Description:** Counts the total number of times any card from the same `CardData` has been exhausted.

## Making your own Tracked Value Statistic

See the Trainworks wiki [Custom Tracked Values](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/wiki/Custom-Tracked-Values) tutorial.