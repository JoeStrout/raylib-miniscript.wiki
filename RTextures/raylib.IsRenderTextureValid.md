Check if a render texture is valid (loaded in GPU)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|target |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
rt = raylib.LoadRenderTexture(800, 600)
if raylib.IsRenderTextureValid(rt) then
    print "Render texture ready"
    raylib.UnloadRenderTexture(rt)
end if
```
