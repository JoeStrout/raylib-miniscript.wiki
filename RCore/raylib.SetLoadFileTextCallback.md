Set custom file text data loader: a function(fileName) that returns the text as a string, or null to clear. Refused once sandboxed; not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|callback | null | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetLoadFileTextCallback function(fileName)
    print "Loading text: " + fileName
    return ""
end function
```
