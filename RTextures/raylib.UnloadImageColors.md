Unload color data loaded with LoadImageColors()

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|colors |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
colors = raylib.LoadImageColors(img)
print "Pixel count: " + colors.len
raylib.UnloadImageColors(colors)
raylib.UnloadImage(img)
```
