Normalize provided quaternion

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
q = [0, 0, 0, 5]
n = raylib.QuaternionNormalize(q)
print raylib.QuaternionLength(n)  // 1
```
