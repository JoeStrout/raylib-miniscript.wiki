Set shader uniform value (matrix 4x4)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |
|locIndex |  | |
|mat |  | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader(null, "shaders/transform.glsl")
loc = raylib.GetShaderLocation(shader, "mvp")
mat = raylib.rlGetMatrixModelview
raylib.SetShaderValueMatrix shader, loc, mat
```
