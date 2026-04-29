Unload image from CPU memory (RAM)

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
tex = raylib.LoadTextureFromImage(img)
// Free CPU-side image data once uploaded to GPU
raylib.UnloadImage(img)
```
