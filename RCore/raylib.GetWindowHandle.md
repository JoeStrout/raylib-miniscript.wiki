Get native window handle, as a number (for display/identification only). Not supported on web

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "Window Handle Demo"
handle = raylib.GetWindowHandle
print "Native window handle: " + handle
raylib.CloseWindow
```
