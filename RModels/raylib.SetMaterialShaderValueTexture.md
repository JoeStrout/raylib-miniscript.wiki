Set a sampler2D uniform in a material's shader to a texture

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |
|locIndex |  | |
|texture |  | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader("vert.glsl", "frag.glsl")
mat = raylib.LoadMaterialDefault
raylib.SetMaterialShader mat, shader
tex = raylib.LoadTexture("detail.png")
loc = raylib.GetMaterialShaderLocation(mat, "detailTex")
raylib.SetMaterialShaderValueTexture mat, loc, tex
raylib.UnloadMaterial mat
raylib.UnloadTexture tex
raylib.UnloadShader shader
```
