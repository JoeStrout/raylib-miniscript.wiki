Get native window handle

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
