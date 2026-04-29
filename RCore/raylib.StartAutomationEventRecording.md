Start recording automation events (AutomationEventList must be set)

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
list = raylib.LoadAutomationEventList("")
raylib.SetAutomationEventList list
raylib.SetAutomationEventBaseFrame 0
raylib.StartAutomationEventRecording
// ... run game loop to capture events ...
raylib.StopAutomationEventRecording
```
