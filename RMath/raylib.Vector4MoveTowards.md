Move vector v towards target by at most maxDistance

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0, 0] | |
|target | [0, 0, 0, 0] | |
|maxDistance | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [0, 0, 0, 0]
target = [0, 0, 0, 10]
result = raylib.Vector4MoveTowards(v, target, 3)
print result  // [0, 0, 0, 3]
```
