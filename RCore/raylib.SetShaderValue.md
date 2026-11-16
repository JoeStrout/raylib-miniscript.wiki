Set shader uniform value. value may be a number, a list of numbers, a vector/color map, or RawData; uniformType is a SHADER_UNIFORM_* constant (default SHADER_UNIFORM_FLOAT)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |
|locIndex |  | |
|value |  | |
|uniformType | SHADER_UNIFORM_FLOAT | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader(null, "shaders/wave.glsl")
loc = raylib.GetShaderLocation(shader, "time")
raylib.SetShaderValue shader, loc, raylib.GetTime, raylib.SHADER_UNIFORM_FLOAT
```
