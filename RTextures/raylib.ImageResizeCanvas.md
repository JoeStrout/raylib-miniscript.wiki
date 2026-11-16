Resize canvas (in place) and fill new area with color. NOTE: offset is relative to the top-left corner of the original image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|newWidth |  | |
|newHeight |  | |
|offsetX |  | |
|offsetY |  | |
|fill |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
// Add a 16px border of black around the image
raylib.ImageResizeCanvas img, img.width + 32, img.height + 32, 16, 16, raylib.BLACK
raylib.ExportImage img, "sprite_bordered.png"
raylib.UnloadImage img
```
