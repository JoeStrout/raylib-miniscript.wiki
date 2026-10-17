Load RGBA texture for rendering (framebuffer)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width | 960 | |
|height | 640 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
rt = raylib.LoadRenderTexture(800, 600)
if raylib.IsRenderTextureValid(rt) then
    raylib.BeginTextureMode rt
    raylib.ClearBackground raylib.BLACK
    raylib.EndTextureMode
end if
raylib.UnloadRenderTexture rt
```
