set unsigned byte at the given byte offset

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|offset | 0 | |
|value | 0 | |

## Return value

None.

## Notes

## Example

```miniscript
import "RawData"
data = new RawData
data.resize 4
data.setByte 0, 200
print data.byte(0)   // 200
```
