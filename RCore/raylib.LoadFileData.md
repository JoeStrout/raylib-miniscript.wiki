Load a file's contents as a RawData, or null if it can't be read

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
data = raylib.LoadFileData("sprite.bin")
print "Loaded " + data.len + " bytes"
raylib.UnloadFileData data
```
