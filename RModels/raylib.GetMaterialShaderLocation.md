Get the location of a uniform in a material's shader, or -1

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |
|uniformName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
shader = raylib.LoadShader("vert.glsl", "frag.glsl")
mat = raylib.LoadMaterialDefault
raylib.SetMaterialShader mat, shader
loc = raylib.GetMaterialShaderLocation(mat, "myUniform")
print "Uniform location: " + loc
raylib.UnloadMaterial mat
raylib.UnloadShader shader
```
