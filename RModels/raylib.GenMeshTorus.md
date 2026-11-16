Generate torus mesh. The ring's center line has radius size/2; radius (clamped to 0.1-1) is the tube's radius relative to that

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|radius | 1.0 | |
|size | 0.5 | |
|radSeg | 16 | |
|sides | 16 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "GenMeshTorus"
mesh = raylib.GenMeshTorus(0.4, 1, 16, 32)
model = raylib.LoadModelFromMesh(mesh)
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawGrid 10, 1.0
    raylib.DrawModel model, [0,0,0], 1.0, raylib.WHITE
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.UnloadModel model
raylib.CloseWindow
```
