Get selected monitor's current video mode width. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|monitor | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
w = raylib.GetMonitorWidth(0)
print "Primary monitor width: " + w + " px"
```
