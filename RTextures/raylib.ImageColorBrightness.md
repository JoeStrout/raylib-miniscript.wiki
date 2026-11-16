Modify image color: brightness (-255 to 255)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|brightness |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("photo.png")
// Increase brightness by 50 steps
raylib.ImageColorBrightness img, 50
raylib.ExportImage img, "photo_bright.png"
raylib.UnloadImage img
```
