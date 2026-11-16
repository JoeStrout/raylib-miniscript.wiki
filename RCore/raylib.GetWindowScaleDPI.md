Get window scale DPI factor for current monitor, as a map with x and y. Not supported on web

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
raylib.InitWindow 800, 600, "DPI Demo"
dpi = raylib.GetWindowScaleDPI
print "DPI scale: " + dpi[0] + " x " + dpi[1]
raylib.CloseWindow
```
