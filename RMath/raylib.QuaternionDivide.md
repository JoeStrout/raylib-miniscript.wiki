Divide q1 by q2 component-wise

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
q1 = raylib.QuaternionFromAxisAngle([0,1,0], 90*(pi/180))
q2 = raylib.QuaternionFromAxisAngle([0,1,0], 45*(pi/180))
result = raylib.QuaternionDivide(q1, q2)
```
