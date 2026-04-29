Get a Color struct from hexadecimal value

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|hexValue |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Build a color from a packed hex integer (RGBA)
c = raylib.GetColor(0xFF0000FF)
print c  // opaque red
```
