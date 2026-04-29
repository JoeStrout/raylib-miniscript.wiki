Draw circle outline within an image (Vector version)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|center |  | |
|radius |  | |
|color |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
raylib.ImageDrawCircleLinesV img, [64, 64], 32, raylib.WHITE
raylib.ExportImage img, "circle_outline_v.png"
raylib.UnloadImage img
```
