Unload automation events list, leaving it empty. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|list |  | |

## Return value

None.

## Notes

## Example

```miniscript
list = raylib.LoadAutomationEventList("events.csv")
// ... use list ...
raylib.UnloadAutomationEventList list
```
