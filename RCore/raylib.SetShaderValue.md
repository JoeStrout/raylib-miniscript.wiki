Set shader uniform value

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
