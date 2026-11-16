get unsigned 32-bit integer (0-4294967295) at the given byte offset

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|offset | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "RawData"
data = new RawData
data.resize 4
data.setUint 0, 3000000000
print data.uint(0)   // 3000000000
```
