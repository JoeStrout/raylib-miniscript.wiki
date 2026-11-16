Load shader from code strings and bind default locations. If a code string is empty, the default vertex/fragment shader is used. Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|vsCode | "" | |
|fsCode | "" | |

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
