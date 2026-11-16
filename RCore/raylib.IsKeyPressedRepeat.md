Check if key has been pressed again (key repeat while held down)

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
raylib.InitWindow 800, 600, "Key Repeat Demo"
count = 0
while not raylib.WindowShouldClose
    if raylib.IsKeyPressedRepeat(raylib.KEY_RIGHT) then count = count + 1
    raylib.BeginDrawing
    raylib.ClearBackground color.white
    raylib.DrawText "Right key (with repeat): " + count, 10, 10, 20, color.black
    raylib.EndDrawing
end while
raylib.CloseWindow
```
