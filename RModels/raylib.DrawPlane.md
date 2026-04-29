Draw a plane

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|centerPos |  | |
|size | [1, 1] | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "DrawPlane"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawPlane [0,0,0], [10,10], raylib.GRAY
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.CloseWindow
```
