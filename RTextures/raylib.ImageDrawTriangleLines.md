Draw triangle outline within an image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|v1 |  | |
|v2 |  | |
|v3 |  | |
|color |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
// Draw just the outline of a triangle
raylib.ImageDrawTriangleLines img, [64, 0], [127, 127], [0, 127], raylib.WHITE
raylib.ExportImage img, "triangle_outline.png"
raylib.UnloadImage img
```
