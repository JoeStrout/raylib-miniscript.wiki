Does nothing; provided for compatibility (LoadImagePalette returns an ordinary list)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|palette |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
palette = raylib.LoadImagePalette(img, 256)
print "Colors in palette: " + palette.len
raylib.UnloadImagePalette palette
raylib.UnloadImage img
```
