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

Renamed from `ImageDrawTriangleEx` in raylib 6.2.

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
// Draw a triangle with a different color at each vertex
raylib.ImageDrawTriangleGradient img, [64, 0], [0, 127], [127, 127], raylib.RED, raylib.GREEN, raylib.BLUE
raylib.ExportImage img, "triangle_gradient.png"
raylib.UnloadImage img
```
