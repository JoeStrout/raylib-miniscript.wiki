Update GPU texture with new pixel data from a RawData. NOTE: pixels must match the texture's format and contain at least as many pixels as the texture

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |
|pixels |  | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
// Build raw RGBA pixel data and push it to the GPU
pixels = char(255) * 4 * tex.width * tex.height  // all white
raylib.UpdateTexture tex, pixels
raylib.UnloadTexture tex
```
