Register all input events. Not supported on web

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
// In a custom loop that does not use BeginDrawing/EndDrawing:
while not raylib.WindowShouldClose
    raylib.PollInputEvents
    // process input here
end while
```
