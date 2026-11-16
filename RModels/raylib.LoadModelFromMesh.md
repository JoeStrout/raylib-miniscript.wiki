Load a model from a mesh (e.g. from MakeMesh or GenMeshCube), with a default material. The model takes ownership of the mesh's data: you can go on using the mesh while the model is loaded, but UnloadModel unloads it (and UnloadMesh of it does nothing).  Returns null if the mesh is unloaded or already part of a model

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mesh |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "LoadModelFromMesh"
mesh = raylib.GenMeshSphere(1, 16, 16)
model = raylib.LoadModelFromMesh(mesh)
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawGrid 10, 1.0
    raylib.DrawModel model, [0,1,0], 1.0, raylib.WHITE
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.UnloadModel model
raylib.CloseWindow
```
