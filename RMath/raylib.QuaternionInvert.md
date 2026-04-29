Invert provided quaternion

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q | QuaternionIdentity | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
q = raylib.QuaternionFromAxisAngle([0,1,0], 45*(pi/180))
inv = raylib.QuaternionInvert(q)
// Multiplying q by inv gives the identity quaternion
```
