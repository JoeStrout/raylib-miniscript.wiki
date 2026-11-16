Clamp value to the range [min, max]

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|value | 0 | |
|min | 0 | |
|max | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
speed = 15
speed = raylib.Clamp(speed, 0, 10)
print speed  // 10
```
