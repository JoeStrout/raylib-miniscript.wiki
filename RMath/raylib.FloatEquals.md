Return true (1) if x and y are almost equal (within a small relative tolerance), else false (0)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|x | 0 | |
|y | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
a = 0.1 + 0.2
b = 0.3
print raylib.FloatEquals(a, b)  // 1 (true — within epsilon)
print raylib.FloatEquals(1.0, 2.0)  // 0 (false)
```
