Get color with alpha applied, alpha goes from 0.0f to 1.0f

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|color |  | |
|alpha |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Make red 50% transparent
semiRed = raylib.ColorAlpha(raylib.RED, 0.5)
print semiRed  // color with alpha applied
```
