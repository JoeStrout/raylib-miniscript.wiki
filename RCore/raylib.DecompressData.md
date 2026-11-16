Decompress DEFLATE data (as from CompressData): a RawData, a string, or a list of byte values; compDataSize, if given, uses only that many bytes. Returns a RawData, or null

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|compData |  | |
|compDataSize | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |number|

## Notes

## Example

```miniscript
data = "Hello, world!"
compressed = raylib.CompressData(data)
original = raylib.DecompressData(compressed)
print "Decompressed bytes: " + original.len
```
