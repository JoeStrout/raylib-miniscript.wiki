Get selected monitor's current video mode height. Not supported on web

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
h = raylib.GetMonitorHeight(0)
print "Primary monitor height: " + h + " px"
```
