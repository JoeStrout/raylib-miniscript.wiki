Begin 2D mode with a custom camera: a map with offsetX, offsetY, targetX, targetY, rotation (default 0) and zoom (default 1)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|camera |  | |

## Return value

None.

## Notes

## Example

```miniscript
cam = {offset:[0,0], target:[0,0], rotation:0, zoom:1}
raylib.BeginDrawing
raylib.ClearBackground raylib.RAYWHITE
raylib.BeginMode2D cam
// draw world-space objects here
raylib.EndMode2D
raylib.EndDrawing
```
