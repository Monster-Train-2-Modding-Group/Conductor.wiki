Conductor provides a registry and JSON schema for defining **Unit Essences** like in Monster Train 1. An Essence is a a 1:1 mapping between a `CharacterData` unit and a unique `CardUpgradeData` that represents its essence.

Conductor has JSON schema to specify this mapping along with C# extension methods for querying essence associations at runtime. It is recommended to depend on the EssenceData mod if utilizing essences as that mod brings in essences for units in the base game.

---

## JSON Schema & Configuration

Conductor defines a dedicated schema for registering unit essences in JSON:

```json
{
  "$schema": "https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/Conductor/refs/heads/main/schemas/essences.json",
  "essences": [
    {
      "character": "@MyCustomUnit",
      "upgrade": "@MyCustomUnitEssence"
    }
  ],
  "upgrades": [
    {
      "id": "MyCustomUnitEssence",
      "bonus_damage": 10,
      "bonus_hp": 15
    }
  ]
}
```

### Top-Level Properties

* **`essences`** *(array)*: Defines a 1:1 mapping of characters to their essence upgrades. Each entry requires:
  * **`character`** *(required)*: Reference to the `CharacterData` receiving the essence.
  * **`upgrade`** *(required)*: Reference to a unique `CardUpgradeData` assigned as that character's essence. Each upgrade can only be associated with a single character.
* **`upgrades`** *(optional)*: Standard Trainworks-Reloaded `upgrades` array, allowing you to define the essence `CardUpgradeData` entries inline within the same JSON file.

---

## C# API (`EssenceExtensions`)

Conductor provides extension methods in the `Conductor.Extensions` namespace on `CardUpgradeData`, `CardUpgradeState`, `CharacterData`, and `CharacterState` for inspecting unit essences via `UnitEssenceRegistry`:

```csharp
using Conductor.Extensions;
```

### Inspecting Upgrades

* **`bool IsEssenceUpgrade(this CardUpgradeData upgrade)`**
  * Returns `true` if the `CardUpgradeData` is registered as a Unit Essence in `UnitEssenceRegistry`.
* **`bool IsEssenceUpgrade(this CardUpgradeState upgradeState)`**
  * Convenience overload that checks the underlying `CardUpgradeData` of a `CardUpgradeState`.
* **`CharacterData? GetSourceEssenceCharacter(this CardUpgradeData upgrade)`**
  * Returns the `CharacterData` associated with the given essence `CardUpgradeData`, or `null` if the upgrade is not an essence.
* **`CharacterData? GetSourceEssenceCharacter(this CardUpgradeState upgradeState)`**
  * Convenience overload that retrieves the source `CharacterData` from a `CardUpgradeState`'s underlying upgrade data.

### Inspecting Characters

* **`CardUpgradeData? GetEssence(this CharacterData character)`**
  * Returns the essence `CardUpgradeData` registered for the given `CharacterData`, or `null` if none is assigned.
* **`CardUpgradeData? GetEssence(this CharacterState characterState)`**
  * Convenience overload that retrieves the essence `CardUpgradeData` for a spawned `CharacterState`'s source `CharacterData`.
