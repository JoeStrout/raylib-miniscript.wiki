Play a recorded automation event. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|event |  | |

## Return value

None.

## Notes

## Example

```miniscript
list = raylib.LoadAutomationEventList("events.csv")
raylib.SetAutomationEventList list
// Play back the first recorded event
raylib.PlayAutomationEvent list.events[0]
raylib.UnloadAutomationEventList list
```
