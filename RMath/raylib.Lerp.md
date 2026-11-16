Linearly interpolate between start and end; amount 0 gives start, 1 gives end

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|start | 0 | |
|end | 1 | |
|amount | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Interpolate halfway between 0 and 100
mid = raylib.Lerp(0, 100, 0.5)
print mid  // 50
```
