Compute the SHA-256 hash of data (as for ComputeCRC32), as a list of eight 32-bit integers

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
hash = raylib.ComputeSHA256(data)
print "SHA256 bytes: " + hash.len
```
