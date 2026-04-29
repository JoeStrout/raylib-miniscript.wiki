SetMaterialShader

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |
|shader |  | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader("vert.glsl", "frag.glsl")
mat = raylib.LoadMaterialDefault
raylib.SetMaterialShader mat, shader
// mat now uses the custom shader for rendering
raylib.UnloadMaterial mat
raylib.UnloadShader shader
```
