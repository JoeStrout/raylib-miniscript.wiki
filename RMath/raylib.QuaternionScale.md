Scale quaternion by float value

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|q | QuaternionIdentity | |
|mul | 1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
q = raylib.QuaternionIdentity
scaled = raylib.QuaternionScale(q, 2.0)
// Each component multiplied by 2
```
