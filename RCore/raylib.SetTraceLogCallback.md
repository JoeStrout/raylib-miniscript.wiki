Set custom trace log handler: a function(logLevel, text), or null to restore default logging. Refused once sandboxed, and an earlier handler stops receiving messages then; not supported on web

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
