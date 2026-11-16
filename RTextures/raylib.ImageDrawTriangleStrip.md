Draw a triangle strip defined by a list of at least 3 points within an image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|points |  | |
|color |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
// Draw two triangles sharing an edge
pts = [[0, 127], [0, 0], [127, 127], [127, 0]]
raylib.ImageDrawTriangleStrip img, pts, raylib.BLUE
raylib.ExportImage img, "strip.png"
raylib.UnloadImage img
```
