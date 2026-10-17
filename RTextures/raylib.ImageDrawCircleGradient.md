Draw a gradient-filled circle within an image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|center |  | |
|radius |  | |
|inner | WHITE | |
|outer | BLACK | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
raylib.ImageDrawCircleGradient img, [64, 64], 50, raylib.WHITE, raylib.BLACK
raylib.ExportImage img, "glow.png"
raylib.UnloadImage img
```
