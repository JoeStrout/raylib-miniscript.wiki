Get current FPS (averaged over recent frames)

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
fps = raylib.GetFPS
raylib.DrawText "FPS: " + fps, 10, 10, 20, raylib.WHITE
```
