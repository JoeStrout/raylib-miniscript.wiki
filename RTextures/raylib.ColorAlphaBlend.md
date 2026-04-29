Get src alpha-blended into dst color with tint

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|dst |  | |
|src |  | |
|tint |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Blend a semi-transparent red over a blue background
dst = raylib.BLUE
src = raylib.ColorAlpha(raylib.RED, 0.5)
blended = raylib.ColorAlphaBlend(dst, src, raylib.WHITE)
print blended
```
