Load automation events list from file, NULL for empty list, capacity = MAX_AUTOMATION_EVENTS

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName | String() | |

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
