get signed 32-bit integer at the given byte offset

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
data.setInt 0, 123456
print data.int(0)   // 123456
```
