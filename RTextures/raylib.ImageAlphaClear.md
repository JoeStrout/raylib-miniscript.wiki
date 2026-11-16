Replace pixels with alpha at or below threshold (0.0 to 1.0) with the given color

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|color |  | |
|threshold |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
// Make pixels with alpha < 10% fully transparent
raylib.ImageAlphaClear img, raylib.BLANK, 0.1
raylib.ExportImage img, "sprite_clean.png"
raylib.UnloadImage img
```
