Draw triangle with interpolated colors within an image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|v1 |  | |
|v2 |  | |
|v3 |  | |
|c1 |  | |
|c2 |  | |
|c3 |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
// Draw a triangle with a different color at each vertex
raylib.ImageDrawTriangleEx img, [64, 0], [127, 127], [0, 127], raylib.RED, raylib.GREEN, raylib.BLUE
raylib.ExportImage img, "triangle_ex.png"
raylib.UnloadImage img
```
