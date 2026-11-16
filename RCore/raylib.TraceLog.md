Log a message at the given level (LOG_INFO, LOG_WARNING, LOG_ERROR, LOG_DEBUG...)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|logLevel |  | |
|text |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.TraceLog raylib.LOG_INFO, "Score: %d", score
raylib.TraceLog raylib.LOG_WARNING, "Low health!"
```
