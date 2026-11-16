Resize an image (in place) to a new size, using high-quality bicubic filtering

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|newWidth |  | |
|newHeight |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("photo.png")
// Resize to 128x128 using bicubic filtering
raylib.ImageResize img, 128, 128
raylib.ExportImage img, "photo_128.png"
raylib.UnloadImage img
```
