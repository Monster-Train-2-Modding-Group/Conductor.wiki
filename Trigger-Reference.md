Character & Card Triggers

Conductor adds new `CharacterTrigger` and `CardTrigger` types, along with hidden silent event triggers for listening to internal unit state changes.

To reference a Conductor trigger in JSON, specify the `@`-prefixed ID along with `"mod_reference": "Conductor"`:

```json
"trigger": {
  "id": "@Vengeance",
  "mod_reference": "Conductor"
}
```

---

## Card Triggers

- **`@Junk`** (**Junk**)
  - **Description:** Triggers when a card (other than this one) is discarded during your turn.

---

## Character Triggers

- **`@Absolve`** (**Absolve**)
  - **Description:** Triggers when you purge a **Blight** or **Scourge** (`Junk`) card on the floor.
  - **Parameters:**
    - `paramInt`: `1` if the card was a Scourge, `0` if it was a Blight.
    - `paramInt2`: `0`
- **`@Accursed`** (**Accursed**)
  - **Description:** Triggers when a **Blight** or **Scourge** is played or discarded by an effect on the floor during your turn.
  - **Parameters:**
    - `paramInt`: `1` if the card was a Scourge, `0` if it was a Blight.
    - `paramInt2`: `1` if the card was played, `0` if it was discarded.

- **`@Binder`** (**Binder**)
  - **Description:** Triggers when Equipment is attached to any opposing unit.
- **`@Divination`** (**Divination**)
  - **Description:** Triggers when the deck is shuffled.
- **`@Encounter`** (**Encounter**)
  - **Description:** Triggers when this unit encounters another allied unit (triggers once per other allied unit when spawned or when relocating to a new floor).
  - **Parameters:**
    - `paramInt`: Number of allied units in the room.
    - `paramInt2`: `0` if triggered as a result of spawning, `1` if triggered by relocating.
    - `overrideTargetCharacter`: The other allied unit encountered.
- **`@Evoke`** (**Evoke**)
  - **Description:** Triggers when any unit or room ability is activated on this floor.
  - **Parameters:**
    - `paramInt`: `1` if this unit activated the ability, `0` otherwise.
    - `paramInt2`: `1` if the activated ability was a room ability, `0` if it was a unit ability.
    - `overrideTargetCharacter`: The character that activated the ability.
- **`@FollowUp`** (**Follow-up**)
  - **Description:** Triggers when an opposing unit is directly hit by an allied unit (via direct attack or unit ability, excluding spells and status effects). Does not trigger for the attacking unit itself.
  - **Parameters:**
    - `paramInt`: Original damage dealt before shields and Titanskin.
    - `paramInt2`: `Damage.Type` cast to `int`.
    - `overrideTargetCharacter`: The opposing unit that was damaged.
- **`@Furnish`** (**Furnish**)
  - **Description:** Triggers when a **Room** (`TrainRoomAttachment`) card is played on this floor.
- **`@Junk`** (**Junk**)
  - **Description:** Triggers when any card is discarded on the floor by an effect before the end of turn.
  - **Parameters:**
    - `paramInt`: Remaining hand space (`MaxHandSize - NumCardsInHand`).
    - `paramInt2`: The discarded card's `CardType` cast to `int`.
- **`@Penance`** (**Penance**)
  - **Description:** Triggers when a **Blight** or **Scourge** is played on the floor.
  - **Parameters:**
    - `paramInt`: `1` if the card was a Scourge, `0` if it was a Blight.
    - `paramInt2`: Always `1`.
- **`@Resonance`** (**Resonance**)
  - **Description:** Triggers when the Pyre takes damage.
  - **Parameters:**
    - `paramInt`: Damage dealt to the Pyre.
    - `paramInt2`: Remaining Pyre HP.
- **`@Vanish`** (**Vanish**)
  - **Description:** Triggers when an **Ephemeral** card is played or discarded by an effect on this floor.
- **`@Vengeance`** (**Vengeance**)
  - **Description:** Triggers when an allied unit takes damage from any source.
  - **Parameters:**
    - `paramInt`: Original damage dealt before shields and Titanskin.
    - `paramInt2`: `Damage.Type` cast to `int`.
    - `overrideTargetCharacter`: The allied unit that was damaged.

---

## Hidden Event Triggers

These triggers have `"hidden": true` and act as silent internal event listeners. When using them in JSON, set `"hide_visual_and_ignore_silence": true` on the `CharacterTrigger` definition so they execute silently without displaying trigger callouts or being blocked by Silence.

- **`@OnBuffed`**
  - **Description:** Fires when a positive status effect (`DisplayCategory.Positive`) is applied to the unit.
  - **Parameters:**
    - `paramString`: The `statusId` of the buff applied.
    - `paramInt`: Number of distinct buffs currently on the unit.
    - `paramInt2`: Total stack count of `statusId` on the unit.
- **`@OnDebuffed`**
  - **Description:** Fires when a negative status effect (`DisplayCategory.Negative`) is applied to the unit.
  - **Parameters:**
    - `paramString`: The `statusId` of the debuff applied.
    - `paramInt`: Number of distinct debuffs currently on the unit.
    - `paramInt2`: Total stack count of `statusId` on the unit.