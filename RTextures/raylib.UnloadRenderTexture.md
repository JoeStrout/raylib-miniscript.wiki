Unload render texture from GPU memory (VRAM)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|target |  | |

## Return value

None.

## Notes

## Example

```miniscript
rt = raylib.LoadRenderTexture(800, 600)
raylib.BeginTextureMode(rt)
raylib.ClearBackground(raylib.BLACK)
raylib.EndTextureMode
// Release GPU resources when done
raylib.UnloadRenderTexture(rt)
```
