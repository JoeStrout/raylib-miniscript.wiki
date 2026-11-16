resize this RawData object to the given number of bytes (default 32); new bytes are zero

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|bytes | 32 | |

## Return value

None.

## Notes

## Example

```miniscript
import "RawData"
data = new RawData
data.resize 64
print data.len   // 64
```
