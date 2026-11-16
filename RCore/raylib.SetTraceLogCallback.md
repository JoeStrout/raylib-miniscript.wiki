Set custom trace log handler: a function(logLevel, text), or null to restore default logging. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|callback | null | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetTraceLogCallback function(level, text)
    print "[" + level + "] " + text
end function
```
