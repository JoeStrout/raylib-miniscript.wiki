SetMaterialShaderValue

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |
|locIndex |  | |
|value |  | |
|uniformType | SHADER_UNIFORM_FLOAT | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader("vert.glsl", "frag.glsl")
mat = raylib.LoadMaterialDefault
raylib.SetMaterialShader mat, shader
loc = raylib.GetMaterialShaderLocation(mat, "myFloat")
raylib.SetMaterialShaderValue mat, loc, 0.5, raylib.SHADER_UNIFORM_FLOAT
raylib.UnloadMaterial mat
raylib.UnloadShader shader
```
