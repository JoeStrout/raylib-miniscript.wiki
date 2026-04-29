Copy an image to a new image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.GenImageColor(64, 64, raylib.GREEN)
copy = raylib.ImageCopy(img)
// Modify copy without affecting original
raylib.ImageColorInvert copy
raylib.UnloadImage img
raylib.UnloadImage copy
```
