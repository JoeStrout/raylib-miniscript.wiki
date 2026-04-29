Draw a wired cylinder with base at startPos and top at endPos NOTE: It could be also used for pyramid and cone

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|startPos |  | |
|endPos |  | |
|startRadius | 1.0 | |
|endRadius | 1.0 | |
|sides | 16 | |
|color | WHITE | |

## Return value

None.

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "DrawCylinderWiresEx"
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawGrid 10, 1.0
    raylib.DrawCylinderWiresEx [0,0,0], [0,2,0], 0.5, 0.1, 16, raylib.RED
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.CloseWindow
```
