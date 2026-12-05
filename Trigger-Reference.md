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

---

## Creating Custom Character Triggers (C# API)

Conductor provides extension methods on `CharacterTriggerData.Trigger` in the `Conductor.Extensions` namespace, allowing mods to bind custom triggers to common game events without writing Harmony patches.

```csharp
using Conductor.Extensions;
```

> **Note:** All event-binding extension methods only accept custom `CharacterTriggerData.Trigger` enum values. Calling them on a vanilla trigger logs an error and is ignored.

---

### Event Hook Methods

Each registration method takes a predicate delegate matching the signature:

```csharp
bool DelegateName(TEventParams data, out QueueTriggerParams? outParam)
```

Return `true` to queue the trigger (optionally populating `outParam` to pass custom `FireTriggersData`, `triggerCount`, or other overrides), or `false` to ignore the event. A single custom trigger can be registered across multiple event hooks if needed.

* **`SetToTriggerOnStatusEffectAdded(TriggerOnStatusAddedDelegate func)`**
  * **Hook Point:** `CharacterState.AddStatusEffect` (after the status effect is added to the character).
  * **Params (`TriggerOnStatusAddedParams`):** `Character`, `StatusId`, `NumStacks`, `StatusEffectStack`, `AddParams`, `RoomIndex`, `Room`, `CoreGameManagers`.
* **`SetToTriggerOnStatusEffectRemoved(TriggerOnStatusRemovedDelegate func)`**
  * **Hook Point:** `CharacterState.RemoveStatusEffect` (after the status effect is removed from the character).
  * **Params (`TriggerOnStatusRemovedParams`):** `Character`, `StatusId`, `NumStacks`, `StatusEffectStack`, `RemoveParams`, `RoomIndex`, `Room`, `CoreGameManagers`.
* **`SetToTriggerOnCardPlayed(TriggerOnCardPlayedDelegate func)`**
  * **Hook Point:** `CardManager.FireTriggersForCardPlayed`.
  * **Params (`TriggerOnCardPlayedParams`):** `Character`, `Card`, `RoomIndex`, `Room`, `CharacterThatActivatedAbility`, `CoreGameManagers`.
* **`SetToTriggerOnCardDiscarded(TriggerOnCardDiscardedDelegate func)`**
  * **Hook Point:** `CardManager.DiscardCard` (when discarded as the result of a card effect and the card is not an Infusion card).
  * **Params (`TriggerOnCardDiscardedParams`):** `Character`, `RoomIndex`, `Room`, `DiscardCardParams`, `CoreGameManagers`.
* **`SetToTriggerOnCardPurged(TriggerOnCardPurgedDelegate func)`**
  * **Hook Point:** `CardManager.PurgeCard`.
  * **Params (`TriggerOnCardPurgedParams`):** `Character`, `RoomIndex`, `Room`, `Card`, `WasEphemeral`, `EphemeralCardWasPlayed`, `CoreGameManagers`.
* **`SetToTriggerOnCharacterSpawned(TriggerOnAnotherSpawnDelegate func)`**
  * **Hook Point:** `CharacterState.OnOtherCharacterSpawned` (called when an allied unit is spawned).
  * **Params (`TriggerOnAnotherSpawnParams`):** `Character`, `SpawnedCharacter`, `RoomIndex`, `Room`, `CoreGameManagers`.
* **`SetToTriggerOnCharacterHit(TriggerOnCharacterHitDelegate func)`**
  * **Hook Point:** `CharacterState.ApplyDamage`.
  * **Params (`TriggerOnCharacterHitParams`):** `Character`, `DamagedCharacter`, `OriginalDamage`, `DamageParams`, `RoomIndex`, `Room`, `CoreGameManagers`.
* **`SetToTriggerOnPyreDamage(TriggerOnPyreDamageDelegate func)`**
  * **Hook Point:** `RelicManager.ApplyTowerDamageTakenRelicEffects`.
  * **Params (`TriggerOnPyreDamageParams`):** `Pyre`, `Character`, `Damage`, `DamageParams`, `CoreGameManagers`.

---

### Additional Trigger Configuration Methods

* **`AliasOfTriggerType(CharacterTriggerData.Trigger otherTrigger)`**
  * Registers the custom trigger as an alias of `otherTrigger` (e.g., aliasing a custom trigger to `Rally` or `Incant` so it fires whenever `otherTrigger` does). Use this function to create a copy of a trigger if you intend on modifying it. Do not modify any triggers defined in Conductor!
* **`AllowTriggerToFirePreCharacterTriggerStatus()`**
  * Allows the trigger to fire status effects with the `PreCharacterTrigger` trigger stage even if the unit does not directly own a `CharacterTrigger` of that type.

---

### `QueueTriggerParams` Reference

Optional struct passed via `out QueueTriggerParams?` to customize how `CombatManager.QueueTrigger` executes the trigger:

* **`fireTriggersData` (`CharacterState.FireTriggersData?`):** Passes `paramInt`, `paramInt2`, `paramString`, or `overrideTargetCharacter` to the trigger's effects.
  * `paramInt` is evaluated against `CharacterTriggerData.triggerAtThreshold`.
  * `overrideTargetCharacter` can be targeted in JSON via `@override_target_character` (from Conductor) or `LastAttackedCharacter`.
* **`triggerCount` (`int`, default `1`):** Overrides the base number of times the trigger fires (artifact modifiers such as Ashes of the Fallen are still applied afterward).
* **`dyingCharacter` (`CharacterState?`):** Forwarded to `CardEffectParams.dyingCharacter`.
* **`canAttackOrHeal` (`bool`, default `true`):** Used for `PostCombatHealing` to prevent healing effects.
* **`canFireTriggers` (`bool`, default `true`):** Setting to `false` suppresses trigger execution (Silence/Mute is already handled automatically).

---

Define your custom `CharacterTrigger` IDs in JSON, then retrieve the generated `CharacterTriggerData.Trigger` enum values inside `Roundhouse.WhenReady` via `ctx.GetCharacterTriggerEnum(id)` and chain the event hook methods:

```csharp
// Within your Plugin's Awake() method
Roundhouse.WhenReady(MyPluginInfo.PLUGIN_GUID, ctx =>
{
    // Bind a trigger to a single event
    var onAlliedBuffed = ctx.GetCharacterTriggerEnum("OnBuffed")
        .SetToTriggerOnStatusEffectAdded(OnGainedABuff);

    // Chain multiple event hooks onto a single trigger
    var accursed = ctx.GetCharacterTriggerEnum("Accursed")
        .SetToTriggerOnCardPlayed(OnPlayedBlightOrScourge)
        .SetToTriggerOnCardDiscarded(OnDiscardedBlightOrScourge);
});

// Event function defined within the Plugin class.
private static bool OnGainedABuff(TriggerOnStatusAddedParams data, out QueueTriggerParams? outParam)
{
    if (data.StatusEffectStack.State.GetDisplayCategory() == StatusEffectData.DisplayCategory.Positive)
    {
        outParam = new QueueTriggerParams
        {
            fireTriggersData = new CharacterState.FireTriggersData
            {
                paramString = data.StatusId,
                paramInt = data.NumStacks
            }
        };
        return true;
    }

    outParam = null;
    return false;
}
```