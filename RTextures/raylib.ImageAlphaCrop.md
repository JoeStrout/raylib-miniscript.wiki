Crop image depending on alpha value NOTE: Threshold is defined as a percentage: 0.0f -> 1.0f

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|threshold |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
// Crop away all transparent border pixels (threshold 10%)
raylib.ImageAlphaCrop img, 0.1
raylib.ExportImage img, "sprite_cropped.png"
raylib.UnloadImage img
```
