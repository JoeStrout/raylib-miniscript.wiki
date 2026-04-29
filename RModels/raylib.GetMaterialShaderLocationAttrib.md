GetMaterialShaderLocationAttrib

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |
|attribName |  | |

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
loc = raylib.GetMaterialShaderLocationAttrib(mat, "vertexTexCoord2")
print "Attrib location: " + loc
raylib.UnloadMaterial mat
raylib.UnloadShader shader
```
