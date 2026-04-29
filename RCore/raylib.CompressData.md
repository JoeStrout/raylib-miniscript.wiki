CompressData

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|data |  | |
|dataSize | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
data = "Hello, world!"
compressed = raylib.CompressData(data)
print "Compressed size: " + compressed.len
```
