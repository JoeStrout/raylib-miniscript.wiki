Draw circle within an image (Vector version)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|center | [100, 100] | |
|radius | 32 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
raylib.ImageDrawCircleV img, [64, 64], 32, raylib.RED
raylib.ExportImage img, "circle_v.png"
raylib.UnloadImage img
```
