Set custom file binary data saver: a function(fileName, data, dataSize), where data is a RawData, that returns true on success; or null to clear. Refused once sandboxed; not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|callback | null | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetSaveFileDataCallback function(fileName, data, size)
    print "Saving binary: " + fileName + " (" + size + " bytes)"
end function
```
