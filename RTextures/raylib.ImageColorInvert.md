Modify image color: invert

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
raylib.ImageColorInvert img
raylib.ExportImage img, "photo_inverted.png"
raylib.UnloadImage img
```
