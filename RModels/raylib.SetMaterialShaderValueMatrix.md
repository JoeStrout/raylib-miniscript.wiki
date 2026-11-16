Set a matrix uniform in a material's shader

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |
|locIndex |  | |
|mat |  | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader("vert.glsl", "frag.glsl")
mat = raylib.LoadMaterialDefault
raylib.SetMaterialShader mat, shader
loc = raylib.GetMaterialShaderLocation(mat, "myMatrix")
raylib.SetMaterialShaderValueMatrix mat, loc, raylib.MatrixIdentity
raylib.UnloadMaterial mat
raylib.UnloadShader shader
```
