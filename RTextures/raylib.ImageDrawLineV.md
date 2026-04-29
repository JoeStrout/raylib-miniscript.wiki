Draw line within an image (Vector version)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|start | [0, 0] | |
|end | [0, 0] | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
raylib.ImageDrawLineV img, [0, 0], [127, 127], raylib.WHITE
raylib.ExportImage img, "line_v.png"
raylib.UnloadImage img
```
