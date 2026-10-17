Get the default font

## Parameters

None.

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Get the built-in default font and use it to draw text
font = raylib.GetFontDefault
raylib.DrawTextEx font, "Default font", [10, 10], 20, 1, raylib.WHITE
```
