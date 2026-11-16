Load a model (meshes and materials) from a file. Returns null on failure

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
raylib.InitWindow 800, 600, "LoadModel"
model = raylib.LoadModel("model.obj")
if raylib.IsModelValid(model) then
    while not raylib.WindowShouldClose
        raylib.BeginDrawing
        raylib.ClearBackground raylib.RAYWHITE
        raylib.BeginMode3D camera
        raylib.DrawGrid 10, 1.0
        raylib.DrawModel model, [0,0,0], 1.0, raylib.WHITE
        raylib.EndMode3D
        raylib.EndDrawing
    end while
end if
raylib.UnloadModel model
raylib.CloseWindow
```
