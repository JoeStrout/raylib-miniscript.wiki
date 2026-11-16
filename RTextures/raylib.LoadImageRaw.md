Load an image from a raw pixel data file, with the given size, pixel format (a PIXELFORMAT_* value), and number of header bytes to skip. Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |
|width |  | |
|height |  | |
|format |  | |
|headerSize |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Load a 64x64 RGBA raw file with no header
img = raylib.LoadImageRaw("pixels.raw", 64, 64, raylib.PIXELFORMAT_UNCOMPRESSED_R8G8B8A8, 0)
if raylib.IsImageValid(img) then
    tex = raylib.LoadTextureFromImage(img)
end if
raylib.UnloadImage img
```
