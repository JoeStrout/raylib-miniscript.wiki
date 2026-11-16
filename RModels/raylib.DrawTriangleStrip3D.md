Draw a triangle strip defined by a list of points (at least 3)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|points |  | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
points = [[-2,0,0], [-1,2,0], [0,0,0], [1,2,0], [2,0,0]]
raylib.InitWindow 800, 600, "DrawTriangleStrip3D"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawGrid 10, 1.0
    raylib.DrawTriangleStrip3D points, raylib.GREEN
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.CloseWindow
```
