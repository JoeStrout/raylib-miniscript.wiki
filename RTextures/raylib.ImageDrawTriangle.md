Draw triangle within an image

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
// Draw a red triangle
raylib.ImageDrawTriangle img, [64, 0], [127, 127], [0, 127], raylib.RED
raylib.ExportImage img, "triangle.png"
raylib.UnloadImage img
```
