Save data (RawData, string, or list of byte values) to file; if dataSize > 0, only that many bytes are written. Returns true on success. Not supported on web

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|fileName |  | |
|data |  | |
|dataSize | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
data = raylib.LoadFileData("original.bin")
raylib.SaveFileData "backup.bin", data, data.len
raylib.UnloadFileData data
```
