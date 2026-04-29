Draw rectangle within an image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|rec |  | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
raylib.ImageDrawRectangleRec img, {x:32, y:32, width:64, height:64}, raylib.GREEN
raylib.ExportImage img, "rect_rec.png"
raylib.UnloadImage img
```
