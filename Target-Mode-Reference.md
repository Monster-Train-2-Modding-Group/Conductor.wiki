Conductor adds several custom target modes for units and cards. To reference a Conductor target mode in JSON, specify the `@`-prefixed ID along with `"mod_reference": "Conductor"`:

```json
"target_mode": {
  "id": "@around_self",
  "mod_reference": "Conductor"
}
```

## Positional Target Modes (Relative to Self)

> **Note:** These target modes rely on `selfTarget` and as such are **only valid** for effects executed within a `CharacterTrigger`. Using them in any other place will log a warning and fail to select targets.

- **`@in_front_of_self`**
  - **Scope:** Single Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the single valid unit immediately in front of the triggering unit. No target is selected if the triggering unit is at the front of the room or if no valid target exists in front of it.
- **`@behind_self`**
  - **Scope:** Single Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the single valid unit immediately behind the triggering unit. No target is selected if the triggering unit is at the back of the room or if no valid target exists behind it.
- **`@units_behind_self`**
  - **Scope:** Multi-Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets all valid units positioned behind the triggering unit on the same floor.
- **`@around_self`**
  - **Scope:** Multi-Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the triggering unit (`self`) as well as the valid units immediately in front of and behind it (up to 3 units total).

---

## Positional Target Modes (Multiroom)

- **`@back_in_all_rooms`**
  - **Scope:** Multi-Target (All Rooms)
  - **Card Target Mode:** `Other`
  - **Description:** Targets the back-most unit on each floor matches the specified `target_team`. Respects units with Stasis when determining which unit is at the back.

---

## Stat-Based Target Modes

- **`@highest_attack`**
  - **Scope:** Single Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the valid unit with the highest Attack stat on the current floor. Ties are broken by selecting the front-most unit.
- **`@highest_attack_excluding_self`**
  - **Scope:** Single Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the valid unit with the highest Attack stat on the current floor, excluding the triggering unit (`self`). Ties are broken by selecting the front-most unit. Intended for `CharacterTrigger` effects.
- **`@highest_attack_all_rooms`**
  - **Scope:** Single Target (All Rooms)
  - **Card Target Mode:** `Other`
  - **Description:** Targets the single valid unit with the highest Attack stat across the entire train. Iterates floors from top to bottom and front to back; ties are broken by the first unit encountered in iteration order.
- **`@lowest_attack`**
  - **Scope:** Single Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the valid unit with the lowest Attack stat on the current floor. Ties are broken by selecting the front-most unit.
- **`@lowest_attack_all_rooms`**
  - **Scope:** Single Target (All Rooms)
  - **Card Target Mode:** `Other`
  - **Description:** Targets the single valid unit with the lowest Attack stat across the entire train. Iterates floors from top to bottom and front to back; ties are broken by the first unit encountered in iteration order.
- **`@strongest`**
  - **Scope:** Single Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the valid unit with the highest current HP on the current floor. Ties are broken by selecting the front-most unit.

---

## Card Target Modes

- **`@played_card`**
  
  - **Scope:** Card Target
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the card currently being played or in the case of a CharacterTrigger the current monster card of the triggered character. Useful for applying permanent card upgrades or scaling directly via `CardEffect` without needing a to fire a `CardTrigger` with a `CardTriggerEffect`.

---

## Special Target Modes

- **`@n-units`**
  - **Scope:** Multi-Target (Current Room)
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets up to $N$ valid units in the room from front to back (or back to front).
  - **Usage Requirements:**
    - **In Combat (Attacks):** Used internally by Conductor's `Skewer` status effect (`conductor_pierce`) to hit `stacks + 1` units from the front.
    - **In Cards & Triggers:** Must be placed on a `CardEffectNULL` effect, followed by your actual `CardEffect` using `"target_mode": "last_targeted_characters"`.
      - `param_int`: The number of units ($N$) to target.
      - `param_bool_3`: If `true`, selects $N$ units starting from the **back** of the room instead of the front.
  - **Example JSON:**
    
    ```json
    "effects": [
        {
            "id": "TargetTwoBackUnits",
            "name": "CardEffectNULL",
            "target_mode": {
              "id": "@n-units",
              "mod_reference": "Conductor"
            },
            "target_team_type": "heroes",
            "param_int": 2,
            "param_bool_3": true
        },
        {
            "id": "DamageTargetedUnits",
            "name": "CardEffectDamage",
            "target_mode": "last_targeted_characters",
            "param_int": 10
        }
    ]
    ```
    
- **`@override_target_character`**
  - **Scope:** Single Target
  - **Card Target Mode:** `Targetless`
  - **Description:** Targets the character stored in `CollectTargetsData.overrideTargetCharacter`. Only useful for effects executed inside custom Character Triggers that explicitly populate that field when the trigger fires.

---

## Custom Target Selectors (C# API)

Mods depending on Conductor can implement custom reusable target modes by subclassing `CharacterTargetSelector` or `CardTargetSelector` in the `Conductor.TargetModes` namespace:

- **`CharacterTargetSelector`:**
  - Override `FilterTargets(...)` to pick from pre-filtered valid targets in a single room (when `CollectTargets` returns `false`).
  - Override `CollectTargets(...)` (and return `true`) to gather targets across multiple rooms, calling `ApplyTargetFilters(data, targets)` manually.
  - If `TargetsMultipleRooms` is `true`, you **must** override `CollectPreviewTargets(...)` to populate all characters in the targeted rooms; otherwise, card previews will permanently mutate character state on other floors.
- **`CardTargetSelector`:**
  - Override `PreCollectTargets(...)`, `CollectTargetCards(...)`, or `CollectCards(...)` (for `DeckScreen` targeting) to select custom card targets.
    

> !NOTE
> 
> There is a limit of the number of TargetModes that can exist across all mods, TargetModes should be **highly** reusable, consider making a request for a new TargetMode or making a Pull Request with your new target mode implementation.