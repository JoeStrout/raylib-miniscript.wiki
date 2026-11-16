Get the quaternion equivalent to Euler angles (in radians): pitch (about X), yaw (about Y) and roll (about Z). Rotation order is ZYX

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|pitch | 0 | |
|yaw | 0 | |
|roll | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
// 30° pitch, 45° yaw, 0° roll (in radians)
q = raylib.QuaternionFromEuler(30*(pi/180), 45*(pi/180), 0)
```
