End blending mode (reset to default: alpha blending)

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
raylib.BeginDrawing
raylib.ClearBackground raylib.BLACK
raylib.BeginBlendMode raylib.BLEND_ADDITIVE
// ... draw additive sprites ...
raylib.EndBlendMode
raylib.EndDrawing
```
