Get file length in bytes NOTE: GetFileSize() conflicts with windows.h

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
len = raylib.GetFileLength("data.bin")
print "File size: " + len + " bytes"
```
