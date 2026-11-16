Compute the SHA-1 hash of data (as for ComputeCRC32), as a list of five 32-bit integers

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|data |  | |
|dataSize | 0 | |

## Return value

|Condition |Return Value|
|------|------|
|(always) |list|

## Notes

## Example

```miniscript
data = "Hello, world!"
hash = raylib.ComputeSHA1(data)
print "SHA1 bytes: " + hash.len
```
