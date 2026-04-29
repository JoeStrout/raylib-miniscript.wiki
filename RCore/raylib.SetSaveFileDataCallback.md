Set custom file binary data saver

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
