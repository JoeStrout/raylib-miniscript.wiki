Get screen space position for a 3D world space position, within a viewport of the given width and height (0 means the screen width/height); useful for texture drawing

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|position |  | |
|camera |  | |
|width | 0 | |
|height | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "World To Screen Ex Demo"
cam = {position:[0,5,10], target:[0,0,0], up:[0,1,0], fovy:45, projection:raylib.CAMERA_PERSPECTIVE}
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    raylib.BeginMode3D cam
    raylib.DrawGrid 10, 1
    raylib.EndMode3D
    screenPos = raylib.GetWorldToScreenEx([0,0,0], cam, 800, 600)
    raylib.DrawCircle screenPos[0], screenPos[1], 8, color.green
    raylib.EndDrawing
end while
raylib.CloseWindow
```
