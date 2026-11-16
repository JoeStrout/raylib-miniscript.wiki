Compute the CRC32 checksum of data: a RawData, a string, or a list of byte values; dataSize, if given, uses only that many bytes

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
crc = raylib.ComputeCRC32(data)
print "CRC32: " + crc
```
