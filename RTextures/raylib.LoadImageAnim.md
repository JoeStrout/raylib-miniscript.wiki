Load animated image data (e.g. GIF). Returns a map with 'image' and 'frames' (the frame count). The image's pixel data holds all frames back to back, in RGBA format; frame delays are discarded. The frames argument is ignored

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |
|frames |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
result = raylib.LoadImageAnim("explosion.gif")
print "Frames: " + result.frames
if raylib.IsImageValid(result.image) then
    raylib.UnloadImage result.image
end if
```
