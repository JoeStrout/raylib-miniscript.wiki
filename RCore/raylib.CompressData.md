Compress data with DEFLATE: a RawData, a string, or a list of byte values; dataSize, if given, uses only that many bytes. Returns a RawData, or null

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
