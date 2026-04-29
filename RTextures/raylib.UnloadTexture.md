Unload texture from GPU memory (VRAM)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|texture |  | |

## Return value

None.

## Notes

## Example

```miniscript
tex = raylib.LoadTexture("sprite.png")
raylib.DrawTexture(tex, 0, 0, raylib.WHITE)
// Free GPU memory when texture is no longer needed
raylib.UnloadTexture(tex)
```
