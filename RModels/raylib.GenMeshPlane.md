Generate plane mesh (with subdivisions)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|width | 1.0 | |
|length | 1.0 | |
|resX | 1 | |
|resZ | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "GenMeshPlane"
mesh = raylib.GenMeshPlane(4, 4, 4, 4)
model = raylib.LoadModelFromMesh(mesh)
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawModel model, [0,0,0], 1.0, raylib.GRAY
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.UnloadModel model
raylib.CloseWindow
```
