Initialize 2D mode with custom camera (2D)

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
raylib.ClearBackground(raylib.RAYWHITE)
raylib.BeginMode2D(cam)
// draw world-space objects here
raylib.EndMode2D
raylib.EndDrawing
```
