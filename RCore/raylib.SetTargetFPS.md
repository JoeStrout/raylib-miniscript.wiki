Set target FPS (maximum)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fps |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "My Game"
raylib.SetTargetFPS 60
while not raylib.WindowShouldClose
    raylib.BeginDrawing
    raylib.ClearBackground raylib.BLACK
    raylib.EndDrawing
end while
```
