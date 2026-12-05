Conductor provides a set of reusable status effects.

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