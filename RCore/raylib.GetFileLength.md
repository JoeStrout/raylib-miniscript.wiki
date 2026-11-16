Get file length in bytes. Not supported on web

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
