Generate all mipmap levels for an image (in place); the image's pixel data grows to include them. Works with power-of-two and other sizes

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|image |  | |

## Return value

None.

## Notes

## Example

```miniscript
img = raylib.LoadImage("sprite.png")
// Generate all mipmap levels in image data
raylib.ImageMipmaps img
tex = raylib.LoadTextureFromImage(img)
raylib.UnloadImage img
raylib.UnloadTexture tex
```
