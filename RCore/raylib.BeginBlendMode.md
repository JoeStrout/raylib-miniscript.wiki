Begin blending mode (alpha, additive, multiplied, subtract, custom) NOTE: Blend modes supported are enumerated in BlendMode enum

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mode |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.BeginDrawing
raylib.ClearBackground(raylib.BLACK)
raylib.BeginBlendMode(raylib.BLEND_ADDITIVE)
// draw additive sprites here
raylib.EndBlendMode
raylib.EndDrawing
```
