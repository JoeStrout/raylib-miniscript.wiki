Load shader from code strings and bind default locations

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|vsCode | String() | |
|fsCode | String() | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
fragSrc = raylib.LoadFileText("shaders/blur.glsl")
shader = raylib.LoadShaderFromMemory(null, fragSrc)
raylib.UnloadFileText fragSrc
// ... use shader ...
raylib.UnloadShader shader
```
