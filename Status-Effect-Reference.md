Conductor provides a set of reusable status effects and interfaces for helping programmers create their own implementations.

To reference a Conductor status effect in JSON (such as in `param_status_effects` arrays on cards or units), specify the `@`-prefixed ID along with `"mod_reference": "Conductor"`:

```json
{
  "status": { 
      "id": "@brambles",
      "mod_reference": "Conductor"
  },
  "count": 2
}
```

---

## Positive Status Effects (Buffs)

- **`@construct`** (**Construct**)
  - **Stackable:** Yes
  - **Effect:** Gain +1 Attack and +1 Health per stack at the end of turn. Stacks remain across turns, gained stats do not persist on death.
- **`@divine_blessing`** (**Divine Blessing**)
  - **Stackable:** Yes
  - **Effect:** Whenever a buff is applied to this unit, it gains an additional +1 stack per stack of Divine Blessing (`@divine_blessing` itself is excluded). Does not Propagate.
- **`@growth`** (**Growth**)
  - **Stackable:** Yes
  - **Effect:** Grants +1 max health per stack.
- **`@heroic`** (**Heroic**)
  - **Stackable:** Yes
  - **Effect:** Allied units gain +1 Attack per stack.
- **`@intangible`** (**Intangible**)
  - **Stackable:** Yes
  - **Effect:** Unit only takes 1 damage any time it is damaged. Decreases each turn.
- **`@smirk`** (**Smirk**)
  - **Stackable:** Yes
  - **Effect:** Grants +5 Attack per stack and enables bonus effects. Removes 1 stack after the unit attacks.

---

## Negative Status Effects (Debuffs)

- **`@brambles`** (**Brambles**)
  - **Stackable:** Yes
  - **Effect:** Unit takes 3 damage per stack whenever it moves. Stacks remain across turns.
- **`@hex`** (**Hex**)
  - **Stackable:** Yes
  - **Effect:** Whenever a debuff is applied to this unit, it gains an additional +1 stack per stack of Hex (`@hex` and `dazed` are excluded). Does not Propagate.
- **`@recoil`** (**Recoil**)
  - **Stackable:** Yes
  - **Effect:** Unit takes 1 damage per stack after attacking. Decreases every turn.
- **`@sparkles`** (**Sparkles**)
  - **Stackable:** Yes
  - **Effect:** Unit takes 1 damage per stack whenever you play a spell on this floor. Stacks do not decrease.

---

## Persistent Status Effects

- **`@hyper`** (**Hyper**)
  - **Stackable:** Yes
  - **Effect:** Unit triggers activate an additional time. Decreases every turn.
- **`@interceptor`** (**Interceptor**)
  - **Stackable:** No
  - **Effect:** Unit intercepts and takes damage on behalf of the units behind it.
- **`@pierce`** (**Skewer**)
  - **Stackable:** Yes
  - **Effect:** Unit's attacks also hit 1 additional unit behind the attacked unit per stack. *(Note: The JSON ID is `@pierce`, while the display name is **Skewer**.)*
- **`@replicate`** (**Replicate**)
  - **Stackable:** Yes
  - **Effect:** The next time this unit is killed, creates 1 copy per stack of Replicate with this unit's upgrades and stat changes applied.

---

## Status Effect Helper Interfaces

Conductor provides several C# interfaces in the `Conductor.Interfaces` namespace that can be implemented on custom `StatusEffectState` classes to hook into common status effect behaviors without writing Harmony patches.

```csharp
using Conductor.Interfaces;
```

---

### `IStatusEffectModifyOtherStatusEffect`

Allows a status effect to modify the number of stacks of another status effect being applied to the unit. For examples implementing the interface see Divine Blessing and Hex.

```csharp
public interface IStatusEffectModifyOtherStatusEffect
{
    int OnOtherStatusEffectBeingAdded(int myStacks, string statusId, int numStacks);
}
```

* **`myStacks`:** Current stack count of this status effect on the unit.
* **`statusId`:** The ID of the status effect being applied.
* **`numStacks`:** The incoming stack count, already modified by Dualism, card traits, and room modifiers.
* **Returns:** The modified number of stacks to apply.

---

### `IStatusEffectChangeAttackingTargetMode`

Allows a status effect to override the unit's attacking `TargetMode` (used by Conductor's **Skewer** status effect, for example).

```csharp
public interface IStatusEffectChangeAttackingTargetMode
{
    int Precedence { get; }
    int Priority { get; }
    TargetMode TargetMode { get; }
}
```

* **`Precedence`:** Determines priority relative to vanilla target-mode overrides (`0`: overrides Sweep, `1`: overrides Sniper).
* **`Priority`:** Tiebreaker across mods when `Precedence` matches; lower values have higher priority (picking a random number is recommended for coordination across mods).
* **`TargetMode`:** The `TargetMode` to use when the unit attacks.

---

### `IStatusEffectModifyTriggerFireCount`

Allows a status effect to add extra activations whenever a character trigger fires on the unit (used by Conductor's **Hyper** status effect, for example).

```csharp
public interface IStatusEffectModifyTriggerFireCount
{
    int GetTriggerFireCount(CharacterTriggerData.Trigger trigger, CharacterTriggerState? triggerStateContext);
}
```

* **`trigger`:** The `CharacterTriggerData.Trigger` type being fired.
* **`triggerStateContext`:** The firing `CharacterTriggerState` instance (nullable).
* **Returns:** The number of *additional* times the trigger should fire.