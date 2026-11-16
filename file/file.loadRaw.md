Load a binary file, returning a RawData object (or null on failure)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |map|

## Notes

## Example

```miniscript
import "file"
import "RawData"
data = file.loadRaw("sprite.bin")
print data.len   // file size in bytes
```
