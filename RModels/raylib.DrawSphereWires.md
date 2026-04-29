Draw sphere wires

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|centerPos |  | |
|radius | 1.0 | |
|rings | 16 | |
|slices | 16 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "DrawSphereWires"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawGrid 10, 1.0
    raylib.DrawSphereWires [0,1,0], 1.0, 8, 16, raylib.DARKGRAY
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.CloseWindow
```
