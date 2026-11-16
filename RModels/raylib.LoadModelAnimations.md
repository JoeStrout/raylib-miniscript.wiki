Load model animations from a file. Returns a list of animations (maps with name, boneCount and keyframeCount), or null on failure; unload with UnloadModelAnimations

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
model = raylib.LoadModel("character.glb")
anims = raylib.LoadModelAnimations("character.glb")
print "Loaded " + anims.len + " animation(s)"
frameCounter = 0
raylib.InitWindow 800, 600, "LoadModelAnimations"
camera = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
while not raylib.WindowShouldClose
    frameCounter = frameCounter + 1
    raylib.UpdateModelAnimation model, anims[0], frameCounter
    raylib.BeginDrawing
    raylib.ClearBackground raylib.RAYWHITE
    raylib.BeginMode3D camera
    raylib.DrawGrid 10, 1.0
    raylib.DrawModel model, [0,0,0], 1.0, raylib.WHITE
    raylib.EndMode3D
    raylib.EndDrawing
end while
raylib.UnloadModelAnimations anims
raylib.UnloadModel model
raylib.CloseWindow
```
