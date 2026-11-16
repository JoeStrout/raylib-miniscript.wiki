Crop image (in place) to its non-transparent area; threshold is an alpha level from 0.0 to 1.0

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
