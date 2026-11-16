Save a RawData object to a binary file.  Returns null on success, or an error.

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|path |  | |
|data |  | |

## Return value

None.

## Notes

## Example

```miniscript
import "file"
import "RawData"
data = new RawData
data.resize 4
data.setInt 0, 42
file.saveRaw "output.bin", data
```
