# Welcome to the **Conductor** Wiki!

[![GitHub Release](https://img.shields.io/github/v/release/Monster-Train-2-Modding-Group/Conductor?color=4CAF50&label=latest)](https://github.com/Monster-Train-2-Modding-Group/Conductor/releases)
[![Trainworks Reloaded](https://img.shields.io/badge/framework-Trainworks--Reloaded-blue?logo=github)](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded)
[![License](https://img.shields.io/github/license/Monster-Train-2-Modding-Group/Conductor?color=lightgrey)](https://github.com/Monster-Train-2-Modding-Group/Conductor/blob/main/LICENSE)

---

## Overview

**Conductor** is a companion framework for [**Trainworks-Reloaded**](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded).  
It extends the **Monster Train 2** modding ecosystem with powerful tools, hooks, and utilities that make creating mods easier and more flexible.

Conductor provides:
- APIs and extension points  
- Quality-of-life helper functions  
- Reusable effects, triggers, and status systems  
- A bridge between **Trainworks** and custom mod logic  

---

## Goals

1. **Simplify mod development**  
   Provide a library of helper functions and abstractions over the Monster Train 2 codebase to reduce common pitfalls.  

2. **Reduce patching complexity**  
   Add hooks to interesting areas of code so modders can avoid writing Harmony patches. Fewer Harmony patches means less of a change of breakages or incompatibility between mods.  

3. **Empower non-programmers**  
   Include reusable effects, triggers, traits/keywords, and status effects that allow creators to build content without extensive coding knowledge.  Additionally new effects can be requested on the #mt2-modding channel on the [Shiny Shoe discord](https://discord.gg/6qBCCMU8vP) channel.

---

## Installation

<details>
<summary><strong>For Players</strong></summary>

If you’re using a mod manager, any mod that depends on **Conductor** will automatically install it when required.  
✅ **No manual setup needed!**

</details>

<details>
<summary><strong>For Mod Developers</strong></summary>

Conductor is included with the [**MT2 Modding Template**](https://github.com/Monster-Train-2-Modding-Group/Mod-Template).

If your template version doesn’t include it, follow these steps:

1. **Add a dependency** in your `thunderstore.toml`:

   ```toml
   [package.dependencies]
   Conductor-Conductor = "0.6.1"
   ```

2. **(Optional)** Add Conductor.MonsterTrain2 as a build dependency in your `.csproj` file:

   ```xml
   <PackageReference Include="Conductor.MonsterTrain2" Version="0.6.*" />
   ```

</details>

---

## See Also

* [Trainworks Reloaded Documentation](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/wiki)
* [MT2 Modding Template](https://github.com/Monster-Train-2-Modding-Group/Mod-Template)
* [Thunderstore Page](https://thunderstore.io/c/monster-train-2/p/Conductor/Conductor/)

---

## Contributing

Conductor is maintained by the **Monster Train 2 Modding Group**.
Contributions, suggestions, and pull requests are always welcome!

If you’d like to get involved:

* Open an issue for bug reports or feature requests.
* Join the discussion on the MT2 Discord [#mt2-modding](https://discord.com/channels/336546996779483136/1377778943674810368) channel.
* Submit PRs for documentation or code improvements.
