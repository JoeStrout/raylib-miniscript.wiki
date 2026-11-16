Scale vector to length 1 (a zero vector is returned unchanged)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [3, 4]
result = raylib.Vector2Normalize(v)
print result  // [0.6, 0.8]
```
