Get the default font, useful to be used with extended parameters

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Get the built-in default font and use it to draw text
font = raylib.GetFontDefault
raylib.DrawTextEx(font, "Default font", [10, 10], 20, 1, raylib.WHITE)
```
