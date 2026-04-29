Ends 2D mode with custom camera

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
cam = {offset:[0,0], target:[0,0], rotation:0, zoom:1}
raylib.BeginDrawing
raylib.ClearBackground raylib.BLACK
raylib.BeginMode2D cam
// ... draw world-space 2D content ...
raylib.EndMode2D
// ... draw HUD in screen space ...
raylib.EndDrawing
```
