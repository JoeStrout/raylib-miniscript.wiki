Get the rectangle bounding the image's non-transparent pixels; threshold is an alpha level from 0.0 to 1.0

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|threshold |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
// Get the bounding rectangle of non-transparent pixels (threshold 10%)
rec = raylib.GetImageAlphaBorder(img, 0.1)
print "content rect: " + rec.x + "," + rec.y + " " + rec.width + "x" + rec.height
raylib.UnloadImage img
```
