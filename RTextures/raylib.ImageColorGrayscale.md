Modify image color: grayscale

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("photo.png")
raylib.ImageColorGrayscale img
raylib.ExportImage img, "photo_gray.png"
raylib.UnloadImage img
```
