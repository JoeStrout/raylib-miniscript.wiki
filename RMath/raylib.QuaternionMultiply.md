Calculate two quaternion multiplication

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q1 | QuaternionIdentity | |
|q2 | QuaternionIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// Combine a 45° Y rotation with a 30° X rotation
q1 = raylib.QuaternionFromAxisAngle([0,1,0], 45*(pi/180))
q2 = raylib.QuaternionFromAxisAngle([1,0,0], 30*(pi/180))
combined = raylib.QuaternionMultiply(q1, q2)
```
