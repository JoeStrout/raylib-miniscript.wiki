Start recording automation events (an automation event list must be set with SetAutomationEventList). Not supported on web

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
