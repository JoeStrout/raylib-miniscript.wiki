Transform a vector by quaternion rotation

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|v | [0, 0, 0] | |
|q | QuaternionIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
v = [1, 0, 0]
q = [0, 0, 0, 1]   // identity quaternion (no rotation)
result = raylib.Vector3RotateByQuaternion(v, q)
print result  // [1, 0, 0]
```
