Convert image data (in place) to desired pixel format (a PIXELFORMAT_* value)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|newFormat |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("photo.png")
// Convert to 32-bit RGBA format
raylib.ImageFormat img, raylib.PIXELFORMAT_UNCOMPRESSED_R8G8B8A8
raylib.ExportImage img, "photo_rgba.png"
raylib.UnloadImage img
```
