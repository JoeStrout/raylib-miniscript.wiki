Resize an image (in place) to a new size using nearest-neighbor scaling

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
img = raylib.LoadImage("pixel_art.png")
// Scale up 4x with nearest-neighbor (no blurring)
raylib.ImageResizeNN img, img.width * 4, img.height * 4
raylib.ExportImage img, "pixel_art_4x.png"
raylib.UnloadImage img
```
