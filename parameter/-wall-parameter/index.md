[parameter](../index.md) / [WallParameter](./index.md)

# WallParameter

`class WallParameter`

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `WallParameter()` |

### Properties

| Name | Summary |
|---|---|
| [beat](beat.md) | The beat offset moves the structure forwards/backwards, leave empty`val beat: <ERROR CLASS>` |
| [extendX](extend-x.md) | extends all values to x value`val extendX: <ERROR CLASS>` |
| [extendY](extend-y.md) | extends all values to y value`val extendY: <ERROR CLASS>` |
| [extendZ](extend-z.md) | extends all values to Z value`val extendZ: <ERROR CLASS>` |
| [fast](fast.md) | changes the Wall to a fast Wall`val fast: <ERROR CLASS>` |
| [fuckUp](fuck-up.md) | fucks up the wall`val fuckUp: <ERROR CLASS>` |
| [hyper](hyper.md) | changes the Wall to a hyper Wall`val hyper: <ERROR CLASS>` |
| [mirror](mirror.md) | mirrors the wallStructure to the other Side`val mirror: <ERROR CLASS>` |
| [noDuplicate](no-duplicate.md) | Set This option, to duplicate to not duplicate the Wall when using mirror`val noDuplicate: <ERROR CLASS>` |
| [pointMirror](point-mirror.md) | point mirrors the wall on the to x=0, y=2`val pointMirror: <ERROR CLASS>` |
| [repeat](repeat.md) | repeat the given Structure the given amount of times ( -r 4 creates 4 Structures)`val repeat: <ERROR CLASS>` |
| [repeatGap](repeat-gap.md) | If repeat is set, this changes the created Gap. default: 1.0`val repeatGap: <ERROR CLASS>` |
| [scale](scale.md) | scales the duration, for example -s 2 Scales all Walls to 2 times the duration. default:1`val scale: <ERROR CLASS>` |
| [split](split.md) | splitts the wall to the given amount`val split: <ERROR CLASS>` |
| [time](time.md) | If this is set, this Times the Structure by moving it forward according to the njsoffset.`val time: <ERROR CLASS>` |
| [verticalMirror](vertical-mirror.md) | mirrors the wallstructur horizontal on y=2`val verticalMirror: <ERROR CLASS>` |
| [verticalScale](vertical-scale.md) | scales all walls horizontally. use with -S. default: 1`val verticalScale: <ERROR CLASS>` |

### Functions

| Name | Summary |
|---|---|
| [parseWalls](parse-walls.md) | `fun parseWalls(list: List<<ERROR CLASS>>): List<<ERROR CLASS>>` |
| [run](run.md) | `fun run(): Unit` |
