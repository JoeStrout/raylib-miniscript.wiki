Set shader uniform value for texture

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|shader |  | |
|locIndex |  | |
|texture |  | |

## Return value

None.

## Notes

## Example

```miniscript
shader = raylib.LoadShader(null, "shaders/blend.glsl")
tex = raylib.LoadTexture("mask.png")
loc = raylib.GetShaderLocation(shader, "mask")
raylib.SetShaderValueTexture shader, loc, tex
```
