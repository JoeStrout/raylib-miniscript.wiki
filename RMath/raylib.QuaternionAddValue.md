Add a number to each component of quaternion q

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q | QuaternionIdentity | |
|add | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
q = [0, 0, 0, 1]
result = raylib.QuaternionAddValue(q, 0.5)
// Each component of q has 0.5 added to it
```
