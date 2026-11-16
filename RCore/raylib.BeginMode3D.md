Begin 3D mode with a custom camera (Camera3D map)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|camera |  | |

## Return value

None.

## Notes

## Example

```miniscript
cam = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.BeginDrawing
raylib.ClearBackground raylib.RAYWHITE
raylib.BeginMode3D cam
// draw 3D objects here
raylib.EndMode3D
raylib.EndDrawing
```
