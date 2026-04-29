get 64-bit double at the given byte offset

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
data.resize 8
data.setDouble 0, 3.14159265358979
print data.double(0)   // 3.14159265358979
```
