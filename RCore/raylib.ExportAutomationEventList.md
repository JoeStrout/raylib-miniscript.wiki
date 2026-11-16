Export automation events list as text file; returns true on success. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|list |  | |
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
// Save a recorded automation event list to a file
raylib.ExportAutomationEventList eventList, "recording.csv"
```
