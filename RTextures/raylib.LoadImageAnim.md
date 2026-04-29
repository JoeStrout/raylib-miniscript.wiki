Load animated image data  - Image.data buffer includes all frames: [image#0][image#1][image#2][...]  - Number of frames is returned through 'frames' parameter  - All frames are returned in RGBA format  - Frames delay data is discarded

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
    raylib.UnloadImage(result.image)
end if
```
