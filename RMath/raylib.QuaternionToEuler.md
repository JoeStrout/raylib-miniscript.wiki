Get the Euler angles equivalent to quaternion (roll, pitch, yaw) NOTE: Angles are returned in a Vector3 struct in radians

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q | QuaternionIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
q = raylib.QuaternionFromAxisAngle([0,1,0], 45*(pi/180))
euler = raylib.QuaternionToEuler(q)
// euler is [roll, pitch, yaw] in radians
```
