Set up automation event list to record to (null to clear). Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|list | null | |

## Return value

None.

## Notes

## Example

```miniscript
list = raylib.LoadAutomationEventList("")
raylib.SetAutomationEventList list
raylib.StartAutomationEventRecording
```
