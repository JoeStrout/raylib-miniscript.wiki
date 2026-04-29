ExportImageToMemory

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|fileType |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.GenImageColor(32, 32, raylib.BLUE)
data = raylib.ExportImageToMemory(img, ".png")
print "PNG bytes: " + data.len
raylib.UnloadImage img
```
