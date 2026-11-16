Set shader uniform array value: value is a list of numbers, a list of vectors/colors, or RawData. count is the number of elements (0 means infer from the list)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |
|locIndex |  | |
|value |  | |
|uniformType | SHADER_UNIFORM_FLOAT | |
|count | 0 | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader(null, "shaders/lights.glsl")
loc = raylib.GetShaderLocation(shader, "lightPos")
positions = [100.0, 200.0, 300.0, 400.0]
raylib.SetShaderValueV shader, loc, positions, raylib.SHADER_UNIFORM_VEC2, 2
```
