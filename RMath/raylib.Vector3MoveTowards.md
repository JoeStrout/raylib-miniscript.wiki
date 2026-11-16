Move vector v towards target by at most maxDistance

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0] | |
|target | [0, 0, 0] | |
|maxDistance | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [0, 0, 0]
target = [0, 10, 0]
result = raylib.Vector3MoveTowards(v, target, 3)
print result  // [0, 3, 0]
```
