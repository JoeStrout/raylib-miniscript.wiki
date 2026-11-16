Load shader from files and bind default locations. If a filename is empty, the default vertex/fragment shader is used. Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|vsFileName | "" | |
|fsFileName | "" | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Load a custom fragment shader (use null for default vertex shader)
shader = raylib.LoadShader(null, "shaders/glow.glsl")
// ... use shader in draw calls ...
raylib.UnloadShader shader
```
