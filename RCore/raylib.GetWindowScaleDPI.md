Get window scale DPI factor for current monitor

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
