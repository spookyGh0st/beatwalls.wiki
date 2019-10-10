[structure](../SpecialWallStructures.md) / [SpecialWallStructure](./index.md)

# SpecialWallStructure

`sealed class SpecialWallStructure`

/ ***||  _ \| ****/ ***|* *|  / \  | |     \ \      / / \  | |   | |   / ***|*   *|  _ \| | | |/ ***|*   *| | | |  _ \| ****/ ***|\_ \| |*) |  *|| |    | |  / _ \ | |      \ \ /\ / / _ \ | |   | |   \_ \ | | | |*) | | | | |     | | | | | | |*) |  *| \_ ***) |  **/| |**| |*** | | /  \| |***    \ V  V /  \| |***| |*** ***) || | |  _ &lt;| |*| | |***  | | | |*| |  _ &lt;| |*** ***) ||****/|*|   |*****\_***|***/*/   \_\_****|    \_/\_/*/   \_\_****|*****|****/ |*| |*| \_\\___/ \___*| |*|  \__*/|*| \_\_****|****/

### Properties

| Name | Summary |
|---|---|
| [name](name.md) | `open val name: String` |
| [wallList](wall-list.md) | `open val wallList: <>` |

### Functions

| Name | Summary |
|---|---|
| [add](add.md) | `fun add(wall: ): Unit`<br>`fun add(wall: Collection<>): Unit` |
| [remove](remove.md) | `fun remove(wall: ): Unit`<br>`fun remove(wall: Collection<>): Unit` |

### Inheritors

| Name | Summary |
|---|---|
| [Curve](../-curve/index.md) | Curve Object - when called, creates a example curve`object Curve : `[`SpecialWallStructure`](./index.md) |
| [CyanLine](../-cyan-line/index.md) | draws a line given a centerPoint, an angle and a radius`object CyanLine : `[`SpecialWallStructure`](./index.md) |
| [Helix](../-helix/index.md) | `object Helix : `[`SpecialWallStructure`](./index.md) |
| [Line](../-line/index.md) | Line`object Line : `[`SpecialWallStructure`](./index.md) |
| [RandomBox](../-random-box/index.md) | RandomBox Object - when called, creates a random box with the given amount per tick and the given ticks per beat`object RandomBox : `[`SpecialWallStructure`](./index.md) |
| [RandomNoise](../-random-noise/index.md) | gets very small noise in the area -4 .. 4`object RandomNoise : `[`SpecialWallStructure`](./index.md) |
| [SideWave](../-side-wave/index.md) | `object SideWave : `[`SpecialWallStructure`](./index.md) |
| [StairWay](../-stair-way/index.md) | creates normal stairways`object StairWay : `[`SpecialWallStructure`](./index.md) |
| [Text](../-text/index.md) | writes default text from the custom WallStructures. Currently only A-Z supported`object Text : `[`SpecialWallStructure`](./index.md) |
