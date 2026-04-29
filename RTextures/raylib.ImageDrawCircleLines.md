Draw circle outline within an image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|centerX |  | |
|centerY |  | |
|radius |  | |
|color |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.GenImageColor(128, 128, raylib.BLACK)
raylib.ImageDrawCircleLines img, 64, 64, 32, raylib.WHITE
raylib.ExportImage img, "circle_outline.png"
raylib.UnloadImage img
```
