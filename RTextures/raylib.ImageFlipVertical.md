Flip image vertically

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
raylib.ImageFlipVertical img
raylib.ExportImage img, "sprite_flipped_v.png"
raylib.UnloadImage img
```
