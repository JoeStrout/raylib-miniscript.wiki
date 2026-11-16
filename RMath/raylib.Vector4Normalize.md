Scale vector to length 1 (a zero vector is returned unchanged)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [0, 3, 4, 0]
result = raylib.Vector4Normalize(v)
print result  // [0, 0.6, 0.8, 0]
```
