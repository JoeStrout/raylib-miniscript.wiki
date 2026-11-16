Subtract a number from each component of quaternion q

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q | QuaternionIdentity | |
|sub | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
q = [0.5, 0.5, 0.5, 1]
result = raylib.QuaternionSubtractValue(q, 0.5)
// Each component of q has 0.5 subtracted from it
```
