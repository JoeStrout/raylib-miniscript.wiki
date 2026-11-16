get UTF-8 string from the given byte offset (bytes=-1 reads to end); stops early at a zero byte

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|offset | 0 | |
|bytes | -1 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
import "RawData"
data = new RawData
data.resize 16
data.setUtf8 0, "hello"
print data.utf8(0, 5)   // "hello"
```
