Get shader attribute location

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |
|attribName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
shader = raylib.LoadShader("glsl/custom.vs", "glsl/custom.fs")
loc = raylib.GetShaderLocationAttrib(shader, "vertexColor")
print "Attribute 'vertexColor' at location: " + loc
```
