Get selected monitor position, as a map with x and y. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|monitor | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
pos = raylib.GetMonitorPosition(0)
print "Monitor 0 position: " + pos[0] + ", " + pos[1]
```
