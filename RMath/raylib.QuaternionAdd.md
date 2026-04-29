Add two quaternions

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
q1 = [0, 0, 0, 1]
q2 = [0.1, 0, 0, 0]
result = raylib.QuaternionAdd(q1, q2)
```
