Set monitor for the current window. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|monitor |  | |

## Return value

None.

## Notes

## Example

```miniscript
// Move the window to the second monitor (index 1)
if raylib.GetMonitorCount >= 2 then
    raylib.SetWindowMonitor 1
end if
```
