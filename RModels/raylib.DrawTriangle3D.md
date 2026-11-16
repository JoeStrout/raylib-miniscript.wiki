Draw a color-filled triangle (vertices in counter-clockwise order!)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 |  | |
|v2 |  | |
|v3 |  | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "DrawTriangle3D"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawGrid 10, 1.0
    raylib.DrawTriangle3D [-1,0,0], [0,2,0], [1,0,0], raylib.RED
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.CloseWindow
```
