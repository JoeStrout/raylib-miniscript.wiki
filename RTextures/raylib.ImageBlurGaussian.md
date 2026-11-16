Apply Gaussian blur (box blur approximation) to image

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |
|blurSize |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("photo.png")
// Apply a blur with radius 4
raylib.ImageBlurGaussian img, 4
raylib.ExportImage img, "photo_blurred.png"
raylib.UnloadImage img
```
