Set the lowest level of raylib log message to print: LOG_ALL, LOG_TRACE, LOG_DEBUG, LOG_INFO (the default), LOG_WARNING, LOG_ERROR, LOG_FATAL or LOG_NONE

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|logLevel |  | |

## Return value

None.

## Notes

## Example

```miniscript
// Suppress INFO messages; show only WARNING, ERROR, and FATAL
raylib.SetTraceLogLevel raylib.LOG_WARNING
```
