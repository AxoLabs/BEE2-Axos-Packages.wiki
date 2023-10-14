## Please note: This page pertains documentation regarding an outdated version of the package. This documentation does NOT apply to Schrödinger's cubes in versions 1.9.2 and after. If you are still using an older version of the package, it is highly recommended that you update to a newer version.
This page contains a detailed explanation of how the reimplementation of Schrödinger's cubes in this package works, and how it differs from the ones cut from the base game.
## A list of what each item property they have does
|Item property|Unchecked|Checked|Notes|
|-|-|-|-|
|`Start reversed`|The cube is a 'catcher' cube.|The cube is an 'emitter' cube.|More info on those can be found below.|
|`Start enabled`|The dropper requires an input to activate it to dispense a cube.|A cube will be automatically dropped upon loading the map.|
|`Start active`|The dropper will not automatically deliver a new cube should the present one be destroyed.|Should the cube be destroyed, the dropper will  automatically dispense a new one.|Disabling this on catcher cube droppers and allowing the player to rapidly re-trigger the dropper can yield strange results. This will be fixed in the foreseeable future.|
- **Cube type** allows you to link catcher cubes and emitter cubes together - Catcher cubes will activate all emitter cubes with the same cube type. As an example, a catcher cube with the cube type set to **companion** will activate all emitter cubes with the cube type set to **companion**, but **not** ones with a different cube type.
## Catcher cubes and emitter cubes
Due to some limitations, this reimplementation of Schrödinger's cubes is split into 'catcher' and 'emitter' cubes.
- **Catcher cubes** are the ones the laser goes into - After a laser hits them, they'll activate all emitter cubes with a corresponding cube type in the map. They are noticeably darker than emitter cubes.
- **Emitter cubes** are the ones the laser goes out of. When activated by any catcher cube with a corresponding cube type, they'll begin emitting a laser. They are noticeably less dark that catcher cubes. In version prior to 1.9, they could also be used as a standard reflector cube.

In order to make it possible to distinguish between sets of linked Schrödinger's cubes, depending on what the **cube type** is set to, a part of the cube gets tinted. Linked cubes will have corresponding colors.
|Cube type|Colour|
|-|-|
|Weighted|Red|
|Companion|Green|
|Reflective|Blue|
|Sphere|Purple|
|Franken|Yellow|
## How they differ from the base game ones
|Base Portal 2|My reimplementation|
|-|-|
|Fizzling one will fizzle the other as well.|Fizzling one will have no effect on the other.|
|Covering one in gel will cover the other in gel as well.|Covering one in gel will not affect the other cube.|
|It doesn't matter which cube the laser will hit, it'll come out of the other.|They are split into the aforementioned catcher and emitter cubes.|
|Can't be linked.|Can be linked to a certain extent.|
|Can't reflect lasers.|Prior to 1.9, emitter cubes could reflect lasers.|