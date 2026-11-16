Get the distinct colors used in an image, as a list of up to colorCount colors

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|colorCount |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
palette = raylib.LoadImagePalette(img, 256)
print "Unique colors: " + palette.len
raylib.UnloadImagePalette palette
raylib.UnloadImage img
```
