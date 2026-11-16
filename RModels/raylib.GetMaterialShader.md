Get the shader a material uses.  The material owns it: UnloadMaterial unloads it

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|material |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
mat = raylib.LoadMaterialDefault
shader = raylib.GetMaterialShader(mat)
print "Shader id: " + shader.id
raylib.UnloadMaterial mat
```
