Set automation event internal base frame to start recording. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|frame |  | |

## Return value

None.

## Notes

## Example

```miniscript
list = raylib.LoadAutomationEventList("")
raylib.SetAutomationEventList list
raylib.SetAutomationEventBaseFrame 0
raylib.StartAutomationEventRecording
```
