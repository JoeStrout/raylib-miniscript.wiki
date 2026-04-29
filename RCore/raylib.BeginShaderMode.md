Begin custom shader mode

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader("", "wave.fs")
raylib.BeginDrawing
raylib.ClearBackground(raylib.BLACK)
raylib.BeginShaderMode(shader)
// draw objects affected by shader here
raylib.EndShaderMode
raylib.EndDrawing
raylib.UnloadShader(shader)
```
