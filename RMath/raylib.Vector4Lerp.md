Calculate linear interpolation between two vectors

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v1 | [0, 0, 0, 0] | |
|v2 | [0, 0, 0, 0] | |
|amount | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v1 = [0, 0, 0, 0]
v2 = [10, 20, 30, 40]
result = raylib.Vector4Lerp(v1, v2, 0.5)
print result  // [5, 10, 15, 20]
```
