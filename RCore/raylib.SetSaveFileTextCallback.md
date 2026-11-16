Set custom file text data saver: a function(fileName, text) that returns true on success; or null to clear. Refused once sandboxed; not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|callback | null | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.SetSaveFileTextCallback function(fileName, text)
    print "Saving text: " + fileName
end function
```
