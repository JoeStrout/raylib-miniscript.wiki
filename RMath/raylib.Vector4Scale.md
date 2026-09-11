Scale vector components by value (multiply)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0, 0] | |
|scale | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [1, 2, 3, 4]
result = raylib.Vector4Scale(v, 3)
print result  // [3, 6, 9, 12]
```
