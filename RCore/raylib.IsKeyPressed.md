Check if a key has been pressed once

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|key |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Key Pressed Demo"
count = 0
while not raylib.WindowShouldClose
    if raylib.IsKeyPressed(raylib.KEY_SPACE) then count = count + 1
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    raylib.DrawText "Space presses: " + count, 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
