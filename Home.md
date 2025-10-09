# Welcome to the Conductor wiki!

## Overview

Conductor is a companion framework to [Trainworks-Reloaded](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded). Conductor is a modding library filled with additional tech that expands what you can build and create with Monster Train 2. Conductor also provides many utility QoL library functions to make implementing new tech as seamless as possible.

## Goals

1. Provide a library of functions over the Monster Train 2 codebase to make it easier to implement new tech and prevents common gotchas.
2. Add hooks to interesting areas of code, so that modders won't need to use Harmony patches.
3. Providing a library of reusable custom effects, triggers, traits/keywords, and status effects so that non-programmers can easily build stuff without coding knowledge.

## Installation

### For end users who just want to enjoy mods

Using a mod manager if a mod depends on Conductor it will be pulled anatomically from a mod manager.

### For mod developers

Conductor should be included in the [MT2 Modding Template](https://github.com/Monster-Train-2-Modding-Group/Mod-Template)

If it is not (due to getting an earlier version of the template mentioned above)

1. Add a Conductor install dependency to your `thunderstore.toml` under [package.dependencies]
`Conductor-Conductor ="0.1.9"`
2. If you need to use Conductor as a build dependency in your project's csproj file. (Not available yet)
`<PackageReference Include="Conductor" Version="0.1.9" />`