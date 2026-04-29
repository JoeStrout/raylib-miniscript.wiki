Flip image horizontally

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
raylib.ImageFlipHorizontal img
raylib.ExportImage img, "sprite_flipped_h.png"
raylib.UnloadImage img
```
