Save data to file from buffer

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
