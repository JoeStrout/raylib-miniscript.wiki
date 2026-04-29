Generate all mipmap levels for a provided image NOTE 1: Supports POT and NPOT images NOTE 2: image.data is scaled to include mipmap levels NOTE 3: Mipmaps format is the same as base image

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
