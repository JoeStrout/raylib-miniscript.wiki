Return true (1) if two vectors are almost equal (within a small relative tolerance), else false (0)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|p | [0, 0, 0] | |
|q | [0, 0, 0] | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
v1 = [1, 2, 3]
v2 = [1, 2, 3]
v3 = [1, 2, 4]
print raylib.Vector3Equals(v1, v2)  // 1 (true)
print raylib.Vector3Equals(v1, v3)  // 0 (false)
```
