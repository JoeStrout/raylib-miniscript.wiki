Calculate linear interpolation between two quaternions

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q1 | QuaternionIdentity | |
|q2 | QuaternionIdentity | |
|amount | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
q1 = raylib.QuaternionIdentity
q2 = raylib.QuaternionFromAxisAngle([0,1,0], 90*(pi/180))
half = raylib.QuaternionLerp(q1, q2, 0.5)
```
