Set custom file binary data loader: a function(fileName) that returns the file's data (RawData, string, or list of byte values), or null to clear. Refused once sandboxed; not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|callback | null | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetLoadFileDataCallback function(fileName)
    print "Loading binary: " + fileName
    return ""
end function
```
