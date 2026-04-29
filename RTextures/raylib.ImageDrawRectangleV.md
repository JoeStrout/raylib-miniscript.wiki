Draw rectangle within an image (Vector version)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|rec |  | |
|color |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
// position = top-left corner, size = width/height as Vector2
raylib.ImageDrawRectangleV img, [32, 32], [64, 64], raylib.GREEN
raylib.ExportImage img, "rect_v.png"
raylib.UnloadImage img
```
