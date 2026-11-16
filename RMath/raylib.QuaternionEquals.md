Return true (1) if two quaternions are almost equal (within a small relative tolerance), else false (0)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|p | QuaternionIdentity | |
|q | QuaternionIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
q1 = raylib.QuaternionIdentity
q2 = raylib.QuaternionIdentity
print raylib.QuaternionEquals(q1, q2)  // 1 (true)

q3 = raylib.QuaternionFromAxisAngle([0,1,0], 45*(pi/180))
print raylib.QuaternionEquals(q1, q3)  // 0 (false)
```
