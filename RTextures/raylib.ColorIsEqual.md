Check if two colors are equal

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|col1 |  | |
|col2 |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
equal = raylib.ColorIsEqual(raylib.RED, raylib.RED)
print equal  // 1 (true)
notEqual = raylib.ColorIsEqual(raylib.RED, raylib.BLUE)
print notEqual  // 0 (false)
```
