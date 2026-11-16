Load automation events list from file, or pass no file name ("") for a new empty list (capacity MAX_AUTOMATION_EVENTS). Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName | "" | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
list = raylib.LoadAutomationEventList("events.csv")
raylib.SetAutomationEventList list
raylib.StartAutomationEventRecording
// ... run game loop ...
raylib.StopAutomationEventRecording
raylib.UnloadAutomationEventList list
```
