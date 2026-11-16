Get the pixel colors of an image as a list of colors, row by row from the top-left

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
colors = raylib.LoadImageColors(img)
print "First pixel: " + colors[0]
raylib.UnloadImageColors colors
raylib.UnloadImage img
```
